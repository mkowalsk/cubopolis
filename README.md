# Cubopolis

Petit jeu de construction et de gestion en vue isométrique, jouable seul dans le navigateur.
À chaque niveau, on dispose d'un nombre limité de cubes (maisons, routes, champs, puits, ateliers, parcs)
et on les place, ou on les empile, pour atteindre l'objectif : loger tant d'habitants, produire tant d'outils.

- Jouer en ligne : https://mkowalsk.github.io/cubopolis/
- Jeu : `index.html`, autonome (seules les polices viennent de Google Fonts). On l'ouvre directement dans un navigateur.
- Les règles sont affichées sous le plateau. Les meilleures étoiles et la partie en cours sont gardées dans le navigateur.

## Contenu

- **10 niveaux** qui introduisent chacun une idée : le hameau, la rivière (ponts), les étages (empilement, immeubles),
  l'atelier (outils et bruit), la grande ville, le vieux village (maisons déjà construites), l'archipel,
  le parc, la montagne (deux portes), la capitale. Plus un **bac à sable** aux cubes illimités.
- **Étoiles** : 1 pour l'objectif atteint, 2 et 3 si on y arrive avec peu de cubes.
- **Deux façons de jouer** :
  - *Tout d'un coup* : on construit, on enlève, puis on valide ;
  - *Tour par tour* : un cube par tour, avec une réserve de nourriture (famine si elle passe sous zéro)
    et deux règles optionnelles : **Arrivants** (des habitants arrivent régulièrement et perdent des cœurs
    s'ils restent sans maison) et **Fermiers** (chaque champ a besoin de 2 habitants logés pour produire).
    Trois outils s'échangent contre un cube de plus.

Les niveaux sont décrits dans `LV` (index.html) : carte, cubes disponibles, hauteur maximale, objectif,
seuils des étoiles, nombre de tours et réserve de départ.

## Licence

© 2026 Matthieu Kowalski, tous droits réservés. Aucune réutilisation, modification ni redistribution
sans accord écrit préalable : voir [LICENSE](LICENSE).
