# Académie du morse

Petit jeu pour apprendre le code morse : niveaux, points, combos, étoiles, rangs, succès, manipulateur, vrais messages à lire et à émettre, et mode survie.

Un seul fichier HTML, aucune dépendance. La progression est enregistrée dans le navigateur (localStorage, avec une copie dans un cookie d'un an) et survit aux rafraîchissements et à la fermeture du navigateur.

En ligne : https://www.cbesse.net/morse/

## Mettre en ligne avec GitHub Pages

1. Crée un dépôt public (ici `morse`) et dépose tous les fichiers de ce dossier à sa racine.
2. Dans le dépôt : **Settings → Pages → Build and deployment → Source : Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
3. Après une minute ou deux, le jeu est à `https://www.cbesse.net/morse/` (le domaine du site perso s'applique aux dépôts de projet).

## Installer sur l'écran d'accueil

- **iPad / iPhone** : ouvrir l'adresse dans Safari → bouton Partager → **Sur l'écran d'accueil**.
- **Android** : ouvrir dans Chrome → menu ⋮ → **Installer l'application** (ou « Ajouter à l'écran d'accueil »).

Après la première visite, le jeu marche hors ligne.

> Sur iPad/iPhone, l'icône de l'écran d'accueil a sa propre mémoire, séparée de Safari : choisir une des deux façons de jouer et s'y tenir.

## Mettre à jour

Remplace `index.html`, puis augmente le numéro de `CACHE` (`'morse-v2'` → `'morse-v3'`, etc.) dans `sw.js` pour forcer la mise à jour. La progression est conservée.
