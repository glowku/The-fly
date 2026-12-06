# Evolution of Swarm Robotics Systems with Novelty Search

La recherche de nouveauté (novelty search) est une technique d’évolution artificielle qui privilégie la créativité des solutions plutôt que leur performance par rapport à un objectif prédéfini. En appliquant ce principe aux contrôleurs neuronaux des robots d’une colonie homogène, les chercheurs ont pu éviter les pièges classiques de la convergence prématurée induite par des fonctions de fitness trompeuses. L’étude, réalisée en simulation, se concentre sur deux tâches de robotique de troupeau : l’agrégation et le partage d’une station de recharge énergétique.

## Principe de la recherche de nouveauté

Dans le cadre de la recherche de nouveauté, chaque individu est évalué selon la distance de son comportement à ceux déjà rencontrés dans l’espace de solutions. Cette approche, combinée à NEAT (NeuroEvolution of Augmenting Topologies), permet d’évoluer non seulement les poids des réseaux mais aussi leur architecture. Le principal avantage est l’élimination de la dépendance à une fonction de fitness explicite, ce qui réduit le risque de convergence vers des solutions localement optimales mais globalement déceptives.

## Applications et résultats expérimentaux

Les simulations montrent que la recherche de nouveauté reste robuste face aux scénarios de déception, tout en facilitant le démarrage de l’évolution (bootstrapping). Les contrôleurs obtenus présentent souvent une complexité moindre que ceux issus d’une évolution basée sur la fitness, et offrent une large palette de stratégies différentes pour accomplir la même tâche. Même dans des environnements non déceptifs, la qualité des solutions obtenues est comparable à celle des méthodes traditionnelles. En outre, des variantes qui combinent la recherche de nouveauté avec la fitness objective démontrent une amélioration supplémentaire de la performance, alliant exploration créative et exploitation ciblée.

## Variantes et perspectives futures

Les variantes hybrides suggérées ouvrent la voie à des algorithmes plus efficaces, capables d’explorer de nouveaux comportements tout en affinant ceux déjà prometteurs. Cette approche promet d’être particulièrement utile pour des tâches de robotique de troupeau plus complexes, telles que la navigation dans des environnements dynamiques ou la coordination de comportements multi‑objectifs.

## Voir aussi

* [[Occlusion-Based Object Transportation Around Obstacles With a Swarm of Miniature]]
* [[FALCON-S Fixed-wing ground-effect Aerodynamics Simulator and Flight Control Lear]]
* [[Template-Based Graph Clustering]]
* [[Insect flight]]
* [[Windhover]]
* [[Bird flight]]