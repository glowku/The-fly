# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé conçu spécifiquement pour les dispositifs RFID computationnels (CRFID). Ces appareils, alimentés uniquement par l’énergie électromagnétique captée, fonctionnent sans batterie ni système d’exploitation supervisé, ce qui rend la distribution de firmware fiable un défi majeur.

## Contexte et motivation
Les CRFID sont de plus en plus utilisés dans l’Internet des objets grâce à leur simplicité de déploiement et à leur autonomie permanente. Cependant, leur nature intermittente, leurs capacités de calcul limitées et l’absence d’un système d’exploitation rendent les mises à jour logicielles sans fil vulnérables aux attaques. SecuCode répond à ces contraintes en intégrant une fonction physique unique (PUF) basée sur la mémoire SRAM du dispositif.

## Architecture et principe de fonctionnement
Le cœur de SecuCode est l’entrelacement d’une PUF SRAM intrinsèque avec le protocole de mise à jour. La PUF génère un identifiant matériel unique à chaque appareil, qui est utilisé pour authentifier le firmware avant son installation. Cette approche élimine le besoin d’un stockage de clés externes et s’adapte aux cycles d’alimentation intermittents. SecuCode est entièrement compatible avec le protocole ISO‑18000‑6C, le standard communément employé par les CRFID, et s’appuie sur une méthode de compilation et de mise à jour de firmware conforme aux normes industrielles, étendue à partir d’un cadre récent fourni par Texas Instruments.

## Implémentation et résultats expérimentaux
Une implémentation complète de SecuCode a été réalisée et testée sur un banc d’essai. Les expériences ont confirmé la conformité aux standards, démontré la robustesse contre les attaques par injection de firmware malveillant, et évalué les performances en termes de temps de mise à jour et de consommation énergétique. Les résultats montrent que SecuCode permet des mises à jour sécurisées sans compromettre la faible puissance ou la simplicité d’utilisation des dispositifs CRFID.

## Voir aussi
- [[Secure coding]]
- [[Sec