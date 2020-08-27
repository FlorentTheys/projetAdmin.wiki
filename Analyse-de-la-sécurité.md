## VPS

### Risques
* Hacking du VPS pour prendre possession de nos identifiant.
* Vol de données.
* Force brute du SSH qui permet de prendre le contrôle du vps.
* Malware


### Solutions
* désactiver le root du VPS, mettre en place des mots de passe utilisateurs costaud (plus de 12 caractères variés)
* Mettre en place une connection ssh qui permet une liaison sécurisé entre son poste de travail et le vps.
* Mise en place du service Fail2ban pour éviter les tentatives de force brute.
* Mise en place d'un firewall.
* Mise en place d'un anti-virus.

## DNS

### Risques
* TCP SYN Flood Attacks: Un type de DDOS qui va inonder le serveur de requête de connection TCP jusqu'au moment ou le serveur se déconnecte.
* UDP Flood Attack: Aussi un DDOS mais cette fois une inondation des requête UDP jusqu'à ce que le serveur lâche.
* Cache Poisoning Attacks: Va empoisonner le cache DNS pour envoyer des requêtes à des sites malveillants.
* Man in the Middle Attacks: Va prendre le contrôle de la structure DNS et acheminer les demandes vers des sites malveillants.

### Solutions
* Garder le serveur DNS mise à jour.
* Empêcher les requête récursive.
* Mettre un place un logiciel.

## Web
* DOS attack: attaque qui inonde le serveur de query.
* SQL injection: 
