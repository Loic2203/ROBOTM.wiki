# 🐍 Documentation Détaillée du Programme Python (Serveur de Streaming)

Le programme Python (basé sur **Flask**) est le cerveau du système, exécuté sur le Raspberry Pi 5. Il orchestre l'intelligence artificielle (Hailo), le contrôle matériel PTZ (Servo Driver), la gestion des deux flux vidéo CSI, et l'interface de communication web.

## 1. Le Cœur du Système : L'Orchestrateur (`main.py`)

La classe `HailoCSISystem` est le gestionnaire de cycle de vie de l'application. Elle assure l'initialisation, le fonctionnement continu du suivi PTZ et l'arrêt ordonné.

### 1.1 Initialisation et Services

Le système démarre les services suivants dans un ordre précis :
1.  **`Config`** : Chargement des paramètres (angles, chemins HEF, facteurs de lissage) depuis `settings.py`.
2.  **`VideoRecorder`** : Gestion du buffer d'enregistrement et du flux MJPEG.
3.  **`HailoDetector`** : Démarrage du thread d'inférence IA sur la Caméra 0.
4.  **`WebServer`** : Démarrage du serveur web Flask dans un thread séparé.
5.  **`ServoKit`** : Initialisation de la communication I2C avec le Servo Driver HAT.

### 1.2 Boucle de Contrôle PTZ (Pan-Tilt-Zoom)

Le mouvement de la Caméra 1 (PTZ) est géré par une boucle d'asservissement en temps réel :

* **Lecture Cible** : Lit en continu le `target_center` calculé par l'IA dans `detector.py`.
* **Calcul de l'Erreur** : Détermine l'écart entre la cible détectée et le centre de l'image.
* **Commande** : Utilise la librairie **`adafruit_servokit`** pour ajuster les angles **Pan** et **Tilt** des servomoteurs, en intégrant les facteurs de régulation (Lissage et Hystérésis).

## 2. Module d'Intelligence Artificielle et Détection (`detector.py`)

Ce module est responsable de l'analyse du flux de la **Caméra 0 (Fixe, Grand Angle)**, en déléguant les calculs lourds à l'accélérateur Hailo-8.

### 2.1 Pipeline GStreamer pour l'Inférence

La détection est intégrée au système d'exploitation via un pipeline GStreamer (défini dans `pipeline.py`) pour garantir une faible latence :


`rpicamsrc` $\rightarrow$ `videoconvert` $\rightarrow$ **`hailonet`** $\rightarrow$ **`hailofilter`** $\rightarrow$ `fakesink`

* **`hailonet`** : Cœur de l'accélération. Exécute le modèle **YOLOv11 (`yolo11n.hef`)** sur le Hailo-8.
* **`hailofilter`** : Module qui transfère les résultats de détection (boîtes englobantes, classes) du pipeline au code Python (`detector.py`).

### 2.2 Algorithme de Priorisation de la Cible (`_calculate_target_center`)

Afin que la caméra PTZ suive l'action la plus pertinente (le jeu de ballon), une hiérarchie de priorité est établie pour déterminer le `target_center` :

1.  **Priorité 1 (Maximale) : Suivi du Joueur le plus proche du Ballon.**
    * **Condition :** Personne et ballon détectés.
    * **Méthode :** Utilisation de `_find_closest_person()` pour minimiser la distance euclidienne entre le centre du ballon et chaque personne.
2.  **Priorité 2 : Suivi du Ballon Seul.**
    * **Condition :** Ballon détecté, mais aucune personne.
3.  **Priorité 3 (Minimale) : Suivi de la Moyenne des Positions des Joueurs.**
    * **Condition :** Uniquement des personnes détectées.
    * **Méthode :** La cible est le centre de masse arithmétique de toutes les personnes, assurant une vue générale.

## 3. Algorithmes de Régulation du Mouvement (Technique PTZ)

Le contrôle du mouvement des servomoteurs est régulé pour garantir un résultat professionnel (sans saccades) et réduire l'usure mécanique.

### 3.1 Facteur de Lissage (`smoothing_factor`)

