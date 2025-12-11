# 🐍 Documentation du Programme Python (Serveur de Streaming)

Le serveur est l'élément central du système, gérant l'IA, le contrôle matériel, et la diffusion web.

## 1. Le Cœur du Système (`main.py`)

La classe `HailoCSISystem` est l'orchestrateur. Elle initialise tous les threads et gère la boucle de contrôle PTZ :

1.  **Initialisation** : Instanciation de `Config`, `VideoRecorder`, `HailoDetector`, et `WebServer`.
2.  **Capture PTZ** : Un thread dédié (`_ptz_stream_loop`) utilise Picamera2 pour capturer les frames de la Caméra 1.
3.  **Boucle de Contrôle PTZ** :
    * Lit en continu le `target_center` calculé par l'IA (`detector.py`).
    * Utilise `adafruit_servokit` pour ajuster les angles **Pan** et **Tilt** du servo, appliquant un facteur de lissage (`smoothing_factor` dans `settings.py`) pour des mouvements fluides.

## 2. Module de Détection (`detector.py`)

* **Rôle** : Exécuter l'inférence sur la Caméra 0 et déterminer la cible à suivre.
* **Logique de Priorité (`_calculate_target_center`)** :
    1.  Priorité 1 : **Personne la plus proche du Ballon** (`Suivi joueur avec ballon`).
    2.  Priorité 2 : **Ballon seul** (`Suivi ballon seul`).
    3.  Priorité 3 : **Moyenne des positions des personnes** (`Suivi moyenne des joueurs`).
* **Sortie** : Met à jour la variable `self.target_center` (coordonnées [x, y] dans la résolution HEF).

## 3. Module d'Enregistrement (`video_recorder.py`)

Ce module gère le flux de la Caméra 1 pour le streaming et l'archivage.

* **Buffer Circulaire (`self.buffer`)** : Maintient un historique des 6 dernières secondes de vidéo (180 frames).
* **Fonction Clip Pré-événementiel** : La méthode `save_clip_from_buffer()` permet, via une requête API, de créer un clip vidéo qui inclut les **instants qui ont précédé** l'événement (tirés du buffer) et les instants immédiats qui suivent.

## 4. API Web et Routes (`app.py`, `routes.py`)

Le serveur Flask expose les points d'accès suivants :

| Route | Méthode | Rôle | Module/Fonction |
| :--- | :--- | :--- | :--- |
| `/` | `GET` | Page d'accueil (Client HTML/JS). | `templates.py` (`HTML_TEMPLATE`) |
| `/stream` | `GET` | **Flux MJPEG en direct**. | `video_recorder.get_frame_jpeg()` |
| `/status` | `GET` | Statut du suivi IA. | `detector.get_detection_status()` |
| `/api/clip` | `POST` | Déclenche la sauvegarde du clip rétrospectif. | `video_recorder.save_clip_from_buffer()` |