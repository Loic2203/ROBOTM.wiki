# Documentation Détaillée du Programme Python (Serveur)

Le programme Python (basé sur **Flask**) est le cerveau du système, exécuté sur le Raspberry Pi 5. Il orchestre l'intelligence artificielle (Hailo), le contrôle matériel de la caméra mobile (Pan), la gestion des deux flux vidéo, et l'interface de communication web.

## 1. Le Cœur du Système : L'Orchestrateur (`main.py`)

La classe `HailoCSISystem` est le gestionnaire de cycle de vie de l'application. Elle assure l'initialisation, le fonctionnement continu du suivi de mouvement et l'arrêt ordonné de tous les composants.

### 1.1 Initialisation et Services

Le système démarre les services suivants dans un ordre précis et dans des threads séparés pour garantir le parallélisme :
1.  **`Config`** : Chargement de tous les paramètres (chemins, résolutions, facteurs de lissage) depuis `settings.py`.
2.  **`HailoDetector`** : Démarrage du thread d'inférence IA sur la Caméra 0.
3.  **`Picamera2` & `GStreamer`** : Démarrage de la Caméra 1 et de son pipeline de diffusion dans un thread de capture dédié.
4.  **`VideoRecorder`** : Initialisation du gestionnaire de buffer et d'enregistrement.
5.  **`WebServer`** : Démarrage du serveur web Flask dans un thread séparé.
6.  **`ServoKit`** : Initialisation de la communication avec le contrôleur de servos.

### 1.2 Boucle de Contrôle du Suivi ("Callback")

Le mouvement de la Caméra 1 n'est pas une boucle simple, mais est géré par un **callback GStreamer (`_on_ptz_sample`)** qui s'exécute à chaque nouvelle image (~20 FPS). C'est le cœur temps réel du système.

* **Lecture Cible** : Récupère en continu le `target_center` calculé par l'IA dans `detector.py`.
* **Exécution de la Logique de Mouvement** : Applique un ensemble d'algorithmes (détaillés à la section 3) pour calculer un mouvement fluide et naturel.
* **Commande** : Utilise la librairie **`adafruit_servokit`** pour ajuster l'angle **Pan** du servomoteur.

## 2. Module d'Intelligence Artificielle et Détection (`detector.py`)

Ce module est responsable de l'analyse du flux de la **Caméra 0 (Fixe, Grand Angle)**, en déléguant les calculs lourds à l'accélérateur Hailo-8L.

### 2.1 Pipeline GStreamer pour l'Inférence

La détection est gérée par le SDK Hailo, qui construit en arrière-plan un pipeline GStreamer optimisé et "headless" (sans sortie vidéo) pour une performance maximale.

* **`GStreamerDetectionApp`** : Classe du SDK Hailo qui orchestre la capture, l'inférence sur le modèle **YOLOv8s (`yolov8s.hef`)**, et la récupération des résultats.
* **Callback** : Le `detector.py` fournit une fonction `app_callback` qui est appelée par le SDK chaque fois que de nouvelles détections sont disponibles.

### 2.2 Algorithme de Priorisation de la Cible (`_calculate_target_center`)

Afin que la caméra mobile suive l'action la plus pertinente, une hiérarchie de priorité est établie pour déterminer le `target_center` :

1.  **Priorité 1 (Maximale) : Suivi du Joueur le plus proche du Ballon.**
    * **Condition :** Personne et ballon détectés et proches l'un de l'autre.
    * **Méthode :** Calcule la distance euclidienne entre le ballon et chaque personne.
2.  **Priorité 2 : Suivi du Ballon Seul.**
    * **Condition :** Ballon détecté, mais aucune personne à proximité.
3.  **Priorité 3 (Minimale) : Suivi de la Moyenne des Positions des Joueurs.**
    * **Condition :** Uniquement des personnes détectées.
    * **Méthode :** La cible est le barycentre des positions de toutes les personnes, assurant une vue générale du groupe.

## 3. Algorithmes de Suivi de Mouvement Cinématographique (`main.py`)

Pour simuler un caméraman humain, le simple asservissement est remplacé par une logique de mouvement sophistiquée, entièrement paramétrable dans `settings.py`.

### 3.1 Inertie et Stabilité (La Cible Lissée)

* **Problème :** L'IA peut produire des détections qui "vibrent" de quelques pixels, rendant un suivi direct nerveux.
* **Solution :** La caméra ne vise pas la détection brute, mais une **"cible virtuelle lissée"** (`smoothed_target_center`). Cette cible se déplace en douceur vers la cible réelle, absorbant les micro-sauts. C'est la **temporisation** du mouvement.
* **Paramètre :** `target_smoothing_factor`.

### 3.2 Patience à la Perte de Cible et Recherche Active

* **Problème :** Si la cible est masquée brièvement, la caméra ne doit pas retourner au centre.
* **Solution :** Une logique en 3 temps est implémentée :
    1.  **Attente sur place :** Après la perte de la cible, la caméra reste immobile sur la dernière position connue pendant une durée configurable (`target_lost_wait_duration`).
    2.  **Balayage de recherche :** Si la cible ne réapparaît pas, la caméra entame un **retour très lent et doux** vers la position centrale, simulant un balayage de recherche.
    3.  **Interruption :** Si une nouvelle cible est détectée pendant le balayage, celui-ci est immédiatement interrompu pour commencer le suivi.
