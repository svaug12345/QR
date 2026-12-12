# Lecteur QR code

Petite appli web (PWA) pour lire les QR codes avec le téléphone : avec la caméra en direct,
ou à partir d'une photo de la galerie. Elle garde un historique des codes lus, sur l'appareil uniquement.

**En ligne** : https://baiji.fr/QR/ (GitHub Pages, branche `main`).

## Technologies

- Une seule page `index.html` (HTML, CSS et JavaScript dans le même fichier), sans étape de compilation.
- Lecture des codes avec la bibliothèque [jsQR](https://github.com/cozmo/jsQR) 1.4.0, chargée depuis jsDelivr.
- PWA : `manifest.json` (installation sur l'écran d'accueil) et `sw.js` (copie en cache pour ouvrir l'appli sans connexion).

## Installer et lancer

**Sur le téléphone** : ouvrir https://baiji.fr/QR/ dans le navigateur, puis menu ⋮ → « Installer l'appli »
(ou « Ajouter à l'écran d'accueil »).

**Sur son ordinateur**, pour essayer une modification : à la racine du dépôt, lancer

```
python -m http.server 8000
```

puis ouvrir http://localhost:8000/. La caméra ne marche que sur `localhost` ou en HTTPS.

## Mettre à jour

Tout ce qui est poussé sur `main` est en ligne une minute plus tard. Après une grosse modification,
changer le numéro du cache dans `sw.js` (`const CACHE = "lecteur-qr-vN"`) pour que les téléphones
récupèrent la nouvelle version.

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | toute l'appli |
| `sw.js` | fonctionnement hors connexion |
| `manifest.json`, `icon-*.png` | installation et icônes |
| `confidentialite.html` | politique de confidentialité (demandée pour une publication sur le Play Store) |
