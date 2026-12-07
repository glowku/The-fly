# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé, conçu spécifiquement pour les dispositifs RFID computationnels (CRFID). Ces appareils, alimentés par l’énergie captée dans leur environnement, fonctionnent sans batterie et disposent de capacités de calcul limitées. Le système intègre une fonction physique unique (PUF) basée sur la mémoire SRAM pour authentifier et sécuriser les transmissions de firmware, tout en restant compatible avec le protocole ISO‑18000‑6C et les méthodes d’update standard de Texas Instruments.

## Contexte et enjeux

Les CRFID représentent une nouvelle génération d’objets connectés à l’Internet des objets, grâce à leur simplicité de déploiement et à leur autonomie énergétique. Cependant, leur mise à jour logicielle reste problématique : l’alimentation intermittente, les ressources restreintes et l’absence de système d’exploitation supervisé compliquent la transmission sécurisée de nouveaux firmwares. SecuCode répond à ces contraintes en s’appuyant sur la PUF SRAM, un primitive de sécurité matérielle intrinsèque, pour établir une chaîne de confiance entre le lecteur RFID et le dispositif cible.

## Architecture de SecuCode

Le protocole se compose de trois phases principales : (1) l’initialisation de la PUF, où le dispositif génère un identifiant unique à partir de ses cellules SRAM; (2) la négociation de la mise à jour, qui utilise ce tag PUF pour authentifier la source du firmware et chiffrer le flux de données; (3) l’exécution de la mise à jour, où le firmware est écrit dans la mémoire flash du CRFID sans nécessiter de supervision logicielle. Cette approche permet de préserver l’intégrité et la confidentialité du code tout en respectant les contraintes de puissance et de calcul propres aux CRFID.

## Évaluation et résultats

Une implémentation complète a été réalisée et testée sur des plateformes CRFID réelles. Les expériences démontrent la conformité aux normes ISO‑18000‑6C, une latence de mise à jour acceptable pour les applications industrielles, et une robustesse contre les attaques par rejeu et par falsification de firmware. Les performances de la PUF SRAM restent stables malgré les fluctuations d’alimentation, attestant de la viabilité de SecuCode dans des environnements énergétiquement variables.

## Voir aussi

- [[Defense in insects]]
- [[Chemical defense in insects]]
- [[Complexity and algorithms for finding a perfect phylogeny from mixed tumor sampl]]
- [[SecuCode Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computat]]
- [[Template-Based Graph Clustering]]
- [[Insect flight]]