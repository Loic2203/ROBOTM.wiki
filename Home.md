# 🚀 Architecture du Système de Suivi de mouvement

Ce projet implémente un système de suivi vidéo autonome pour plateforme embarquée (Raspberry Pi 5) utilisant l'accélérateur d'IA Hailo-8. L'objectif principal est de suivre le mouvement (personnes, ballon) et d'utiliser une caméra Pan-Tilt-Zoom (PTZ) pour suivre la cible, tout en diffusant le flux sur une interface web.


## 1. Vue d'Ensemble des Composants

Le système repose sur une architecture matérielle précise pour séparer les tâches de détection et de diffusion.

| Composant | Rôle | Connexion |
| :--- | :--- | :--- |
| **Raspberry Pi 5** | Nœud de calcul et serveur web (Flask). | Cœur du système. |
| **Hailo AI card** | Accélérateur IA utilisé pour exécute le modèle YOLOv11 (`yolo11n.hef`) pour l'inférence. | GPIO/PCIe. |
| **Caméra CSI 0 (Détection)** | Grand angle, dédiée à l'analyse de scène (Détection). | Câble CSI. |
| **Caméra CSI 1 (PTZ)** | Téléobjectif, dédiée à la diffusion et au Suivi PTZ. | Câble CSI + Moteur. |
| **Servo Driver HAT** | Contrôle des angles Pan/Tilt de la Caméra 1. | I2C/GPIO. |

## 2. Diagramme d'Architecture Physique

Voici la représentation des connexions matérielles de notre robot :


<img width="730" height="453" alt="ZLBTRjCm5BxtKnoAn5g9Tjq64ze5cd5NLc1grLHCGvEGbvorrc8xSfon2V4-z3dwOXoxJSX5aUXLwk_dEz-npqildQzqpbvaUAyC0XUBwVoxc7wPpk4bvyCXvmsMt2IBYwiQF3aHeWLUyldeciylQdWy5kBqbB7oGPb2Egb1fjuw-Cc0VXza-h1qjZAPiBbrxTY8ZwtnM-J7Idbalre-gTM5DMZyVgzwpFypCpR3V_ZKZVOwtUN49YVcbSy" src="https://github.com/user-attachments/assets/8e45d24e-93a8-4600-9ba8-5ff930bdec14" />



## 3. Flux de Données du Streaming

Le flux vidéo est géré par deux pipelines distincts :

1.  **Pipeline Détection (`detector.py`)** : Caméra 0 $\rightarrow$ GStreamer $\rightarrow$ Hailo $\rightarrow$ Détection des coordonnées.
2.  **Pipeline Streaming/PTZ (`main.py`)** : Caméra 1 $\rightarrow$ Picamera2 $\rightarrow$ Buffer/Enregistreur $\rightarrow$ Serveur Flask.

La diffusion vers le client se fait via un flux **Motion JPEG (MJPEG)** sur la route `/stream`.

**Liens Rapides :** [[Documentation du Serveur Python]] / [[Documentation du Client Web]]