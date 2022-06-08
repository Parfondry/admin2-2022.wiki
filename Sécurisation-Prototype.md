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
Nous avons mis en place sur chacun des VPS un accès en ssh et la connexion par mot de passe désactivé.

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

## Création des utilisateurs avec des droits restreints
Certaines tâches ne demandent pas d'avoir tous les privilèges, c'est pourquoi il est important qu'elles soient effectuées via un utilisateur standard. Ici dans l'exemple, nous avons ajouté l'utilisateur vvandens à chaque vps :

```adduser vvandend```

Les étapes ensuite sont simple à suivre, il suffit d'encoder un mot de passe, les rôles et enfin les informations concernant l'utilisateur.

De plus, il est nécessaire de supprimer l'utilisateur debian
Nous avons également encodé nos clés ssh dans nos VPS
## Fail2ban
C'est un système de prévention contre les intrusions dont le but est de bloquer les adresses IP inconnues qui tentent de pénétrer dans notre système. Ce logiciel est essentiel afin de se prémunir contre toute attaque brutale contre nos services.

Installation :
```apt-get install fail2ban```

Après avoir installé le paquet, il nous sera demandé de modifier le fichier de configuration de fail2ban. Il est donc plus sur d'en faire une copie au préalable :
```cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.conf.backup```

Nos modifications se feront donc dans ce fichier :
```nano /etc/fail2ban/jail.conf```

Pour finir, redémarrer le service fail2ban :
```/etc/init.d/fail2ban restart```

## Pare-feu Linux
```Iptables -L``` (liste les règles existantes)
## UFW
Permet de garder uniquement les ports ouverts.

Installation : ```sudo apt-get install ufw```

Ici, prenons l'exemple de notre serveur Web. Nous devons lui permettre la transmission de paquet tcp sur le port 80 : ```sudo ufw allow 80/tcp sudo ufw allow http/tcp```