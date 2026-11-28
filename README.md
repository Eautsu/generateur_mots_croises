# Générateur de mots croisés — CE1

Outil en ligne, gratuit et sans inscription, pour fabriquer des grilles de mots croisés à partir des mots de la semaine.

## Utiliser l'outil

👉 **https://eautsu.github.io/generateur_mots_croises/**

- Mode d'emploi : https://eautsu.github.io/generateur_mots_croises/mode_emploi.html, ou bouton « ❓ Mode d'emploi » en haut à droite de l'outil (touche F1).
- Code source : https://github.com/Eautsu/generateur_mots_croises
- Aussi publié sur La Forge des communs numériques éducatifs : https://florencebourgeoisbossaert.forge.apps.education.fr/generateur_mots_croises/

## Ce que fait l'outil

- On remplit un tableau, une ligne par mot : le mot, sa définition, son image ou un emoji. On peut aussi coller une liste depuis un fichier texte ou un tableur.
- Images : clic, glisser-déposer ou Ctrl+V. Toutes les tailles sont acceptées (réduction automatique, sans déformation).
- La grille se construit toute seule, de 3 à 50 mots (conseillé : 20 au plus).
- **Niveau 1** : les indices sont des images ou des emojis (on peut importer ses propres images).
- **Niveau 2** : les indices sont des définitions écrites.
- Les deux niveaux ont des grilles différentes.
- Case « Pas d'image » pour les mots abstraits (*parmi*, *comment*…) : au niveau 1, le mot est écrit directement dans la grille.
- Export PDF : niveau 1, corrigé 1, niveau 2, corrigé 2 ; les indices continuent sur une page suivante s'ils ne tiennent pas.
- Enregistrer une liste (mots, définitions, images) dans un fichier et la rouvrir plus tard.
- Bouton pour remettre la grille à zéro.

## Utilisation

Ouvrir la page dans un navigateur, sur ordinateur ou au TNI. Rien à installer.
Aucune donnée d'élève n'est demandée. Les mots et les images restent sur l'ordinateur (la liste en cours est gardée dans le navigateur).

## Auteur et licence

Conçu par Eautsu, enseignante en CE1.
Sous licence [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr) : vous pouvez l'utiliser, le modifier et le partager, sans usage commercial, en citant l'autrice et en gardant la même licence.

Vos retours sont les bienvenus dans les [*issues*](https://github.com/Eautsu/generateur_mots_croises/issues) du dépôt GitHub ou dans les tickets de La Forge.

## Mise en ligne (pour l'autrice)

- **La Forge** : le fichier `.gitlab-ci.yml` publie les pages à chaque modification de la branche principale.
- **GitHub** (https://eautsu.github.io/generateur_mots_croises/) : `Settings → Pages`, source « Deploy from a branch », branche `main`, dossier `/ (root)`. Le fichier `.gitlab-ci.yml` est ignoré par GitHub.
