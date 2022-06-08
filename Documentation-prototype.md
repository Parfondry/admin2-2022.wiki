Responsable : **Castermane Robin**

# Maintenance des VPS

## Connexion
Pour une première connexion avec un vps sous ubuntu, le nom d’utilisateur est student48 (par exemple) et le password est fourni par ovh.

La connexion des VPS se fait via ssh.

* Linux - Mac Os : 
   * ```ssh utilisateur@ip_du_vps```
   * tappez ensuite le mot de passe de l'utilisateur ou le mot de passe de votre clé publique

* Sous Windows : 
   * Installer le logiciel **PUTTY**
   * Entrer l’ip fournie par ovh et le port ssh (22 par défaut)
   * La configuration peut être sauvegardée et chargée par la suite

## Mise à jour

Après s'être connecté au vps, la commande permettant de les mettre à jour est : ```sudo apt-get update && sudo apt-get upgrade```

Gestion des utilisateurs : 

* Lister les utilisateurs
```cat /etc/passwd```
* Ajouter un utilisateur
```adduser ‘nom’```
* Supprimer un utilisateur
```userdel ‘nom’```
* Modifier le password
```passwd ‘nom’```
* Sudoers
```usermod -aG sudo ‘nom’ (permet d’ajouter un utilisateur aux sudoers)```

## Création d'un clé SSH + l'importe sur le VPS

* Linux - Mac Os : 
   * ```ssh-keygen -t rsa -b 4096```
   * ```ssh-copy-id -i ~/.ssh/id_rsa.pub utilisateur@ip_du_vps```
* Windows : étape disponible sur PUTTY

Nous préférons ici utiliser ssh-copy-id afin de copier les clés ssh. Copier/Coller manuellement contient toujours un risque.

## Installation de docker et docker-compose 

[Docker](https://docs.docker.com/desktop/linux/install/)

[Docker-compose](https://docs.docker.com/compose/install/)

# Déploiement des services sur les VPS

## VPS de Robin

Service déployé : 
 * Base de données pour le mail
 * Mail 

## Pour la base de données mail (MySQL) : 

  * curl -o https://raw.githubusercontent.com/Parfondry/admin2-2022/mail/Mail/ddb/download.sh
  * chmod 777 download.sh
  * ./download.sh
  * sudo mysql_secure_installation
  * sudo mysql -u root -p
  * mysql> source \home\user\dbmail\ 

## Pour le service Mail :

 * Avoir au préalable indiquer son MX record dans le fichier de zone DNS
```
@           MX  10  mail.m1-1.ephec-ti.be.
mail        A   AdresseIpVPS 
```
 * Installer un certificat SSL : ```sudo certbot certonly --standalone```
 * curl -o https://raw.githubusercontent.com/Parfondry/admin2-2022/mail/Mail/download.sh
  * chmod 777 download.sh
  * ./download.sh

## VPS Mickaël 

Service déployé 
 * SOA interne 
 * Resolveur

## Pour le service DNS externe :

* créer un fichier download.sh qui curl tous les fichiers de configs
* curl -o https://raw.githubusercontent.com/Parfondry/admin2-2022/main/DNS/test/download.sh
* chmod 777 download.sh
* ./download.sh
* sudo docker build -t dns .
* sudo docker run -dit -p 53:53 -p 53:53/udp --name dns dns:latest
* sudo docker-compose up -d

## Pour le service intranet :
* créer un fichier download.sh qui curl tous les fichiers de configs
* curl -o https://raw.githubusercontent.com/Parfondry/admin2-2022/main/Services%20Internes/download.sh
* chmod 777 download.sh
* ./download.sh
* sudo docker build -t resolveur_intern .
* sudo docker build -t soa_intern .
* sudo docker run -dit -p 53:53 -p 53:53/udp --name soa_intern soa_intern:latest
* sudo docker build -t posteuserinterne:latest .
* sudo docker build -t samba .
* sudo docker-compose up -d

## VPS Nathan

Service déployé 
 * VoIP
 * Web

## Pour le service VoIP :
* créer un fichier download.sh qui curl tous les fichiers de configs
* curl -o https://raw.githubusercontent.com/Parfondry/admin2-2022/voip/VoIP/download.sh
* chmod 777 download.sh
* ./download.sh
* sudo docker build -t voipim .
* sudo docker run -it -p 5060:5060/udp --name=voip voipim

## Pour le service Web:
* créer un fichier download.sh qui curl tous les fichiers de configs
* curl -o https://raw.githubusercontent.com/Parfondry/admin2-2022/web/Web/download.sh
* chmod 777 download.sh
* ./download.sh
* sudo docker build -t webim .
* sudo docker-compose up -d