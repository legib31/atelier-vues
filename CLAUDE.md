# Atelier des vues : guide pour toute session Claude

À lire en entier avant de modifier quoi que ce soit, quel que soit l'ordinateur ou le compte.

## Où l'atelier est affiché

Ce dépôt est la **seule source** de l'atelier. Un push sur `main` met à jour deux adresses :

| Adresse | Comment |
| --- | --- |
| https://legib31.github.io/atelier-vues/ | GitHub Pages, publié depuis `main` |
| https://www.mathiscn.be/atelier-vues | mathiscn affiche en direct le fichier de GitHub Pages (règle dans `vercel.json` du dépôt privé `legib31/ISCN-DicoMath`) |

Dans mathiscn, le lien est pour l’instant **masqué aux élèves** (visible en « Vue prof » sur la page S1) ; l’ouvrir se fait dans `ISCN-DicoMath`, pas ici.

**Il n'y a rien à recopier dans mathiscn.** Après un push, compter quelques minutes, puis vérifier que **les deux adresses** montrent la nouvelle version (Ctrl + F5).

Pousser sur `main` = mettre en ligne pour les élèves : demander l'accord de l'enseignant avant.

## À ne pas casser

- Ne pas renommer ni déplacer `atelier-vues.html`, ne pas renommer le dépôt, ne pas couper GitHub Pages. Si c'est indispensable, corriger aussi l'adresse dans `vercel.json` de `ISCN-DicoMath`, sinon le lien de mathiscn ne marche plus.
- Garder **un seul fichier autonome** : styles, script et polices sont dans `atelier-vues.html`. Un fichier séparé (image, script) chargé par un chemin relatif ne serait pas trouvé depuis mathiscn, et l'atelier ne marcherait plus sans internet.
- Garder le fichier `.nojekyll` : GitHub publie alors les fichiers tels quels. Sans lui, une étape inutile (Jekyll) peut échouer et l’ancienne version reste en ligne. Si la nouvelle version n’apparaît pas, regarder l’onglet « Actions » du dépôt.
- `index.html` ne fait que renvoyer vers `atelier-vues.html`.

## Le projet en bref

- Public : 1re secondaire, environ 40 minutes, sur ordinateur. Textes en français, phrases courtes.
- Un univers par atelier : planche à dessin et cubes en bois (A), rue de petites maisons (B), salle de gym et cubes en mousse (C). Style sobre, sans cartes arrondies, dégradés ni emojis.
- Une construction est écrite comme son plan coté : première ligne = l'arrière, dernière ligne = le devant. Plateaux de 2 sur 2, puis 3 sur 3.
- **La séance doit tenir en 40 minutes environ** (découverte 5, atelier A 15, atelier B 15, bilan 5), demande de l’enseignant. Un nouvel exercice remplace une question existante ; il ne s’ajoute pas. Les défis de fin d’atelier et l’atelier C sont pour les plus rapides.
- **Difficulté très progressive**, demande de l’enseignant : commencer en 2 sur 2 avec 3 ou 4 cubes, puis 3 sur 3 avec 5 à 7 cubes. Pas de 4 sur 4 dans les missions (seulement au niveau 4 de l’atelier C). Une nouveauté à la fois.
- **Le solide passe avant tout le reste à l’écran**, demande de l’enseignant : il occupe la plus grande place, il est visible sans défiler (aussi dans une petite fenêtre ou un écran agrandi) et aucun bouton ne passe dessus.
- **Ateliers bien séparés**, demande de l’enseignant : l’accueil ne montre que quatre portes (Découverte, Atelier A, Atelier B, Atelier C), chacune avec sa couleur. Les missions d’un atelier ne sont visibles que dans la page de cet atelier, rangées en « Pour commencer », « Plus grand » et « Défis ». La barre prof suit la même règle : les numéros n’apparaissent que pour l’atelier ouvert.
- **Rien sous le dessin** : pas de texte ni de vide, il descend jusqu’au bas de l’écran, aussi quand on fait défiler (fonction `fit`).
- **Pas de flèches pour tourner** : on reste appuyé et on bouge la souris. Une animation (souris ou doigt dessiné, solide qui tourne vraiment) le montre jusqu’au premier geste réussi ; le bouton « Comment faire ? » la relance.
- **Zoom**, demande de l’enseignant : molette, flèches ↑ ↓ du clavier, boutons − et +, deux doigts sur écran tactile. La deuxième partie de l’animation l’explique. Le zoom choisi est gardé d’une mission à l’autre ; « Recentrer » le remet à zéro.
- Doit marcher à la souris **et** au doigt (tablette, GSM) : tester les deux.
- Mode prof : le code n'est demandé qu'une fois par navigateur et par adresse.
- Avant de pousser : ouvrir la page, faire une mission de chaque atelier, vérifier qu'il n'y a pas d'erreur.

## La suite : `atelier-vues-2.html`

Deuxième page, indépendante de la première : quatre activités au choix de l’enseignant, selon le groupe (elle dépasse volontairement 40 minutes au total).

- **Le photographe** (`P` dans le code), **le passe-partout** (`T`), **l’architecte et le maçon** (`pM`, `mA`, `mM`), **l’enquête au musée** (`E`).
- Adresse : https://legib31.github.io/atelier-vues/atelier-vues-2.html. mathiscn ne l’affiche que si une règle a été ajoutée dans `vercel.json` de `ISCN-DicoMath`.
- Lien pour un groupe : `?activite=photographe` (ou `passe-partout`, `chantier`, `enquete`), avec `&duree=40&aide=2` si besoin. Les autres activités sont alors masquées.
- Mêmes règles que la première page : un seul fichier autonome, le solide d’abord, aucun bouton sur le dessin, souris **et** doigt. Même code prof, demandé une seule fois pour les deux pages.
- Tout est dessiné en canvas 2D, sans WebGL : `Cubes` (constructions), `Village` et `photo` (maquette et photos en perspective), `Solide`, `tailler` et `Passage` (solides taillés et planche à trous).
- **Les réponses sont calculées, pas recopiées** : `passages`, `trous`, `minOmbres`, `reponses`, `codeCoffre`. Si on change un village, un solide ou un dossier, vérifier qu’il n’y a qu’une seule bonne réponse.
- Un chantier est fabriqué à partir de son seul numéro (`chantier`). Ne pas changer cette fonction ni `NIVCH` pendant une séance : deux PC avec deux versions différentes n’auraient plus la même construction.
