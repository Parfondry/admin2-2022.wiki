## identification des risques : 

### Une attaque DDoS :

Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque DDos  plusieurs variantes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

**Solution :**

_1. Mise en place de  pare-feu pour des attaques d'application sophistiquée_ <br>
_2. Pour notre part, nous avons une couverture [ANTI-DDoS](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer._

### Une attaque (Brute Force) sur le mot de passe :

Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles.
Cette méthode est considéré comme la plus simple. 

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

- Root est la cible prioritaire, un utilisateur capable de tout contrôler est une cible importante pour une attaque.<br>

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

## Mises en places des solutions
## Base

Dans un premier temps, il est important de régulièrement mettre à jour les VPS. Les développeurs des distributions effectuent de nombreuses mises à jour des paquets, très souvent pour des raisons de sécurité.

Les deux étapes suivantes sont à suivre.

La mise à jour de la liste des paquets :
apt-get update

La mise à jour des paquets eux-mêmes :
apt-get upgrade

Cette opération est à effectuer régulièrement afin de conserver un système à jour.

## SSH 
Afin d’accéder plus facilement aux serveurs respectifs des autres membres du groupe, nous avons laissé le port d'écoute ssh sur le port 22. 
Nous avons mis en place sur chacun des VPS un accès en ssh et désactivé la connexion par mot de passe.

1. Générer des clés ssh.
```ssh-keygen```

2. Copiez la sur votre vps.
```ssh-copy-id -i ~/.ssh/id_rsa.pub <user>@<ip user>```
* ou 
  via winscp sous windows en ajoutant la clé publique dans le fichier ```authorized-keys```

3. Connectez vous en ssh sur votre vps.
``` ssh <user>@<ip>```
4. Désactiver l'authentification par mot de passe.
```
sudo nano /etc/ssh/sshd_config
#changer la ligne ci-dessous
PasswordAuthentication no
```
5. Redémarrer le service.
```sudo service sshd restart```

## Accès root

Nous avons retiré l'accès aux VPS via l'utilisateur root avec les étapes suivantes :

Accéder au fichier de configuration de SSH :
nano ```/etc/ssh/sshd_config```

Localiser la ligne ```PermitRootLogin``` :
```
# Authentication: 
PermitRootLogin no 
```
Ici il faut remplacer la ligne ```PermitRootLogin``` de yes à no.

Enfin, il est nécessaire de redémarrer le service SSH pour que les modifications soient prise en compte :
```systemctl restart sshd```

ou

```/etc/init.d/ssh restart```

En ce qui concerne l'accès au root, il n'est maintenant plus possible de l'utiliser lors de la première connexion. Cependant, il est nécessaire de lui changer son mot de passe :

```passwd root```

## Création des utilisateurs avec des droits restreints
Certaines tâches ne demandent pas d'avoir tous les privilèges, c'est pourquoi il est important qu'elles soient effectuées via un utilisateur standard. Ici dans l'exemple, nous avons ajouté l'utilisateur vvandens à chaque vps :

```adduser vvandend```

Les étapes ensuite sont simple à suivre, il suffit d'encoder un mot de passe, les rôles et enfin les informations concernant l'utilisateur.

De plus, il est nécessaire de supprimer l'utilisateur debian
## Fail2ban

Installation :
```apt-get install fail2ban```

Après avoir installé le paquet, il nous sera demandé de modifier le fichier de configuration de fail2ban. Il est donc plus sur d'en faire une copie au préalable :
```cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.conf.backup```

Nos modifications se feront donc dans ce fichier :
```nano /etc/fail2ban/jail.conf```

Pour finir, redémarrer le service fail2ban :
```/etc/init.d/fail2ban restart```

### Vérifier le bon fonctionnement de votre configuration Fail2Ban

* ```sudo fail2ban-client status sshd``` : permet de voir qui est en prise , combien de tentatives ...
* ```tail -f /var/log/fail2ban.log``` : les logs de fail2ban pour voir les actions effectuées

## Pare-feu Linux
```Iptables -L``` (liste les règles existantes)
## UFW
Permet de garder uniquement les ports ouverts.

Installation : ```sudo apt-get install ufw```
Démarrage :    ```service ufw start``` ou ```sudo ufw enable```

Ici, prenons l'exemple de notre serveur Web. Nous devons lui permettre la transmission de paquet tcp sur le port 80 : ```sudo ufw allow 80/tcp sudo ufw allow http/tcp```