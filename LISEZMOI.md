# Carnet de muscu : mise en ligne et installation

L'appli est une PWA, une application web installable. Une fois installée sur Android, elle a sa propre icône, s'ouvre en plein écran et fonctionne hors connexion. Les données restent sur le téléphone.

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | L'appli elle-même |
| `manifest.webmanifest` | Nom, icône et couleurs utilisés par Android à l'installation |
| `sw.js` | Fait fonctionner l'appli hors connexion |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icônes de l'appli |

> Ton fichier de données (`mes-donnees-carnet-muscu.json`) ne doit **pas** être mis sur GitHub : le dépôt est public. Garde-le sur ton téléphone ou ton Drive.

## 1. Mettre l'appli en ligne avec GitHub Pages (gratuit, environ 15 min, plus simple sur ordinateur)

1. Crée un compte gratuit sur **github.com**.
2. En haut à droite, clique sur **+** puis **New repository**.
   - Repository name : `carnet-muscu`
   - Coche **Public**
   - Clique sur **Create repository**
3. Sur la page du dépôt, clique sur le lien **uploading an existing file**.
4. Dézippe le dossier, puis glisse **tout son contenu** dans la page : `index.html`, `manifest.webmanifest`, `sw.js`, `LISEZMOI.md` et les 3 images `.png`. Glisse les fichiers eux-mêmes, pas le dossier qui les contient.
5. En bas, clique sur **Commit changes**.
6. Va dans **Settings**, puis **Pages** dans le menu de gauche.
   - Source : **Deploy from a branch**
   - Branch : **main**, dossier **/ (root)**, puis **Save**
7. Attends 1 à 2 minutes et recharge la page : l'adresse de ton appli s'affiche, sous la forme
   `https://TON-PSEUDO.github.io/carnet-muscu/`

## 2. Installer l'appli sur ton téléphone Android

1. Ouvre l'adresse dans **Chrome**.
2. Touche le menu **⋮**, puis **Installer l'application** (ou **Ajouter à l'écran d'accueil**).
3. L'icône « Muscu » apparaît dans tes applications.

## 3. Récupérer tes données actuelles

1. Enregistre `mes-donnees-carnet-muscu.json` sur ton téléphone.
2. Dans l'appli, ouvre l'onglet **Sauvegarde**, puis **Importer**, et choisis le fichier.
3. Ton programme, tes charges, tes records et ta séance du 4 décembre sont chargés.

## 4. Partager avec un ami

Envoie-lui simplement l'adresse. Il installe l'appli de la même façon et démarre avec un programme d'exemple qu'il règle dans l'onglet **Programme**. Ses données restent sur son téléphone, les tiennes sur le tien.

## 5. Bonnes habitudes

- **Exporte une sauvegarde chaque mois** (onglet Sauvegarde) et range le fichier sur ton Drive. Si tu désinstalles l'appli, changes de téléphone ou effaces les données de Chrome, les séances non sauvegardées sont perdues.
- **Pour publier une mise à jour** : remplace les fichiers sur GitHub, et augmente le numéro de `VERSION` en haut de `sw.js` (par exemple `carnet-muscu-v2`). L'appli se met à jour à la prochaine ouverture avec Internet.

## Bon à savoir

- Le minuteur de repos démarre quand tu valides une série. Il sonne et vibre quand l'appli est à l'écran : l'écran reste allumé pendant la séance, et c'est réglable dans Programme > Réglages. Si tu changes d'appli, il continue de tourner mais ne sonne pas.
- Le code est visible publiquement sur GitHub. Tes séances, elles, ne sont jamais en ligne.
