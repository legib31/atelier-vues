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
- `index.html` ne fait que renvoyer vers `atelier-vues.html`.

## Le projet en bref

- Public : 1re secondaire, environ 40 minutes, sur ordinateur. Textes en français, phrases courtes.
- Un univers par atelier : planche à dessin et cubes en bois (A), rue de petites maisons (B), salle de gym et cubes en mousse (C). Style sobre, sans cartes arrondies, dégradés ni emojis.
- Une construction est écrite comme son plan coté : première ligne = l'arrière, dernière ligne = le devant. Plateaux de 3 sur 3 ou de 4 sur 4.
- Mode prof : le code n'est demandé qu'une fois par navigateur et par adresse.
- Avant de pousser : ouvrir la page, faire une mission de chaque atelier, vérifier qu'il n'y a pas d'erreur.
