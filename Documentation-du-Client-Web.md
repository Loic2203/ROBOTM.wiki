# 🌐 Documentation du Client de Streaming (HTML/CSS/JS)

Le client est une interface web responsive fournie par le template **`HTML_TEMPLATE`** (`templates.py`), conçue pour être consultée sur tablette ou grand écran.

## 1. Structure HTML (Vue)

L'interface est conçue et adaptée à tout type d'appareil mais spécifique aux tablettes et se divise en deux zones principales :

* **Zone d'Affichage** : Contient l'élément `<img id="stream-img">` qui charge le flux MJPEG de `/stream`.
* **Zone de Contrôle** : Inclut le bouton **"Start"** qui se désactive lorsqu'on clique dessus et fait apparaitre les boutons  **"Pause"** et **"Stop"**. Puis lorsqu'on clique sur le bouton **"Pause"**,le bouton **"Reprendre"** apparait pour relancer l'enregistrement, par la suite un bouton **"Stop"** qui lorsqu'on clique dessus va enregistrer et sauvegarder automatiquement dans Archives où on peut aller visualiser et télécharger en local ou bien supprimer. Et enfin le bouton **"Clip"** prévu pour les différentes actions passées il y'a 5s et 1s après le clic ainsi qu'un bouton **"Archives"** pour accéder aux enregistrements et aux clips vidéos de 6s éffectués.

## 2. Interface Archives (`/archive`)

Accessible via la route `/archive`, cette page liste les enregistrements complets et les clips vidéo générés par le système. Elle utilise un template spécifique (`ARCHIVE_TEMPLATE`).

### 2.1 Fonctionnalités de Gestion des Fichiers

L'interface Archive supporte trois actions principales pour chaque fichier vidéo listé :

1.  **Visualisation** : L'utilisateur peut cliquer sur un fichier pour le prévisualiser directement dans le navigateur (via la route `/preview/<filename>`), sans avoir besoin de le télécharger.
2.  **Téléchargement (Local)** : Un lien direct permet de télécharger le fichier MP4 sur l'appareil de consultation (tablette, PC).
3.  **Suppression** : Un bouton envoie une requête **HTTP DELETE** à l'API pour supprimer définitivement le fichier du stockage du Raspberry Pi.

## 3. Style CSS (Présentation)

* Le CSS est **intégré** dans le template (`templates.py`) pour une livraison optimisée.
* **Thème** : Utilisation d'un thème sombre (`--primary-bg`) et d'une police moderne (`Inter`).
* **Adaptabilité** : Utilise des mises en page **`flexbox`** pour s'assurer que l'interface s'adapte correctement aux petits écrans (tablettes) et aux moniteurs de bureau.
Le style est intégré (inline ou via une balise `<style>`) directement dans le template pour minimiser les dépendances et les requêtes HTTP.

* **Thème** : Utilisation d'un thème sombre (Dark Mode, défini par des variables CSS comme `--primary-bg: #121212`) pour une meilleure lisibilité et un aspect professionnel.
* **Conception Responsive** :
    * Le layout utilise intensivement les propriétés **`flexbox`** pour ajuster dynamiquement l'agencement des éléments.
    * Les **Media Queries** sont utilisées pour réorganiser le Dashboard (par exemple, le déplacer sous le flux vidéo sur les petits écrans).
    * L'interface est optimisée pour le tactile (tablette) grâce à la balise Meta Viewport (`user-scalable=no`).

## 4. Logique JavaScript (Interactivité)

Le script JS gère la dynamique de l'interface sans rechargement de page.

### 4.1 Mise à Jour du Statut (AJAX Polling)

* Une fonction (`fetchStatus()`) est appelée récurremment via `setInterval(fetchStatus, 1000)`.
* Elle effectue des requêtes **GET** sur la route `/status` et met à jour en direct le texte affiché (`status-mode-text`, `person-count-text`).

### 4.2 Commande du Clip Pré-événementiel

* L'événement `onclick` du bouton **Clip** envoie une requête **POST** vers `/api/clip`.
* Le script gère l'état d'attente/chargement du bouton pour éviter les clics multiples pendant la création du clip (opération qui peut prendre 1 à 2 secondes).
* **Robustesse UX** : Le JavaScript gère l'état du bouton pour éviter les clics multiples. Il désactive le bouton jusqu'à ce que la réponse du serveur (confirmant la fin de la sauvegarde du clip pré-événementiel) soit reçue.
* **Gestion des Erreurs** : Le code inclut des gestionnaires d'erreurs (`.catch()`) pour prévenir l'utilisateur (par exemple via la console) si la requête API échoue.

Le JavaScript gère dynamiquement l'affichage des boutons en fonction de l'état d'enregistrement actuel, en envoyant des requêtes aux API du serveur Flask (`video_recorder.py`).

| État du Bouton (Initial) | Action du Client | Nouvel État (Boutons Affichés) | Rôle Serveur (`video_recorder.py`) |
| :--- | :--- | :--- | :--- |
| **`Start`** (Actif) | Début de l'enregistrement | `Pause` et `Stop` | Déclenche la fonction `start_recording()` côté serveur (initialise l'écriture du fichier). |
| **`Pause`** | Suspendre l'enregistrement | `Reprendre` et `Stop` | Déclenche `pause_recording()`. L'écriture des frames est temporairement interrompue. |
| **`Reprendre`** | Relancer l'enregistrement | `Pause` et `Stop` | Déclenche `resume_recording()`. L'écriture du fichier reprend. |
| **`Stop`** | Fin et Sauvegarde | **`Start`** (revient à l'initial) | Déclenche `stop_recording()`. Le fichier MP4 est finalisé et sauvegardé automatiquement dans les Archives. |

### 4.3 Rafraîchissement du Stream

Le code JavaScript s'assure que le flux vidéo MJPEG est toujours à jour en modifiant l'attribut `src` de la balise `stream-img` (souvent en ajoutant un paramètre de temps `?t=timestamp`) pour forcer le navigateur à recharger la dernière image.