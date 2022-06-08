## identification des risques : 

### Une attaque DDoS :

Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut être de plusieurs types : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

![Une représentation de l'attaque DDoS](https://www.ovh.com/fr/files/IlluZombie.png)

**Solution :**

_1. Mise en place de  pare-feux pour des attaques d'application sophistiquée_ <br>
_2. Pour notre part, nous avons une couverture [ANTI-DDoS](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer._

### Une attaque (Brute Force) sur le mot de passe :

Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles.
Cette méthode est l'une des plus simple.

**Solution :** 

_1. La meilleur des solutions est de ne plus utiliser de mot de passe, mais l'authentification par clé_ <br>
_2. Utilisation de mots de passe robustes_ <br>
_3. Utiliser la plus grande gamme de symboles et de caractères possibles_ <br>
_4. Éviter l’emploi de mots communs_ <br>
_5. Limitation temporelle des connexions_ 

### Attaque sur un port non-utiliser :

Durant la configuration de nos VPS nous utilisons différents services qui nécessitent l'utilisation de ports spécifiques pour leurs utilisations.
Les ports qui n'ont pas utilités devront être fermés afin d'éviter des attaques sur ces ports non-utiliser.

**Solution :**

_1. Vérifier quelle sont les ports ouverts de nos VPS (netstat -taupe |grep LISTEN)_ <br>
_2. N'utiliser que les ports nécessaires aux services (exemple dans mon cas DNS et VOIP ce sont les ports 53 et 5060 qui sont ouverts)_

### Usurpation d'identité  :

L'usurpation d'identité Il est un type de cyberattaque qui emploie de diverses manières la falsification d'identité (spoof).
C'est pour cela que nous utilisons toute connexion à notre VPS en SSH pour notre confidentialité,intégrité et authentification.

**Solution :**

_1. Connexion SSH au VPS (Obligatoire)_ <br>
_2. Désactiver l’authentification par mot de passe_ <br>
_3. Protéger votre clé privée par une passphrase._

## LES CONTRES-MESURES GÉNÉRALE :

### 1. Désactivation de l'authentification par root :<br>

- Root est la cible la plus géante, un utilisateur capable de tout contrôler est une cible prioritaire pour une attaque.<br>

### 2. Connexion SSH <br>

- Le SSH est obligatoire pour une  connexion à distance sécurisée entre moi et la VPS.

### 3. Utiliser un FailBan<br>

- Fail2ban bloque les adresses IP appartenant à des hôtes qui tentent de casser la sécurité du système, pendant une période configurable (mise en quarantaine). 
- Il lit les logs de divers services (SSH, Apache, FTP…) à la recherche d'erreurs d'authentification répétées et ajoute une règle iptables pour bannir l'adresse IP de la source. 

- Il permet de ralentir les attaques par force brute, ainsi que les attaques par déni de service. 

### 4. Consulter régulièrement les logs<br>

Les fichiers journaux d’un serveur  sont des fichiers qui contiennent l’ensemble des événements qui se sont produit au niveau d’un serveur. C’est un historique des requêtes qui ont été adressées au serveur.
Ceux-ci me permettraient de vérifier : 

- les essaies intrusions.
- les attaques DDOS
- les erreurs et me permettre de les déboguer

### 5. Mises à jour des VPS

- Les développeurs des distributions effectuent de nombreuses mises à jour des paquets, très souvent pour des raisons de sécurité. Le maintien à jour de votre distribution est donc un point capital pour sécuriser votre VPS.


# Mise en place de la sécurité sur le VPS

## UFW 

UFW est un nouvel outil de configuration simplifié en ligne de commande de Netfilter, qui donne une alternative à l'outil iptables. UFW devrait à terme permettre une configuration automatique du pare-feu lors de l'installation de programmes en ayant besoin. 

L'outil UFW n'est pas activé par défaut, il vous faut donc avoir les droits administrateur en ligne de commande. Ou de l'installer  **sudo apt-get install ufw**

1. Vérifier le statut actuel :

> sudo ufw status

2. État : actif ou inactif

Activer UFW : ( c’est-à-dire appliquer les règles définies)

> sudo ufw enable

3. Désactiver UFW : (c’est-à-dire ne plus appliquer les règles définies)

> sudo ufw disable

4. Afficher l'état actuel des règles

> sudo ufw status verbose

5. Activer la journalisation 

>  sudo ufw logging on

### Configuration du Pare-Feu

L'entreprise WoodyToys dispose de différents Services,les services tournes sur 3 VPS : 

* VPS Merwane : VOIP,DNS PUBLIC
* VPS Séverin : WEB PUBLIC
* VPS MICKAEL : MAIL

> Pour les 3 VPS une autorisation du port ssh : **sudo ufw allow ssh ou sudo ufw allow 22**

_Le VPS de Merwane doit autoriser les trafics entrants pour le DNS et VOIP:_

> DNS : **sudo ufw allow 53 (Ouverture du port 53 en TCP et UDP)**

> VOIP :  

> PORT SIP
> - **sudo ufw allow 5060/tcp**
> - **sudo ufw allow 5060/udp**

> PORT IAX
> - **sudo ufw allow 4569/tcp**
> - **sudo ufw allow 4569/udp**

_Le VPS de Séverin doit autoriser les trafics entrants pour le WEB:_

> WEB : **sudo ufw allow 'Apache Full'**

apache Full ouvre à la fois le port 80 (trafic Web normal, non chiffré) et le port 443 (trafic chiffré TLS / SSL)

_Le VPS de Mickaël doit autoriser les trafics entrants pour MAIL:_

> MAIL:

> SMTP(S)
> - **sudo ufw allow 25**
> - **sudo ufw allow 587**

> POP3(S)
> - **sudo ufw allow 143**
> - **sudo ufw allow 993**

> IMAP(S)
> - **sudo ufw allow 110**
> - **sudo ufw allow 995**


## fail2ban

fail2ban est une application qui analyse les logs de divers services (SSH, Apache, FTP…) en cherchant des correspondances entre des motifs définis dans ses filtres et les entrées des logs. Lorsqu'une correspondance est trouvée une ou plusieurs actions sont exécutées. Typiquement, fail2ban cherche des tentatives répétées de connexions infructueuses dans les fichiers journaux et procède à un bannissement en ajoutant une règle au pare-feu iptables ou nftables pour bannir l'adresse IP de la source. 

1. Installation de Fail2Ban : 
> **sudo apt-get install fail2ban**

2.  Contrôler si l'installation, c'est bien déroulé :
> systemctl status fail2ban

### Configuration de Fail2Ban 

Les fichiers de configuration de fail2ban se trouve dans **/etc/fail2ban**, 2 fichiers me seront utiles : 

> * fail2ban.conf : C’est le fichier de configuration principal avec les options par défaut pour le service fail2ban.<br>

> * jail.conf : Dans ce fichier, vous trouverez les choses que vous voulez surveiller (fail2ban appelle cela “jails »). Vous définissez ici la configuration principale pour un futur test, comme le port de service et le fichier log concerné<br>

> * Dossier jail.d : Vous allez créer ici un nouveau fichier pour chaque fichier log à surveiller, avec des options spécifiques comme la liste blanche des IP et la durée du bannissement. <br>
>   
> * Dossier filter.d : Enfin, dans ce dossier, vous pouvez créer ou modifier un filtre pour chaque service à surveiller. Un filtre est la définition de ce que vous recherchez dans le fichier journal correspondant


_Sur nos VPS nous travaillerons principalement sur les fichiers fail2ban.conf et jail.conf._

_Configuration du fichier fail2ban.conf_

Le fichier fail2ban.conf n'a pas été modifié,ces directives nous conviennent parfaitement.

_Configuration du fichier jail.conf_

Ce fichier est beaucoup plus intéressant, il contient tous les services à monitorer

1. Vérifiez l'adresse d'envoi des mails d'avertissement : 

> [DEFAULT]
> destemail = he201794@students.ephec.be

2. Pour activer la surveillance d'un service, il suffit de placer la variable « enabled » à « true »
Par défaut la protection du service SSH est activée, pas les autres : Si votre SSH n'écoute pas sur le port 22, pensez à le changer… (port = N° de port) 

> [ssh]
> enabled = true
> port    = ssh
> filter  = sshd
> logpath  = /var/log/auth.log
> maxretry = 6

Dans mon cas j'utilise le VOIP et DNS : 

VOIP : 

> [asterisk]

> port     = 5060,5061
> action   = %(banaction)s[name=%(__name__)s-tcp, port="%(port)s", protocol="tcp", chain="%(chain)s", actname=%(banaction)s-tcp]
>            %(banaction)s[name=%(__name__)s-udp, port="%(port)s", protocol="udp", chain="%(chain)s", actname=%(banaction)s-udp]
>            %(mta)s-whois[name=%(__name__)s, dest="%(destemail)s"]
> logpath  = /var/log/asterisk/messages
> maxretry = 10

DNS : 

> [nsd]

> port     = 53
> action   = %(banaction)s[name=%(__name__)s-tcp, port="%(port)s", protocol="tcp", chain="%(chain)s", actname=%(banaction)s-tcp]
>            %(banaction)s[name=%(__name__)s-udp, port="%(port)s", protocol="udp", chain="%(chain)s", actname=%(banaction)s-udp]
> logpath = /var/log/nsd.log


### Vérifier le bon fonctionnement de votre configuration Fail2Ban

* **sudo fail2ban-client status sshd** : permet de voir qui est en prise , combien de tentatives ...
* **tail -f /var/log/fail2ban.log** : les logs de fail2ban pour voir les actions effectuées