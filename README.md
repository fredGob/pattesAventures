# Pattes d'Aventure 🐾

Un petit jeu d'aventure façon Pokémon, avec des chats, pensé pour une enfant de 6 ans qui apprend à lire : peu de texte, et tous les dialogues lus à voix haute.

Tout le jeu tient dans **un seul fichier HTML** (`pattes-aventure.html`, environ 3 Mo). Il n'a ni publicité, ni pistage, ni connexion obligatoire.

## Jouer

- **En ligne (recommandé)** : activer GitHub Pages sur ce dépôt (voir plus bas), puis ouvrir
  `https://<utilisateur>.github.io/<dépôt>/pattes-aventure.html` dans le navigateur du téléphone.
- **En local** : ouvrir le fichier dans un navigateur (Chrome, Vanadium, Firefox…).
  Sur Android, si on change d'application, le navigateur peut fermer l'onglet et ne plus réussir à relire le fichier au retour. Il suffit de rouvrir le fichier : la partie est sauvegardée.

Le jeu est fait pour un téléphone en mode portrait. Il marche aussi sur tablette et sur ordinateur.

## Le jeu

- **Deux mondes** : la Prairie des Pattes (prairie, mare, forêt) puis, en montgolfière, l'île du Volcan avec sa forêt magique.
- **20 chats à attraper** dans le Chatodex, plus un chat caché, Pompon, lié à une quête.
- **4 éléments** : Feu 🔥, Eau 💧, Plante 🌿, Éclair ⚡. Le Feu bat la Plante, la Plante bat l'Eau, l'Eau bat le Feu, l'Éclair bat l'Eau.
- **Combats simples** : deux attaques par chat, la pelote 🧶 pour attraper, le câlin ❤️ pour soigner, le changement de chat, la fuite.
- **Évolutions**, expérience pour les seuls chats qui ont combattu, dresseurs, deux médailles et des infirmières pour soigner.
- **Voix** : tous les dialogues sont pré-enregistrés dans le fichier, ce qui marche même sur les téléphones sans synthèse vocale.

### Commandes

| Action | Geste |
| --- | --- |
| Se déplacer | Toucher l'endroit où aller |
| Parler, lire un panneau | Bouton **A** (une bulle 💬 apparaît quand quelqu'un est à côté) |
| Sac, Chatodex, réglages | Bouton 🎒 |
| Voir ses chats | Bouton 🧶 |
| Fermer un menu | Croix ✕ en haut à droite |

Sur ordinateur, les flèches du clavier et Espace ou Entrée marchent aussi.

## Sauvegarde

- La partie est sauvegardée automatiquement dans le navigateur : à chaque action importante, quand on quitte l'application, et toutes les 15 secondes.
- **Réglages → 📤 Sauvegarder ma partie** télécharge un fichier de sauvegarde, avec un code à copier en secours.
- **Réglages → 📥 Charger une partie**, ou le même bouton sur l'écran titre, recharge ce fichier ou ce code.

La sauvegarde est liée à l'adresse de la page. Si tu passes du fichier local à la version GitHub Pages, exporte d'abord la partie depuis l'ancienne version, puis importe-la dans la nouvelle.

## Mettre en ligne avec GitHub Pages

1. Déposer `pattes-aventure.html` et ce `README.md` à la racine du dépôt.
2. Dans le dépôt : **Settings → Pages → Build and deployment → Source : Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Attendre une à deux minutes, puis ouvrir `https://<utilisateur>.github.io/<dépôt>/pattes-aventure.html`.
4. Facultatif : copier le fichier sous le nom `index.html` pour que l'adresse du dépôt ouvre directement le jeu.

Dans le menu du navigateur, « Ajouter à l'écran d'accueil » crée un raccourci vers le jeu.

## Technique

- HTML, CSS et JavaScript sans bibliothèque ni étape de build pour jouer. Le monde est dessiné sur un canvas et les chats en SVG générés par le code.
- Bruitages synthétisés en direct avec WebAudio.
- Voix : 477 phrases synthétisées avec [Piper](https://github.com/rhasspy/piper) (voix française `fr_FR-siwis-medium`), encodées en Ogg Opus et intégrées en base64 dans le fichier.
- Sauvegarde dans le `localStorage` du navigateur (clé `pattesaventure-v1`).
- Aucune requête réseau, à part la police Google Fonts (le jeu marche sans elle).

## Crédits

- Jeu créé par Fred pour sa fille, développé avec l'aide de Claude (Anthropic).
- Voix : modèle Piper `fr_FR-siwis-medium`, entraîné sur le corpus [SIWIS](https://datashare.is.ed.ac.uk/handle/10283/2353) (licence CC BY 4.0).
- Police : [Fredoka](https://fonts.google.com/specimen/Fredoka) (SIL Open Font License).
