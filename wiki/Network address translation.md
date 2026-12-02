# Network address translation

La translation d’adresses réseau (NAT) est une technique de mise en correspondance d’un espace d’adresses IP avec un autre en modifiant les informations d’adresse dans l’en-tête IP des paquets lorsqu’ils traversent un dispositif de routage. Elle a été introduite pour éviter d’attribuer une nouvelle adresse à chaque hôte lors du déplacement d’un réseau ou du remplacement d’un fournisseur d’accès Internet incapable de router l’espace d’adresses du réseau. Aujourd’hui, le NAT est un outil indispensable pour préserver l’espace d’adresses global face à l’épuisement des adresses IPv4. Un seul IP routable d’une passerelle NAT peut servir l’ensemble d’un réseau privé.

## Principe de fonctionnement

Le dispositif NAT agit comme un intermédiaire entre un réseau interne (souvent privé) et l’Internet public. Lorsqu’un hôte interne initie une connexion, le NAT remplace l’adresse source privée par une adresse publique (ou un port unique) dans l’en‑tête IP, puis conserve une table de correspondance. Les réponses entrantes sont ensuite redirigées vers le bon hôte interne en inversant la traduction. Cette opération permet à plusieurs machines d’utiliser simultanément la même adresse publique tout en restant isolées du réseau externe.

## Applications et enjeux

Le NAT est largement utilisé dans les réseaux domestiques et d’entreprise pour économiser les adresses IPv4. Il offre également un niveau d’isolation et de sécurité, car les hôtes internes ne sont pas directement accessibles depuis l’extérieur. Cependant, le NAT complique la mise en œuvre de certains protocoles de couche application (tels que FTP ou VoIP) qui intègrent des adresses IP dans leurs données. De plus, la traduction d’adresses peut introduire des latences supplémentaires et compliquer le traçage des flux réseau, ce qui est un sujet d’étude dans le cadre de la [[Network theory in risk assessment]].

## Variantes et normes

Les variantes les plus courantes de NAT sont le NAT statique, où une correspondance fixe est définie, et le NAT dynamique (ou PAT, port address translation), qui attribue dynamiquement des ports aux connexions. Le protocole [[RFC 3021]] définit les règles de traduction pour IPv6, bien que l’usage de NAT soit moins répandu dans ce dernier en raison de son espace d’adresses suffisant. Néanmoins, certains déploiements hybrides utilisent encore le NAT pour des raisons de compatibilité ou de sécurité.

## Voir aussi

[[Network theory in risk assessment]], [[Semantic network]], [[Diagrammatology]], [[Template-Based Graph Clustering]], [[SecuCode Intrinsic PUF Entangled Secure Wireless Code Dissemination for Computat]]