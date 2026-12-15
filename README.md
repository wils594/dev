# Portfolio développeur, version 2

Un seul fichier, `index.html`. Aucune installation n'est nécessaire.

## Lancer le projet

1. Ouvrez le dossier dans Visual Studio Code.
2. Installez l'extension « Live Server », puis cliquez sur « Go Live ».
   Vous pouvez aussi ouvrir `index.html` directement dans votre navigateur.

Les polices (Bodoni Moda et Inter) viennent de Google Fonts. Sans connexion, la page utilise des polices de secours.

## Personnaliser

- **CONFIG** (en haut du script) : nom, logo, e-mail, et `formEndpoint`.
  Si `formEndpoint` est vide, les formulaires ouvrent votre messagerie avec la demande.
  Pour un envoi direct, indiquez une URL qui accepte un `POST` en JSON.
- **UI** : tous les textes de l'interface, en français, espagnol et anglais.
- **DATA** : à propos, compétences, services, projets, idées, défis, FAQ et technologies du bandeau.
  - Pour un projet, `s` vaut `done`, `progress` ou `pending`. `p` donne l'avancement en pourcentage.
  - `c` et `k` donnent la couleur de fond et la couleur du texte de la couverture.
  - Chaque texte est un objet `{ fr, es, en }`.
- **Couleurs** : variables CSS dans `:root` (mode clair) et `[data-theme=dark]` (mode sombre).
- **Ajouter une langue** : ajoutez un bloc dans `UI`, un champ dans chaque texte de `DATA`, puis un bouton `data-lang` dans l'en-tête.
- **Liens sociaux** : remplacez les liens GitHub, LinkedIn et Instagram dans la section Contact.

## Ce qui n'est pas inclus

- Panneau d'administration.
- Réservation reliée à un calendrier (Google Calendar ou autre).
- Recherche sur Internet via une API (les clés doivent rester côté serveur).
- Découpage en projet React ou Vite.
- Photos réelles : les couvertures des projets sont des aplats typographiques, à remplacer par vos captures si vous le souhaitez.

## Avant publication

- Tester les trois langues, le mode clair, le mode sombre, la version mobile et la version desktop.
- Tester les formulaires avec votre propre adresse e-mail.
- Remplacer les contenus de démonstration par vos projets réels.