* **Paramètres :** `target_lost_wait_duration`, `return_to_center_speed`.

### 3.3 Vitesse Modulée (Lent/Vite/Lent)

* **Problème :** Un mouvement à vitesse constante n'est pas naturel.
* **Solution :** La vitesse du servo (`dynamic_smoothing`) est calculée à chaque instant en fonction de la distance à parcourir :
    *   **Mouvements courts :** Si l'erreur est inférieure à un seuil (`slow_move_threshold_pixels`), la vitesse est très lente (`slow_smoothing_factor`).
    *   **Mouvements longs :** La caméra **accélère** progressivement jusqu'à sa vitesse maximale (`fast_smoothing_factor`), puis **décélère** naturellement en approchant de la cible.
* **Paramètres :** `slow_move_threshold_pixels`, `slow_smoothing_factor`, `fast_smoothing_factor`.

### 3.4 Correction de Dépassement (Anti-Overshoot)

* **Problème :** À haute vitesse, la caméra peut dépasser sa cible à cause de la latence du système.
* **Solution :** Le code détecte le moment exact du dépassement (quand le signe de l'erreur de position s'inverse). À cet instant, il force la vitesse de correction à devenir très lente, créant une manœuvre de **"réalignement doux"** au lieu d'un arrêt brusque.

## 4. Module d'Enregistrement et Streaming (`video_recorder.py`)

Ce module gère le flux de la **Caméra 1 (Motorisée)** pour le streaming web et l'enregistrement. Il est conçu pour être **thread-safe**.

### 4.1 Buffer Circulaire et Clip Pré-événementiel

* **Buffer Circulaire (`self.buffer`)** : Maintient un historique des **dernières secondes de vidéo** (environ 10 secondes à 20 FPS). La mise à jour est circulaire.
* **Fonction Clip Pré-événementiel** : La méthode `_real_clip_worker()`, appelée par l'API `/capture_clip`, crée un clip vidéo qui inclut les images stockées dans le buffer **juste avant** que l'utilisateur n'appuie sur le bouton, plus quelques secondes de direct.

### 4.2 Streaming MJPEG et Sécurité des Threads

* Le `video_recorder` expose la dernière image (`current_frame`) protégée par un verrou (`frame_lock`).
* La route `/stream` utilise la méthode `get_frame_jpeg()` pour lire, compresser la frame en JPEG, et la livrer en continu au navigateur.
* Un verrou dédié (`writer_lock`) protège l'objet `VideoWriter` d'OpenCV pour éviter les crashs ("race conditions") lorsqu'un thread tente d'arrêter l'enregistrement pendant qu'un autre thread tente d'écrire une image.

## 5. Robustesse du Système et Gestion de l'Arrêt

Pour garantir la stabilité du système dans un environnement embarqué, plusieurs mécanismes sont en place.

### 5.1 Script de Redémarrage (Exemple : `restart.sh`)

Un script de lancement peut être utilisé pour garantir un environnement sain avant le démarrage :
* **Nettoyage des Processus :** Utilisation de `pkill` ou `killall` pour supprimer les processus zombies potentiels (Python, GStreamer).
* **Réinitialisation Matérielle Hailo (si nécessaire) :** La commande `sudo hailortcli fw-control reset` peut être exécutée pour récupérer l'accélérateur Hailo après un plantage.

### 5.2 Arrêt Ordonné (`stop()` dans main.py)

La méthode `HailoCSISystem.stop()` assure que les ressources sont libérées dans le bon ordre pour éviter les conflits et la corruption de données :
1.  Arrêt des threads de capture vidéo (`Picamera2`).
2.  Arrêt du thread de détection (`HailoDetector`).
3.  Arrêt des boucles GStreamer (`GLib.MainLoop`).
4.  Arrêt du serveur web.
5.  Finalisation des fichiers vidéo ouverts (`video_recorder.cleanup()`).

## 6. API Web et Routes (`app.py`, `routes.py`)

Le serveur Flask expose les points d'accès suivants pour la communication avec le client web.

| Route | Méthode | Rôle |
| :--- | :--- | :--- |
| `/` | `GET` | Sert la **Page d'Accueil** principale. |
| `/stream` | `GET` | Diffuse le **Flux Vidéo MJPEG** en continu. |
| `/status` | `GET` | Fournit l'**état complet du système** en JSON (état REC, mode détection, etc.). |
| `/start_record` | `POST` | Démarre l'enregistrement. |
| `/stop_record` | `POST` | Arrête et sauvegarde l'enregistrement. |
| `/pause_record` | `POST` | Met en pause l'enregistrement. |
| `/resume_record` | `POST` | Reprend l'enregistrement. |
| `/capture_clip` | `POST` | Déclenche la sauvegarde du **clip pré-événementiel**. |
| `/clip_status` | `GET` | Permet au client de vérifier si la création du clip est terminée. |
| `/archive` | `GET` | Gère l'affichage et la gestion des fichiers enregistrés. |