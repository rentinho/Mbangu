# Triathlon Congo

Jeu de course 3D : nage, moto, course à pied. Tout est inclus dans ce dossier (three.js, images, personnages), donc il marche **sans internet**.

## Jouer hors ligne
- **Ordinateur :** double-clique sur `index.html` (Chrome, Edge ou Firefox). Mets le téléphone ou la fenêtre en mode paysage.
- **Téléphone :** le plus simple est de passer par GitHub Pages (voir plus bas). Ouvre le lien une première fois avec internet, puis choisis « Ajouter à l’écran d’accueil ». Le jeu se lance ensuite hors ligne, en plein écran.

## Mettre le jeu sur GitHub
1. Crée un dépôt sur github.com (bouton **New**), par exemple `triathlon-congo`.
2. Clique sur **uploading an existing file** et glisse tout le contenu de ce dossier (`index.html`, `three.min.js`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `cover.jpg`, `README.md`). Puis **Commit changes**.
3. Va dans **Settings → Pages**. Dans « Build and deployment », choisis **Deploy from a branch**, la branche `main` et le dossier `/ (root)`. Enregistre.
4. Après une minute, le jeu est disponible sur `https://TON-PSEUDO.github.io/triathlon-congo/`.

## Fichiers
- `index.html` : le jeu (images publicitaires et personnages GLB intégrés).
- `three.min.js` : three.js r128 (licence MIT).
- `sw.js` et `manifest.webmanifest` : permettent l’installation et le mode hors ligne sur GitHub Pages.

## Mise à jour
Si tu changes `index.html`, augmente le numéro dans `sw.js` (`triathlon-congo-v8` devient `v9`) pour que les téléphones rechargent la nouvelle version.
