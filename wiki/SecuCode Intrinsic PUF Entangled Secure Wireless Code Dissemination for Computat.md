# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé, conçu spécifiquement pour les dispositifs RFID computationnels (CRFID). Il intègre une fonction physique non clonable (PUF) basée sur la mémoire SRAM pour authentifier les mises à jour, tout en restant compatible avec les protocoles de communication existants, notamment ISO‑18000‑6C. Cette approche permet de surmonter les contraintes d’alimentation intermittente, de puissance de calcul limitée et l’absence de système d’exploitation supervisé propres aux CRFID.

## Contexte et défis
Les dispositifs CRFID tirent leur énergie de l’environnement, ce qui les rend dépourvus de batterie et très sensibles aux coupures d’alimentation. Cette intermittence rend difficile l’exécution de protocoles de mise à jour classiques, qui supposent une disponibilité continue de la puissance et d’un système d’exploitation. De plus, la faible capacité de calcul et la taille réduite de ces dispositifs limitent l’utilisation de mécanismes cryptographiques lourds. Enfin, l’absence de supervision expose les dispositifs à des attaques de mise à jour malveillantes.

## Architecture de SecuCode
SecuCode relie la PUF SRAM intrinsèque du dispositif à un protocole de mise à jour firmware. Le processus commence par la génération d’une identité unique à partir de la PUF, qui sert à signer et à vérifier les paquets de mise à jour