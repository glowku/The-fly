# API

Une **API** (Application Programming Interface) est une interface logicielle qui permet à deux systèmes informatiques ou à deux programmes de communiquer entre eux. Elle définit un ensemble de règles, de formats et de protocoles que les développeurs doivent suivre pour exploiter un service ou une fonctionnalité fournie par un autre logiciel. En pratique, une API peut être exposée sous forme de bibliothèques, de services Web, de sockets ou de tout autre mécanisme de communication interprocessus.

## Fonctionnement et composantes

Une API se compose généralement de deux parties : la **spécification** et l’**implémentation**.  
- La **spécification** est un document ou un standard qui décrit les points d’entrée, les paramètres attendus, les types de données échangés et les éventuelles erreurs retournées. Elle sert de référence pour les développeurs qui souhaitent consommer l’API.  
- L’implémentation est le code réel qui respecte cette spécification et expose les services. Un système qui respecte la spécification est dit **implémenter** ou **exposer** l’API.

Les API peuvent être **publices** (exposées à toute communauté de développeurs) ou **privées** (utilisées uniquement au sein d’une organisation). Elles favorisent la modularité, la réutilisation de code et la séparation des responsabilités dans les architectures logicielles.

## Rôle dans les systèmes autonomes

Dans le domaine des **agents autonomes**, les API jouent un rôle crucial. Elles permettent à un agent de demander des services (par exemple, localisation, planification ou accès à des capteurs) à d’autres composants sans connaître les détails internes de leur fonctionnement. Ainsi, l’agent peut évoluer de manière indépendante tout en restant compatible avec l’écosystème logiciel dans lequel il opère.

## Sécurité et gouvernance

La mise en place d’une API nécessite également une attention particulière à la sécurité. Les mécanismes d’authentification (OAuth, JWT, clés API) et de contrôle d’accès (ACL, rôles) sont souvent intégrés à la spécification pour protéger les données échangées. De plus, la gouvernance des API (versionnement, dépréciation, documentation) assure la pérennité et la compatibilité des services au fil du temps.

## Voir aussi

[[Autonomous agent]], [[API specification]], [[Implementation]], [[Software interface]], [[Service Web]], [[Modularité]]