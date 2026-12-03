# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé conçu spécifiquement pour les dispositifs RFID à puissance auto‑alimentée (CRFID). Il associe une fonction physique non clonable (PUF) intégrée à la mémoire SRAM du dispositif à un protocole de mise à jour firmware, afin de garantir l’authenticité et l’intégrité du code distribué. Cette approche répond aux contraintes d’énergie intermittente, de ressources limitées et à l’absence de système d’exploitation supervisé propres aux CRFID. Elle est entièrement compatible avec les protocoles de communication existants, notamment ISO‑18000‑6C, et s’appuie sur un cadre de mise à jour firmware standardisé fourni par Texas Instruments.

## Contexte et motivation

Les dispositifs CRFID représentent une nouvelle catégorie d’objets connectés sans batterie, reposant uniquement sur l’énergie captée par leurs antennes. Leur déploiement simplifié et leur fonctionnement continu en font des candidats idéaux pour l’Internet des objets. Cependant, la mise à jour sécurisée de leur firmware demeure un défi majeur, car les interruptions d’alimentation et les capacités de calcul restreintes empêchent l’utilisation de mécanismes de sécurité traditionnels. SecuCode propose une solution qui exploite la variabilité intrinsèque de la SRAM pour authentifier chaque dispositif sans nécessiter de stockage supplémentaire ou de charge de travail supplémentaire.

## Architecture et fonctionnement

Le cœur de SecuCode est l’entrelacement d’une PUF SRAM avec le protocole de mise à jour. Lorsqu’un dispositif reçoit un paquet de mise à jour, il génère un défi‑réponse à partir de sa PUF, qui est ensuite vérifié par le serveur d’authentification. Si la réponse correspond, le firmware est décrypté et installé. Cette procédure garantit que seul le dispositif légitime peut accepter et exécuter le code, tout en restant compatible avec ISO‑18000‑6C et les outils de compilation TI. L’implémentation complète a été testée sur un matériel CRFID standard, démontrant la conformité aux normes, la viabilité en conditions réelles et la robustesse contre les attaques par falsification de firmware.

## Évaluation et résultats

Des expériences approfondies ont été menées pour mesurer les performances et la sécurité de SecuCode. Les tests ont montré que le temps d’authentification reste bien en dessous des limites imposées par les cycles d’alimentation intermittents, et que la consommation énergétique supplémentaire est négligeable par rapport à la capacité d’énergie captée. Sur le plan de la sécurité, aucune tentative d’injection de firmware malveillant n’a réussi à passer la vérification PUF, confirmant l’efficacité du mécanisme contre les attaques de type « man‑in‑the‑middle » et de falsification.

## Voir aussi

- [[SecuCode Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computat]]
- [[Network theory in risk assessment]]
- [[Template-Based Graph Clustering]]
- [[Flight plan]]
- [[Network address translation]]