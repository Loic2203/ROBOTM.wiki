# Architecture du Système de Suivi de mouvement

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


## 2. Flux de Données du Streaming

Le flux vidéo est géré par deux pipelines distincts :

a.  **Pipeline Détection (`detector.py`)** : Caméra 0 $\rightarrow$ GStreamer $\rightarrow$ Hailo $\rightarrow$ Détection des coordonnées.
b.  **Pipeline Streaming/PTZ (`main.py`)** : Caméra 1 $\rightarrow$ Picamera2 $\rightarrow$ Buffer/Enregistreur $\rightarrow$ Serveur Flask.

La diffusion vers le client se fait via un flux **Motion JPEG (MJPEG)** sur la route `/stream`.

**Liens Rapides :** [[Documentation du Serveur Python]] / [[Documentation du Client Web]]