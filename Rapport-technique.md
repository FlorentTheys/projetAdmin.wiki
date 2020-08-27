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



