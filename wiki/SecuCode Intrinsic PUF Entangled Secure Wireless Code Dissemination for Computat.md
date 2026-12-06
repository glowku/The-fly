# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé conçu spécifiquement pour les dispositifs RFID computationnels (CRFID). Il exploite la fonction physique unique (PUF) intégrée dans la mémoire SRAM pour authentifier et chiffrer les mises à jour, tout en respectant les contraintes d’alimentation intermittente et de ressources limitées propres aux CRFID. Le protocole est compatible avec les normes ISO‑18000‑6C et s’appuie sur un cadre d’actualisation de firmware fourni par Texas Instruments.

## Fonctionnement

Le cœur de SecuCode repose sur l’entrelacement d’une PUF SRAM avec le protocole de mise à jour. À chaque cycle d’alimentation, la PUF génère un identifiant matériel unique qui sert de clé d’authentification et de base pour le chiffrement des paquets de firmware. Cette approche élimine le besoin d’un système d’exploitation supervisé, car la PUF fournit une source d’entropie fiable et non clonable. Le dispositif vérifie l’intégrité du firmware à l’aide de signatures cryptographiques et ne l’exécute que si la PUF confirme l’authenticité du message, garantissant ainsi la sécurité même en présence d’interruptions d’alimentation.

## Implémentation et performances

Une implémentation complète de SecuCode a été réalisée sur une plateforme CRFID typique. Les tests ont montré une conformité totale aux spécifications ISO‑18000‑6C, ainsi qu’une faible latence de mise à jour malgré les contraintes énergétiques. Les mesures de performance indiquent que la génération de la clé PUF et le chiffrement/ déchiffrement se réalisent en quelques millisecondes, ce qui est compatible avec les cycles d’alimentation courts des dispositifs sans batterie. Sur le plan de la sécurité, l’étude démontre que l’attaque par clonage ou par injection de firmware malveillant est rendue impraticable grâce à l’unicité de la PUF et à l’intégrité cryptographique.

## Voir aussi

* [[Insect flight]]
* [[Chemical defense in insects]]
* [[Defense in insects]]
* [[Thorax (arthropod anatomy)]]