* **Paramètre :** `smoothing_factor: float = 0.3` (configurable dans `settings.py`)
* **Fonction :** C'est un filtre passe-bas appliqué au mouvement. Au lieu de sauter à l'angle cible, l'angle actuel est ajusté progressivement : `Angle_Actuel = Angle_Actuel * (1 - Lissage) + Angle_Cible * Lissage`.
* **Bénéfice :** Mouvements doux et fluides, améliorant la qualité visuelle du streaming.

### 3.2 Hystérésis (Seuil de Tolérance)

* **Paramètre :** `hysteresis_pixels: int = 25` (configurable dans `settings.py`)
* **Fonction :** Un seuil de tolérance en pixels (basé sur la résolution HEF). Le servo n'est commandé que si la cible s'est déplacée d'au moins 25 pixels hors du centre.
* **Bénéfice :** Évite les micro-mouvements constants lorsque la cible est statique ou tremble légèrement, réduisant le bruit vidéo (jitter) et la fatigue mécanique.

## 4. Module d'Enregistrement et Streaming (`video_recorder.py`)

Ce module gère le flux de la **Caméra 1 (Motorisée)** pour le streaming web et l'enregistrement de preuves.

### 4.1 Buffer Circulaire et Clip Pré-événementiel

* **Buffer Circulaire (`self.buffer`)** : Maintient un historique des **180 dernières frames** (environ 6 secondes) de la Caméra 1. La mise à jour est circulaire (`buffer_idx = (buffer_idx + 1) % buffer_size`).
* **Fonction Clip Pré-événementiel** : La méthode `save_clip_from_buffer()`, appelée par l'API `/api/clip`, crée un clip vidéo qui inclut les frames stockées dans le buffer **juste avant** que l'utilisateur n'appuie sur le bouton.

### 4.2 Streaming MJPEG

* Le `video_recorder` expose la dernière image (`current_frame`) protégée par un verrou (`frame_lock`).
* La route `/stream` utilise la méthode `get_frame_jpeg()` pour lire, compresser la frame en JPEG, et la livrer en continu au navigateur via le protocole **Motion JPEG (MJPEG)**.

## 5. Robustesse du Système et Gestion de l'Arrêt

Pour garantir la stabilité du système dans un environnement embarqué, deux mécanismes d'ingénierie sont mis en place pour gérer les erreurs et l'arrêt.

### 5.1 Script de Redémarrage Robuste (`restart.sh`)

Le script de lancement est conçu pour garantir un environnement sain avant le démarrage :

* **Nettoyage Forcé :** Utilisation de `pkill -9` et `killall -9` pour supprimer les processus zombies potentiels (Python, GStreamer, `hailortd`).
* **Réinitialisation Matérielle Hailo-8 :** La commande `sudo hailortcli fw-control reset` est exécutée. Cette réinitialisation du firmware est essentielle pour récupérer l'accélérateur Hailo-8 après un plantage ou un arrêt non ordonné.

### 5.2 Arrêt Ordonné de la Classe Système (`stop()` dans main.py)

La méthode `HailoCSISystem.stop()` assure que les ressources sont libérées dans le bon ordre pour éviter les conflits matériels et la corruption de données :
1.  Arrêt de la **Caméra PTZ (`Picamera2`)** et de son thread de capture.
2.  Arrêt du **Détecteur Hailo** et de ses pipelines GStreamer.
3.  Nettoyage des **Fichiers** (`video_recorder.cleanup()`) pour fermer les écritures vidéo ouvertes.

## 6. API Web et Routes (`app.py`, `routes.py`)

Le serveur Flask expose les points d'accès suivants, permettant la communication entre l'application Python et le client web.

| Route | Méthode | Rôle | Implémentation Principale |
| :--- | :--- | :--- | :--- |
| `/` | `GET` | **Page d'Accueil** | `templates.py` (`HTML_TEMPLATE`) |
| `/stream` | `GET` | **Flux Vidéo MJPEG** | `video_recorder.get_frame_jpeg()` |
| `/status` | `GET` | **Statut IA** | `detector.get_detection_status()` |
| `/api/clip` | `POST` | **Commande d'Enregistrement** | `video_recorder.save_clip_from_buffer()` |