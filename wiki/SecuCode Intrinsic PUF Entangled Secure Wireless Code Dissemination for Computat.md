# SecuCode: Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computational RFID Devices

SecuCode est un mécanisme de mise à jour logicielle sans fil sécurisé, conçu spécifiquement pour les dispositifs RFID computationnels (CRFID). Ces appareils, alimentés exclusivement par l’énergie captée dans l’environnement, offrent une simplicité de déploiement et une autonomie sans batterie, mais posent des défis uniques en matière de sécurité, notamment pour les mises à jour de firmware.

## Contexte et défis
Les CRFID combinent la lecture RFID et des capacités de calcul, permettant la collecte de données et l’exécution de tâches simples. Leur alimentation intermittente, leurs ressources limitées et l’absence d’un système d’exploitation supervisé rendent les mises à jour sans fil particulièrement fragiles. Les protocoles standards, tels que ISO‑18000‑6C, ne garantissent pas l’intégrité ou l’authenticité du firmware transféré, exposant les dispositifs à des attaques de falsification ou de reprogrammation malveillante.

## Architecture de SecuCode
SecuCode introduit une entanglement entre la fonction physique non clonable (PUF) basée sur la mémoire SRAM du dispositif et le protocole de mise à jour. La PUF fournit une identité matérielle unique et difficile à reproduire, servant de clé d’authentification pour chaque mise à jour. Le mécanisme s’appuie sur un cadre de mise à jour de firmware fourni par Texas Instruments, étendu pour intégrer la PUF sans ajouter de charge computationnelle significative. De plus, SecuCode reste entièrement compatible avec le protocole ISO‑18000‑6C, assurant une adoption aisée dans les systèmes existants.

## Évaluation et résultats
Une implémentation complète de SecuCode a été réalisée et testée sur un échantillon de dispositifs CRFID. Les expériences démontrent la conformité aux normes industrielles, une faible latence de mise à jour malgré l’alimentation intermittente, et une robustesse contre les attaques de reprogrammation. Les mesures de performance montrent que l’intégration de la PUF n’introduit pas de surcharge notable, et que la sécurité est renforcée grâce à l’authentification matérielle.

## Voir aussi
[[Semantic network]], [[Network theory in risk assessment]], [[Template-Based Graph Clustering]], [[Blind contour drawing]], [[Insect flight]]