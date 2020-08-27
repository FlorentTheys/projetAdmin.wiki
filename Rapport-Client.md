## Cahier des charges

La société WoodyToys, fabricant de jouet en bois, souhaite mettre à jour son infrastructure d'hébergement des services informatiques car leur structure actuelle est vieillissante. 
L'entreprise m'a donc contacté pour mettre en place trois services(dns, web, et VoIP).

## Traduction des besoins

WoodyToys me demande donc de mettre en place: 

* Un plan d'adressage ip des postes de l'entreprise. Ces postes devront avoir accès aux services internes et externes. Pour se faire un service DNS permettra aux employés d'avoir accès aux services et permettra aussi à ces services d'être accessible depuis l'extérieur de l'entreprise.
* Un service web permettant d'avoir un site vitrine donnant une grande visibilité sur les produits vendus par la société. Il est également demandé de pouvoir héberger un site b2b permettant la revente des jouets créés par WoodyToys.
L'entreprise devra aussi avoir un site intranet accessible seulement pour les employés de WoodyToys.
* Un service de téléphonie IP permettant à l'entreprise d'être contacter de l'extérieur. De plus, les employés auront eux aussi des postes permettant d'avoir une communication interne gratuite via leurs téléphones IP.

## Solutions techniques

### DNS

Je recommande d'utiliser bind9, car il s'agit du leader en matière de service DNS depuis de nombreuses années. Il est gratuit et offre une plus grande stabilité que leurs concurrents comme
powerDNS ou ns1

### Web

Pour ce qui est des serveurs web je conseille d'utiliser un serveur NGINX, open source (donc gratuit). Il offre de meilleurs performances que son concurrent directe qu'est Apache.

### VoIP

Sans trop d'hésitation je conseille d'utiliser asterisk qui est le leader des PBX gratuit, il permet d'avoir une large gamme de fonctionnalité et est le fondateur des PBX open source ce qui le rend plus complet que ses concurrents comme FreePBX ou SIP Foundry.
 
### Besoins de maintenance

Je conseille de mettre en place un système de monitoring des services. Il existe de nombreux logiciel comme Nagios, Cacti ou Nagios. Un monitoring permettra de prévenir tout problème et de surveiller le bon fonctionnement des services qui auront été mis en place.

### Rapport de déploiement

### DNS
Le DNS est intégralement fonctionnelle et peut être utilisé par l'entreprise.

### Web
Les accès vers les sites sont mis en place, cependant le lien n'a pas pu être effectué avec la base de données.

### VoIP
Le réseau interne est correctement configuré, il manque toutefois le point d'accès contact qui permet d'être "proprement" appelé de l'extérieur.




