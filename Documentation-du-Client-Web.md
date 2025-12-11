# 🌐 Documentation du Client de Streaming (HTML/CSS/JS)

Le client est une interface web responsive fournie par le template **`HTML_TEMPLATE`** (`templates.py`), conçue pour être consultée sur tablette ou grand écran.

## 1. Structure HTML (Vue)

L'interface est conçue comme un tableau de bord minimaliste et se divise en trois zones principales :

* **Zone d'Affichage** : Contient l'élément `<img id="stream-img">` qui charge le flux MJPEG de `/stream`.
* **Dashboard Statut** : Affiche le mode de suivi actif (`/status`) et le nombre de détections.
* **Zone de Contrôle** : Inclut le bouton **"Sauvegarder Clip"** et le lien vers l'archive.

## 2. Style CSS (Présentation)

* Le CSS est **intégré** dans le template (`templates.py`) pour une livraison optimisée.
* **Thème** : Utilisation d'un thème sombre (`--primary-bg`) et d'une police moderne (`Inter`).
* **Adaptabilité** : Utilise des mises en page **`flexbox`** pour s'assurer que l'interface s'adapte correctement aux petits écrans (tablettes) et aux moniteurs de bureau.

## 3. Logique JavaScript (Interactivité)

Le script JS gère la dynamique de l'interface sans rechargement de page.

### 3.1 Mise à Jour du Statut (AJAX Polling)

* Une fonction (`fetchStatus()`) est appelée récurremment via `setInterval(fetchStatus, 1000)`.
* Elle effectue des requêtes **GET** sur la route `/status` et met à jour en direct le texte affiché (`status-mode-text`, `person-count-text`).

### 3.2 Commande du Clip Pré-événementiel

* L'événement `onclick` du bouton **Clip** envoie une requête **POST** vers `/api/clip`.
* Le script gère l'état d'attente/chargement du bouton pour éviter les clics multiples pendant la création du clip (opération qui peut prendre 1 à 2 secondes).

### 3.3 Rafraîchissement du Stream

Le code JavaScript s'assure que le flux vidéo MJPEG est toujours à jour en modifiant l'attribut `src` de la balise `stream-img` (souvent en ajoutant un paramètre de temps `?t=timestamp`) pour forcer le navigateur à recharger la dernière image.