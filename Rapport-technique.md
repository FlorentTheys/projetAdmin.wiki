## Méthodologie

Le projet demande d'utiliser des containers docker hébergés sur un VPS OVH pour fournir différents services (DNS, Web et VoIP).
J'ai donc décidé de mettre en place un dockerHub pour stocker et transférer plus facilement les images des différents service sur le serveur OVH. 
Un github est aussi mis en place pour facilité la visibilité du travail et pour garder une sauvegarde des fichiers de configuration.

## Etat d'avancement

### DNS

Le service DNS est fonctionnel, j'ai décidé de le configurer avec le système de views qui permet de bien dissocier la configuration interne à la configuration externe.
Malheureusement mon image docker ne fonctionne pas pour le dns, il est donc directement lancé sur le serveur OVH.

### Web

Notre services web est en état de fonctionnement en utilisant un container docker.
Les sites "www" et "b2b" sont accessibles depuis n'importe où, l'intranet quant à lui n'est accessible que pour les utilisateurs souhaités.
Je n'ai pas réussi à mettre en relation ma db et mes sites internets.

### Schéma réseau Woody Toys

J'ai décidé de mettre nos serveurs dans une DMZ afin d’augmenter la sécurité du réseau en isolant bien les services que l’extérieur peut contacter (nos serveurs) par rapport au réseau interne composé des postes de travail des employés de Woody Toys.

J'ai décidé d’isoler aussi la base de données dans un autre sous réseau qui augmente aussi la sécurité, ainsi si une personne malveillante arrive à infiltrer le réseau où se situe les serveurs, il y aura une barrière supplémentaire avant de pouvoir accéder aux données clients sauvegardées dans la base de données.

En ce qui concerne le réseau interne j'ai décidé de découper les activités en trois Vlan:

1. Vlan Direction(172.18.10.0/24): dans lequel nous retrouverons les terminaux de la direction et du secrétariat.
2. Vlan Administration(172.18.20.0/24): nous avons ici regroupé les terminaux de la comptabilité et des commerciaux.
3. Vlan Atelier(172.18.30.0/24): dans lequel nous aurons les postes de travail du hangar et de l’atelier de production.
Pour ce qui est de nos serveurs nous avons décider de les mettre dans le réseau 172.19.0.0/16 et notre base de données dans un sous réseaux en 172.19.10.0/24.

