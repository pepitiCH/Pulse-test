# Pulse

Application web installable (PWA) préparée à partir de l'Artifact Claude.

## Publier avec GitHub Pages

1. Créer un dépôt GitHub.
2. Envoyer **tout le contenu de ce dossier** à la racine du dépôt :
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. Dans GitHub : **Settings → Pages**.
4. Dans **Build and deployment**, choisir **Deploy from a branch**.
5. Choisir la branche `main` et le dossier `/ (root)`, puis **Save**.
6. Attendre la publication et ouvrir l'adresse Pages fournie par GitHub.

## Installer sur Android

1. Ouvrir l'adresse GitHub Pages dans Chrome sur Android.
2. Ouvrir le menu ⋮.
3. Choisir **Installer l'application** ou **Ajouter à l'écran d'accueil**.

## Données et confidentialité

Pulse enregistre ses données dans `localStorage` sur l'appareil et le navigateur utilisés. Ces données ne sont pas synchronisées entre appareils et ne sont pas automatiquement sauvegardées. Elles ne sont pas chiffrées par cette application. Éviter d'y stocker des informations sensibles ou identifiantes.

La recherche de lieux utilise des services externes lorsqu'une connexion est disponible. Les polices Google sont également chargées depuis un service externe.
