# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé spécialement conçu pour les dispositifs RFID computationnels (CRFID). Ces appareils, dépourvus de batterie, tirent toute leur énergie de l’environnement électromagnétique et possèdent des capacités de calcul limitées. La mise à jour de leur firmware reste un défi majeur en raison de l’alimentation intermittente, de la faible puissance de traitement et de l’absence de système d’exploitation supervisé. SecuCode propose une solution intégrant une fonction physique unique (PUF) basée sur la mémoire SRAM à l’intérieur du protocole de mise à jour.

## Contexte et motivation

Les CRFID représentent une nouvelle catégorie d’objets connectés à faible coût et à faible consommation, adaptés aux scénarios de l’Internet des objets. Leur autonomie dépend entièrement de la collecte d’énergie, ce qui entraîne des interruptions fréquentes de l’alimentation. Les méthodes traditionnelles de mise à jour logicielle, conçues pour des systèmes alimentés en permanence, ne sont pas compatibles avec ces contraintes. De plus, la sécurité des mises à jour doit être assurée sans recourir à un OS supervisé, ce qui impose des exigences strictes en matière de ressources et de fiabilité.

## Architecture et mécanismes

SecuCode s’appuie sur une PUF SRAM intrinsèque pour authentifier chaque dispositif avant l’installation d’un nouveau firmware. La PUF génère un identifiant matériel unique à partir des variations physiques de la mémoire, ce qui rend la reproduction ou la falsification quasi impossible. Le protocole de mise à jour, étendu à partir d’un cadre récent de Texas Instruments, intègre cette authentification dans le flux ISO‑18000‑6C, le standard de communication utilisé par les CRFID. Ainsi, la mise à jour est effectuée de manière sécurisée, même en présence d’alimentation intermittente, grâce à un mécanisme de reprise d’état qui conserve l’état de la PUF et du firmware en cours d’installation.

## Implémentation et résultats

Une implémentation complète de SecuCode a été réalisée et testée sur un ensemble de dispositifs CRFID. Les expériences ont démontré la conformité aux normes ISO‑18000‑6C, la compatibilité avec les compilateurs et les outils de mise à jour existants, ainsi qu’une faible empreinte mémoire et un temps de mise à jour acceptable pour les contraintes énergétiques. Les mesures de sécurité ont confirmé que l’authentification PUF empêche efficacement les attaques par falsification ou par injection de firmware malveillant.

## Voir aussi

- [[SecuCode Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computat]]
- [[Plan]]
- [[Flight plan]]
- [[Flight level]]
- [[Flight planning]]
- [[Network address translation]]