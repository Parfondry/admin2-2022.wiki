Responsable : **Castermane Robin**

## Script automatisant la configuration d'un firewall pour le serveur mail

Dans cette section vous retrouverez un script d'automatisation permettant d'installer et de configurer les règles de firewall pour un serveur accueillant le service mail.

1. Téléchargement des fichiers

Dans un premier temps il va falloir télécharger le fichier ```download.sh``` via la commande : 

* ```curl -o https://raw.githubusercontent.com/Parfondry/admin2-2022/mail/script_auto/firewall_mail/download.sh```

Après cela, il sera nécessaire de changer les permissions du fichier afin d'installer correctement le script : 

* ```chmod 777 download.sh```

Et enfin exécuter le script : 

* ```./download.sh```

2. Explication du script

```
sudo apt-get install ufw

sudo ufw allow ssh

sudo ufw allow 25/tcp
sudo ufw allow 465/tcp
sudo ufw allow 110/tcp
sudo ufw allow 995/tcp
sudo ufw allow 143/tcp
sudo ufw allow 993/tcp
sudo ufw allow 587/tcp

sudo ufw enable

sudo ufw status
```

Dans un premier temps, ce script installe le paquet ```ufw``` et permet (allow) la communication **ssh**, très important ici étant donné que nous ne voulons pas couper cette dernière, en quoi il nous serait impossible de se connecter à nouveau au vps via ssh.

Dans un second temps, il permet (allow) aux différents ports du services mail de communiquer avec l'extérieur. La [liste](https://github.com/Parfondry/admin2-2022/wiki/Etat-des-configurations-du-service-Mail#ports-ouvert-sur-le-serveur-mail) des ports utiles pour le service mail.

Et enfin il active **ufw** et affiche les ports ouvert, vous devriez apercevoir ceci si l'installation réussit : 

```
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere                  
25/tcp                     ALLOW       Anywhere                  
465/tcp                    ALLOW       Anywhere                  
110/tcp                    ALLOW       Anywhere                  
995/tcp                    ALLOW       Anywhere                  
143/tcp                    ALLOW       Anywhere                  
993/tcp                    ALLOW       Anywhere                  
587/tcp                    ALLOW       Anywhere                   
22/tcp (v6)                ALLOW       Anywhere (v6)             
25/tcp (v6)                ALLOW       Anywhere (v6)             
465/tcp (v6)               ALLOW       Anywhere (v6)             
110/tcp (v6)               ALLOW       Anywhere (v6)             
995/tcp (v6)               ALLOW       Anywhere (v6)             
143/tcp (v6)               ALLOW       Anywhere (v6)             
993/tcp (v6)               ALLOW       Anywhere (v6)             
587/tcp (v6)               ALLOW       Anywhere (v6)     
```