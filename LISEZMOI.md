# Avoriaz, semaine ski : mise en ligne

L'appli tient en 8 fichiers, à déposer tels quels sur GitHub. GitHub Pages l'héberge gratuitement, comme Jalons.

## 1. Créer le dépôt (2 minutes)

1. Sur github.com, connecté au compte UrologieFoch : bouton **New** (nouveau dépôt).
2. Nom : `avoriaz`. Visibilité : **Public** (obligatoire pour GitHub Pages gratuit ; le dépôt ne contient que le code, aucune donnée du groupe).
3. **Create repository**.

## 2. Déposer les fichiers

1. Sur la page du dépôt vide, cliquer sur le lien **uploading an existing file**.
2. Glisser les 8 fichiers du dossier décompressé (pas le dossier lui-même) :
   `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `LISEZMOI.md`.
3. **Commit changes**.

## 3. Activer GitHub Pages

1. Onglet **Settings**, puis **Pages** dans la colonne de gauche.
2. Source : **Deploy from a branch**. Branch : **main**, dossier **/ (root)**. **Save**.
3. Après une à deux minutes, l'adresse s'affiche en haut de la page : normalement https://urologiefoch.github.io/avoriaz/

## 4. Installer sur les téléphones

Envoyer l'adresse au groupe WhatsApp, puis sur chaque téléphone :

- **iPhone** : ouvrir le lien dans **Safari** (pas dans WhatsApp), bouton Partager, **Sur l'écran d'accueil**, Ajouter.
- **Android** : ouvrir le lien dans **Chrome**, menu ⋮, **Installer l'appli** (ou Ajouter à l'écran d'accueil).

L'appli s'ouvre ensuite en plein écran, avec son icône. Elle reste utilisable sans réseau : les dernières prévisions reçues restent affichées.

## Bon à savoir

- Météo : Open-Meteo, mise à jour à l'ouverture de l'appli (au plus une fois par heure) ou avec le bouton Actualiser. Les prévisions couvrent 16 jours.
- Données : plan, carnet, groupe et coches restent sur chaque téléphone. Pas de compte, pas de serveur. Les boutons Partager envoient le texte dans WhatsApp ou Messages.
- Mise à jour du code : remplacer les fichiers sur GitHub, en changeant la première ligne de `sw.js` (`avoriaz-v1` devient `avoriaz-v2`) pour que les téléphones prennent la nouvelle version à l'ouverture suivante.
