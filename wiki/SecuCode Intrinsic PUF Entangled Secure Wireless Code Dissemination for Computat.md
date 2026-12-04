# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour de firmware sans fil sécurisé conçu spécifiquement pour les dispositifs RFID à puissance auto‑alimentée (CRFID). Il combine une fonction physique non clonable (PUF) basée sur la mémoire SRAM avec un protocole d’actualisation de firmware, afin de garantir l’authenticité et l’intégrité du code distribué, même dans des environnements où l’alimentation est intermittente et les ressources de calcul sont limitées.

## Contexte et enjeux

Les dispositifs CRFID représentent une nouvelle catégorie d’objets connectés sans batterie, qui récupèrent toute leur énergie via l’antenne radio. Cette approche offre une simplicité de déploiement et une autonomie quasi‑perpétuelle, mais elle introduit des défis majeurs en matière de sécurité. La mise à jour sans fil du firmware doit surmonter l’alimentation intermittente, les capacités de calcul réduites et l’absence d’un système d’exploitation supervisé. Jusqu’à présent, aucune solution n’avait réussi à combiner ces contraintes avec la conformité aux protocoles de communication existants, notamment ISO‑18000‑6C.

## Architecture et fonctionnement

SecuCode entrelace la PUF SRAM intrinsèque du dispositif avec le protocole d’actualisation. La PUF génère un identifiant unique et difficilement reproductible à partir de l’état aléatoire de la mémoire SRAM, ce qui permet d’authentifier le dispositif sans stocker de secrets. Lorsqu’un nouveau firmware est proposé, le serveur de mise à jour signe le paquet avec une clé privée, puis le dispositif vérifie la signature à l’aide de la clé publique et de la valeur de la PUF. Si la vérification réussit, le firmware est décrypté et flashé. Cette approche élimine le besoin d’un stockage persistant de secrets et assure que seules les mises à jour légitimes sont acceptées, même en présence d’interruptions d’alimentation.

## Implémentation et résultats

Une implémentation complète de SecuCode a été réalisée en étendant le cadre de mise à jour de firmware fourni par Texas Instruments. Les tests ont démontré la conformité aux normes ISO‑18000‑6C, la compatibilité avec les dispositifs CRFID existants et une performance acceptable malgré les contraintes de ressources. Les mesures de latence de mise à jour, de consommation énergétique et de résistance aux attaques par rejeu ont été évaluées, confirmant la robustesse du mécanisme.

## Voir aussi

- [[Network theory in risk assessment]]
- [[Knowledge graph]]
- [[Semantic network]]
- [[Template-Based Graph Clustering]]
- [[Flight planning]]