# FALCON‑S: Fixed‑wing Ground‑Effect Aerodynamics Simulator and Flight Control Learning Suite

FALCON‑S est un cadre de simulation modulaire et haute fidélité conçu pour le développement et la validation de stratégies de contrôle de vol sur des robots aériens à aile fixe opérant à basse altitude, près du sol. Contrairement aux simulateurs existants qui reposent sur des dynamiques simplifiées ou orientées vers le vol stationnaire, FALCON‑S intègre la physique rigide à 6 DoF, l’aérodynamique semi‑empirique du ground‑effect, les dynamiques des actionneurs, le bruit des capteurs et les perturbations environnementales. Cette approche réaliste permet d’analyser systématiquement le comportement de vol à faible altitude dans des conditions proches de la réalité.

## Conception et architecture

Le cœur de FALCON‑S repose sur une architecture à composants modulaires. Les modules d’aérodynamique, de dynamique de l’actionneur, de modélisation sensorielle et de perturbation environnementale peuvent être activés ou désactivés indépendamment, facilitant ainsi la recherche comparative. Le simulateur est implémenté en PyTorch, ce qui permet un passage transparent entre un backend CPU et un backend GPU via NVIDIA Warp. Cette dualité garantit une exécution parallèle à haute débit, indispensable pour les entraînements d’apprentissage par renforcement à grande échelle ou les simulations d’optimisation de trajectoire.

## Fonctionnalités et applications

FALCON‑S propose une interface unifiée acceptant divers contrôleurs, qu’ils soient basés sur l’apprentissage par renforcement ou sur des algorithmes de contrôle optique. Les tâches courantes incluent la régulation d’altitude et le suivi de trajectoire. Le simulateur est compatible avec les suites de validation croisée, notamment X‑Plane et JSBSim, permettant aux ingénieurs de vérifier la cohérence des modèles et d’intégrer des flux de travail de visualisation avancée. Les utilisateurs peuvent ainsi concevoir, tester et déployer des stratégies de vol robustes dans un environnement virtuel avant de passer à des essais sur le terrain.

## Intégration et validation

La validation de FALCON‑S se fait via des comparaisons systématiques avec des simulateurs établis comme X‑Plane et JSBSim. Les résultats montrent une concordance élevée des profils de vol et des réponses aux perturbations, attestant de la précision des modèles semi‑empiriques du ground‑effect. De plus, la modularité permet d’ajouter de nouveaux modèles aérodynamiques ou de mettre à jour les paramètres de l’actionneur sans perturber l’ensemble du pipeline de simulation.

## Voir aussi

* [[Insect flight]]
* [[Miniature insect flight]]
* [[Windhover]]
* [[Insectes Sociaux]]