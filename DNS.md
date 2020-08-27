## Installation

Sur le VPS utilisé la commande:

`sudo apt-get -y bind9`

Modifier ensuite la configuration des fichiers par défaut qui se trouve dans `/etc/bind/` par ceux présent sur le git.
Démarrer le service avec la commande:

`sudo service bind9 start`

## Configuration

Vous trouverez les fichier de configuration dans : `/etc/bind/` du VPS.
La configuration se fait principalement dans le fichier named.conf.local. Celle-ci reprend l'access list de nos employés internes et la configuration des 2 views(internal pour les employés et external pour n'importe quel tiers).
Ensuite le fichier de zone externe se trouve dans le directory externals. Il permet à tout le monde d'avoir accès à tous nos services sauf à l'intranet. L'intranet est donc configuré dans le fichier de zone interne qui reprend une copie de notre fichier de zone externe plus l'ajout de l'intranet.

## Maintenir

Si des modifications sont à effectuer il faut arrêter le service:

`sudo service bind9 stop`

Vous pourrez alors modifier les fichiers de configuration décrit si dessus et relancer le service avec:

`sudo service bind9 start`

## Procédure de validation

La vérification se fait via la commande DIG:

`dig -t SOA theys.ephec-ti.be`

`dig -t NS theys.ephec-ti.be`

`dig SRV _sip. _tcp.theys.ephec-ti.be`

`dig SRV _sip. _udp.theys.ephec-ti.be`


## Troubleshooting

La commande `DIG`
`netstat -nltpu` pour voir si le status des ports.


