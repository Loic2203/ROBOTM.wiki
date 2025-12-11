# 🌐 Documentation du Client de Streaming (HTML/CSS/JS)

Le client est une interface web responsive fournie par le template **`HTML_TEMPLATE`** (`templates.py`), conçue pour être consultée sur tablette ou grand écran.

## 1. Structure HTML (Vue)

L'interface est conçue comme un tableau de bord minimaliste et se divise en trois zones principales :

* **Zone d'Affichage** : Contient l'élément `<img id="stream-img">` qui charge le flux MJPEG de `/stream`.
* **Dashboard Statut** : Affiche le mode de suivi actif (`/status`) et le nombre de détections.
* **Zone de Contrôle** : Inclut les boutons **"Start"**, **"Pause"**,**"Stop"**,**"Clip"** et un bouton **"Archives"** pour accéder aux enregistrements et aux clips vidéos de 6s éffectués.

## 2. Style CSS (Présentation)

* Le CSS est **intégré** dans le template (`templates.py`) pour une livraison optimisée.
* **Thème** : Utilisation d'un thème sombre (`--primary-bg`) et d'une police moderne (`Inter`).
* **Adaptabilité** : Utilise des mises en page **`flexbox`** pour s'assurer que l'interface s'adapte correctement aux petits écrans (tablettes) et aux moniteurs de bureau.
Le style est intégré (inline ou via une balise `<style>`) directement dans le template pour minimiser les dépendances et les requêtes HTTP.

* **Thème** : Utilisation d'un thème sombre (Dark Mode, défini par des variables CSS comme `--primary-bg: #121212`) pour une meilleure lisibilité et un aspect professionnel.
* **Conception Responsive** :
    * Le layout utilise intensivement les propriétés **`flexbox`** pour ajuster dynamiquement l'agencement des éléments.
    * Les **Media Queries** sont utilisées pour réorganiser le Dashboard (par exemple, le déplacer sous le flux vidéo sur les petits écrans).
    * L'interface est optimisée pour le tactile (tablette) grâce à la balise Meta Viewport (`user-scalable=no`).

## 3. Logique JavaScript (Interactivité)

Le script JS gère la dynamique de l'interface sans rechargement de page.

### 3.1 Mise à Jour du Statut (AJAX Polling)

* Une fonction (`fetchStatus()`) est appelée récurremment via `setInterval(fetchStatus, 1000)`.
* Elle effectue des requêtes **GET** sur la route `/status` et met à jour en direct le texte affiché (`status-mode-text`, `person-count-text`).

### 3.2 Commande du Clip Pré-événementiel

* L'événement `onclick` du bouton **Clip** envoie une requête **POST** vers `/api/clip`.
* Le script gère l'état d'attente/chargement du bouton pour éviter les clics multiples pendant la création du clip (opération qui peut prendre 1 à 2 secondes).
* **Robustesse UX** : Le JavaScript gère l'état du bouton pour éviter les clics multiples. Il désactive le bouton jusqu'à ce que la réponse du serveur (confirmant la fin de la sauvegarde du clip pré-événementiel) soit reçue.
* **Gestion des Erreurs** : Le code inclut des gestionnaires d'erreurs (`.catch()`) pour prévenir l'utilisateur (par exemple via la console) si la requête API échoue.

### 3.3 Rafraîchissement du Stream

Le code JavaScript s'assure que le flux vidéo MJPEG est toujours à jour en modifiant l'attribut `src` de la balise `stream-img` (souvent en ajoutant un paramètre de temps `?t=timestamp`) pour forcer le navigateur à recharger la dernière image.