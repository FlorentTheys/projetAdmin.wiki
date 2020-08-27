## Méthodologie

Le projet demande d'utiliser des containers docker hébergés sur un VPS OVH pour fournir différents services (DNS, Web et VoIP).
J'ai donc décidé de mettre en place un dockerHub pour stocker et transférer plus facilement les images des différents service sur le serveur OVH. 
Un github est aussi mis en place pour facilité la visibilité du travail et pour garder une sauvegarde des fichiers de configuration.

## Etat d'avancement

### DNS

Le service DNS est fonctionnel, j'ai décidé de le configurer avec le système de views qui permet de bien dissocier la configuration interne à la configuration externe.
Malheureusement mon image docker ne fonctionne pas pour le dns, il est donc directement lancé sur le serveur OVH.

### Web

Le service web est en état de fonctionnement en utilisant un container docker.
Les sites "www" et "b2b" sont accessibles depuis n'importe où, l'intranet quant à lui n'est accessible que pour les utilisateurs souhaités.
Je n'ai pas réussi à mettre en relation ma db et mes sites internets.

### VoIP

Le VoIP est globalement fonctionnel, chaque poste interne respecte les règles qui ont été imposées. Le service n'est cependant pas installé sur un docker mais est directement lancé à partir du serveur.

## Schémas réseau Woody Toys

J'ai décidé de mettre les serveurs dans une DMZ afin d’augmenter la sécurité du réseau en isolant bien les services que l’extérieur peut contacter (les serveurs) par rapport au réseau interne composé des postes de travail des employés de Woody Toys.

J'ai décidé d’isoler aussi la base de données dans un autre sous réseau qui augmente aussi la sécurité, ainsi si une personne malveillante arrive à infiltrer le réseau où se situe les serveurs, il y aura une barrière supplémentaire avant de pouvoir accéder aux données clients sauvegardées dans la base de données.

En ce qui concerne le réseau interne j'ai décidé de découper les activités en trois Vlan:

1. Vlan Direction(172.18.10.0/24): regroupant les terminaux de la direction et du secrétariat.
2. Vlan Administration(172.18.20.0/24): composé des terminaux de la comptabilité et des commerciaux.
3. Vlan Atelier(172.18.30.0/24): dans lequel se trouvera les postes de travail du hangar et de l’atelier.
Pour ce qui est des serveurs j'ai décidé de les mettre dans le réseau 172.19.0.0/16 et la base de données dans un sous réseaux en 172.19.10.0/24.

Pour ce qui est du schéma prototype, étant en travail individuel tous les services se retrouvent donc sur un seul VPS. Les services seront protégés grâce au service fail2ban.

## Difficultés rencontrées

### Docker
J'ai eu beaucoup de difficultés avec docker. Je ne comprends toujours pas pourquoi mon dns ne fonctionne pas avec mon fichier docker. Mon docker pour le web fonctionne mais je n'arrive pas à installer en plus certbot dessus pour pouvoir mettre en place le HTTPS. De ces deux mauvaises expérience de docker j'ai préféré tout de suite faire le VoIP sur le VPS pour pouvoir me concentrer d'avantage sur sa bonne configuration.
### VoIP
Je n'ai pas réussi à trouver comment faire une configuration pour que seulement certain poste puisse joindre l'extérieur.

## Monitoring

Il peut être intéressant de faire du monitoring sur les différents services. En effet, le monitoring permet de surveiller que:
* Le service n'est pas attaquer.
* Les performances soient bonnes.
* Le service soit toujours en activité.
* La charge de travaille soit pas trop importante pour le serveur.

L'utilisation d'un logiciel de surveillance, tel que Nagios ou Zabbix par exemple, peut donc apporter une plus-value à toutes infrastructures informatiques.

## Bilan

Dans l'ensemble les services sont fonctionnelles mais pourraient largement être améliorer. Le dns fonctionne bien mais sans être dans un container docker. Le web n'arrive pas à joindre la DB et n'est pas en https mais les sites publiques sont joignable de partout et l'intranet seulement en local. Le VoIP fonctionne globalement bien mais peut être améliorer.