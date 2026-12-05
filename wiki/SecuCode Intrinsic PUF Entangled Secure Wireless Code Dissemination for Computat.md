# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé spécialement conçu pour les dispositifs RFID computationnels (CRFID). Il intègre une fonction physique non clonable (PUF) basée sur la mémoire SRAM du dispositif à un protocole de mise à jour firmware, afin de garantir l’authenticité et l’intégrité du code distribué, tout en respectant les contraintes de puissance et de ressources propres aux appareils sans batterie.

## Contexte et motivation

Les CRFID représentent une nouvelle catégorie d’appareils IoT edge, alimentés exclusivement par l’énergie captée dans leur environnement. Cette autonomie sans batterie offre une simplicité de déploiement et une exploitation continue, mais elle engendre des défis uniques : alimentation intermittente, capacités de calcul limitées et absence d’un système d’exploitation supervisé. La mise à jour logicielle sans fil, pourtant indispensable pour corriger des failles ou ajouter de nouvelles fonctionnalités, reste un problème ouvert dans ce contexte. SecuCode répond à cette lacune en proposant une solution qui ne requiert pas de ressources supplémentaires ni de modifications majeures des protocoles existants.

## Architecture et mécanisme

Le cœur de SecuCode est l’entrelacement d’une PUF SRAM intrinsèque au dispositif avec le protocole de mise à jour firmware. La PUF fournit un identifiant matériel unique et difficilement clonable, qui est utilisé pour signer et vérifier les paquets de mise à jour. Le mécanisme est entièrement compatible avec le protocole ISO‑18000‑6C, largement adopté par les CRFID, et s’appuie sur une extension d’un cadre de mise à jour firmware fourni par Texas Instruments. Ainsi, SecuCode s’intègre sans modification du firmware existant, tout en offrant une couche de sécurité robuste contre les attaques de falsification ou de réutilisation de firmware.

## Évaluation et conformité

Une implémentation complète de SecuCode a été réalisée et testée sur des dispositifs CRFID réels. Les expériences démontrent la conformité aux normes ISO‑18000‑6C, évaluent les performances en termes de latence et de consommation d’énergie, et attestent de la solidité du mécanisme contre des tentatives d’injection de firmware malveillant. Les résultats montrent que SecuCode maintient un équilibre optimal entre sécurité, efficacité énergétique et compatibilité, ouvrant la voie à des déploiements sûrs d’appareils IoT sans batterie à grande échelle.

## Voir aussi

[[Flight planning]], [[Network address translation]], [[Knowledge graph]], [[SecuCode Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computat]], [[Drawing]], [[Miniature insect flight]]