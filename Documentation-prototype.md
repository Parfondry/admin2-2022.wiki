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

## Installation de docker et docker-compose 

[Docker](https://docs.docker.com/desktop/linux/install/)
[Docker-compose](https://docs.docker.com/compose/install/)



# Déploiement des services sur les VPS

## VPS de Robin

Service déployé : 
 * Mail 
 * Base de données pour le mail

 ### Installation Service Mail + Db Mail

## VPS Mickaël 

Service déployé 
 * SOA interne 
 * Resolveur

