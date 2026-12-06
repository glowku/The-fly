# Complexity and algorithms for finding a perfect phylogeny from mixed tumor samples

Le problème de la phylogénie parfaite à partir d’échantillons tumoraux mixtes consiste à décomposer chaque ligne d’une matrice binaire issue de lectures de séquençage de haute‑débit afin d’obtenir une matrice correspondant à une phylogénie parfaite tout en minimisant le nombre de lignes. Proposé par Hajirasouliha et Raphael (WABI 2014), ce cadre vise à éclairer l’évolution tumorale et à identifier les mutations critiques. L’article de 2014 a initialement affirmé que le problème est NP‑dur, mais la preuve fournie était incorrecte. Le présent travail corrige cette lacune, démontre la NP‑dureté réelle, et étudie un variant NP‑complet.

## Problématique et définitions

Une **phylogénie parfaite** est un arbre où chaque mutation apparaît une seule fois et ne revient jamais. Dans le contexte des données tumorales, la matrice binaire représente la présence ou l’absence de mutations dans des cellules. Le défi est de **spliter** les lignes (c’est‑à‑dire de les subdiviser en plusieurs lignes) pour obtenir une matrice qui respecte la propriété de phylogénie parfaite, tout en réduisant le nombre total de lignes. Le problème est formulé comme une optimisation combinatoire : minimiser le nombre de lignes sous contrainte de conformité à la phylogénie parfaite.

## Complexité et preuves d’NP‑dureté

L’article démontre que la version originale du problème est NP‑dur, en présentant une réduction alternative à partir d’un problème NP‑complet classique. De plus, il est montré que la variante proposée dans le même papier, où la matrice est déjà partiellement décomposée, est NP‑complète. Ces résultats réfutent les preuves précédentes et établissent la difficulté algorithmique intrinsèque du problème.

## Algorithmes et approches pratiques

Pour pallier cette complexité, l’étude propose deux approches :

1. **Heuristique basée sur la coloration des graphes de co‑comparabilité** : en construisant un graphe dont les sommets représentent les lignes de la matrice et les arêtes les conflits de mutation, on colore le graphe pour regrouper les lignes compatibles. Cette méthode, bien qu’heuristique, est rapide et fournit des solutions de qualité pratique.
2. **Algorithme polynomial pour un sous‑ensemble spécial** : lorsqu’aucune colonne n’est contenue dans les deux colonnes d’une paire de colonnes conflictuelles, le problème devient solvable en temps polynomial. Cette classe d’instances couvre certains cas biologiques où les mutations sont peu superposées.

Les implémentations de ces algorithmes sont disponibles sur GitHub : <https://github.com/alexandrutomescu/MixedPerfectPhylogeny>.

## Voir aussi

- [[Template-Based Graph Clustering]]
- [[Blind contour drawing]]
- [[FALCON-S Fixed-wing ground-effect Aerodynamics Simulator and Flight Control Lear]]
- [[The Prime Focus Spectrograph Galaxy Evolution Survey]]