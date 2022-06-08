# Sécurisation du service DNS

## Identification des risques

* ### Le Spoofing
Le Spoofing, ou l'usurpation en français, a pour but de rediriger les visiteurs d'un site vers un site tier généralement malicieux. Le pirate utilise soit une faille au niveau du serveur soit une faiblesse du protocole DNS. Le but du pirate est de récupérer le numéro d'identification d'une requête DNS et ensuite utiliser ce numéro pour envoyer une réponse au client et rediriger le client vers son adresse ip.


* ### Le cache poisoning
Le cache poisoning, ou empoisonnement du cache, consiste à modifier les DNS records d'un serveur pour rediriger le trafic vers le site voulu par le pirate.

* ### Denial of Service (DoS)
Le déni de service consiste à inonder un serveur DNS de requête pour le rendre inaccessible aux clients.

* ### Attaque de domaine fantôme
L'attaque consiste a attaqués les résolveurs Dns pour saturés l'utilisation de leurs ressources car les résolveurs tentent de résoudre ces domaines fantômes. Mais il est impossible les résoudre. Le but du pirate est, grâce à la saturation, de causer des défaillances dans les services dns. 


## Les contre-mesures

### Cache poisoning

* Restreindre les requêtes récursives (requêtes).
* Stockez les enregistrements DNS uniquement associés aux noms de domaine.
* Limitez les réponses aux requêtes DNS aux informations réellement associées au domaine.

### Mettre à jour Bind9 :

* ```sudo apt-get update;```
* ```sudo apt-get upgrade -y;```
* ```sudo apt-get install bind9 bind9-doc dnsutils;```

### Dnssec
* Configurer Dnssec pour que si le pirate répond à la place du serveur DNS le client se rendra compte de la situation grâce à la clef Dnssec.

* Désactiver le transfert de zone si on ne dispose que d'un serveur DNS pour éviter l'envoi des fichiers de zones à un autre serveur.

* Cacher la version de Bind installée sur le serveur pour entraver la recherche de faille.

### Domaines fantômes 

* Augmenter le nombre de clients récursifs
* Restreindre les requêtes récursives pour chaque serveur, en plus de restreindre les requêtes ( requêtes ) par zone.

## Les configurations des contre-mesures

Tout d'abord, On configure Dnssec pour cela : <a href="https://www.digitalocean.com/community/tutorials/how-to-setup-dnssec-on-an-authoritative-bind-dns-server-2">Configurer Dnssec</a>.

Ensuite, on modifie la commande `allow-transfer { none; };` dans le fichier **named.conf.options**. Cette commande n'autorise pas le transfert des fichiers de zone.

Enfin, on ajoute `version "Unknown";` dans le fichier **named.conf.options** ce qui camouflera la version de Bind installée sur le serveur.

### Empêcher les récursions et le transfert de zone (SOA)
Le serveur ayant le rôle de SOA, il est important d'empêcher le transfert de zone et les requêtes récursives. On évite ainsi d'être attaqué par un grand nombre de requêtes de ce type parfois utilisées pour une attaque ddos afin de crash le serveur DNS. Pour ce faire on modifie les options suivantes dans la configuration:

```
recursion no;
allow-transfer { none; };
```
=> Dans named.conf.options (tout le service) ou named.conf.local (pour une zone en particulier)


Source principale : <a href="https://www.it-connect.fr/securiser-dns-bind9-serveur-unique%ef%bb%bf/">IT Connect</a><br>
Comprendre le Dnssec : <a href="https://youtu.be/p4cehmHRUmw">Video Dnssec</a><br>
Configurer Dnssec : <a href="https://www.digitalocean.com/community/tutorials/how-to-setup-dnssec-on-an-authoritative-bind-dns-server-2">Tuto</a>

https://www.informatique-mania.com/securite/les-principaux-types-dattaques-dns-et-comment-les-empecherslug/
