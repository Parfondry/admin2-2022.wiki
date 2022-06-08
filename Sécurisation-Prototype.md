## Base

Dans un premier temps, il est important de régulièrement mettre à jour les VPS. Les développeurs des distributions effectuent de nombreuses mises à jour des paquets, très souvent pour des raisons de sécurité.

Les deux étapes suivantes sont à suivre.

La mise à jour de la liste des paquets :
apt-get update

La mise à jour des paquets eux-mêmes :
apt-get upgrade

Cette opération est à effectuer régulièrement afin de conserver un système à jour.

## SSH et accès root
Afin d’accéder plus facilement aux serveurs respectifs des autres membres du groupe, nous avons laissé le port d'écoute ssh sur le port 22. De plus, nous avons retiré l'accès aux VPS via l'utilisateur root avec les étapes suivantes :

Accéder au fichier de configuration se SSH :
nano ```/etc/ssh/sshd_config```

Localiser la ligne PermitRootLogin :
```
# Authentication: 
PermitRootLogin no
``` 
Ici il faut remplacer la ligne PermitRootLogin de yes à no.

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