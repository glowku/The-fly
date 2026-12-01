# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé, conçu spécifiquement pour les dispositifs RFID computationnels (CRFID). Ces appareils, alimentés exclusivement par l’énergie électromagnétique, présentent des contraintes uniques : alimentation intermittente, ressources de calcul limitées et absence de système d’exploitation supervisé. SecuCode répond à ces défis en associant une fonction physique non clonable (PUF) intégrée à la mémoire SRAM aux protocoles de mise à jour firmware existants.

## Contexte et défis des CRFID

Les CRFID représentent une nouvelle catégorie d’objets connectés sans batterie, capables de collecter, traiter et transmettre des données grâce à l’énergie captée dans l’environnement. Leur architecture sans système d’exploitation et leur cycle d’alimentation fragmenté compliquent la distribution sécurisée de firmware. Les mises à jour sans fil doivent être à la fois légères, fiables et résistantes aux attaques, tout en respectant les contraintes énergétiques.

## Architecture et mécanismes de SecuCode

SecuCode intègre la PUF SRAM, un primitive de sécurité matérielle intrinsèque, dans le protocole de mise à jour. La PUF génère un identifiant unique et non reproductible à chaque démarrage, permettant d’authentifier l’appareil sans stockage externe de clés. Le protocole de mise à jour, compatible avec le standard ISO‑18000‑6C, étend le cadre de mise à jour firmware de Texas Instruments. Ainsi, le firmware est signé, vérifié et installé uniquement si la réponse PUF correspond à la valeur attendue, garantissant l’intégrité et l’authenticité du code distribué.

## Évaluation, conformité et performances

Une implémentation complète de SecuCode a été réalisée et testée sur un échantillon de dispositifs CRFID. Les expérimentations démontrent la conformité aux normes ISO, la compatibilité avec les protocoles existants et l’efficacité énergétique du mécanisme. Les mesures de performance montrent que la génération de la réponse PUF et la vérification du firmware ajoutent un délai négligeable, tout en assurant une protection robuste contre les tentatives de falsification ou d’injection de code malveillant.

## Voir aussi

- [[What Would a Graph Look Like in This Layout A Machine Learning Approach to Large]]
- [[Diagrammatology]]
- [[Semantic network]]
- [[Network theory in risk assessment]]
- [[SecuCode Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computat]]