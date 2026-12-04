# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé conçu spécifiquement pour les dispositifs RFID computationnels (CRFID). Il associe la fonction physique non clonable (PUF) intégrée à la mémoire SRAM d’un appareil à un protocole de mise à jour firmware, afin de surmonter les contraintes d’alimentation intermittente, de puissance de calcul limitée et l’absence de système d’exploitation supervisé. Le système est entièrement compatible avec le protocole ISO‑18000‑6C et s’appuie sur une extension d’un cadre de mise à jour firmware fourni par Texas Instruments.

## Contexte et défis

Les dispositifs CRFID représentent une nouvelle catégorie d’objets connectés à l’Internet des objets, fonctionnant sans batterie grâce à la récupération d’énergie électromagnétique. Leur architecture « sans système d’exploitation » rend la distribution sécurisée de mises à jour logicielles particulièrement complexe. Les défis majeurs incluent la gestion d’alimentations irrégulières, la faible capacité de calcul et la nécessité de garantir l’intégrité et l’authenticité du firmware sans recourir à des mécanismes lourds.

## Architecture et mécanismes de SecuCode

SecuCode introduit une entanglement entre la PUF SRAM intrinsèque d’un CRFID et le protocole de mise à jour. La PUF génère un identifiant unique et difficilement clonable à chaque cycle d’alimentation, servant de clé d’authentification pour le firmware. Le processus de mise à jour se déroule en plusieurs étapes : (1) le lecteur génère un challenge et reçoit la réponse PUF, (2) le firmware est chiffré et signé à l’aide de la clé dérivée de la PUF, et (3) le dispositif vérifie l’authenticité avant d’appliquer la mise à jour. Cette approche élimine le besoin de stockage persistant de clés et garantit que chaque mise à jour est liée à l’état matériel actuel de l’appareil.

## Évaluation et performances

Une implémentation complète de SecuCode a été réalisée et testée sur des plateformes CRFID conformes aux normes ISO‑18000‑6C. Les expérimentations ont montré une conformité totale aux exigences de sécurité de l’industrie, tout en maintenant des temps de mise à jour raisonnables malgré les contraintes énergétiques. Les mesures de latence indiquent que la génération de la réponse PUF et la vérification du firmware ajoutent un surcoût de l’ordre de quelques millisecondes, ce qui reste acceptable pour la plupart des applications IoT. En outre, la robustesse contre les attaques par clonage matériel a été démontrée grâce à la nature non clonable de la PUF SRAM.

## Voir aussi
- [[Semantic network]]
- [[Network theory in risk assessment]]
- [[Plan]]
- [[Flight plan]]
- [[Flight level]]
- [[Flight planning]]
- [[Network address translation]]
- [[SecuCode Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computat]]
- [[Template-Based Graph Clustering]]
- [[Blind contour drawing]]
- [[Insect flight]]
- [[Windhover]]