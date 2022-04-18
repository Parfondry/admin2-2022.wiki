# Sécurisation du service DNS


## Identification des risques

* ### Le Spoofing
Le Spoofing, ou l'usurpation en français, consiste pour le pirate à récupérer le numéro d'identification d'une requête DNS soit en écoutant sur le réseau, soit par une faille au niveau du server ou de son OS qui permettrait la prédiction des id. Une fois ce numéro récupéré il suffit au pirate d'envoyer une réponse au client avant celle du DNS pour que le client utilise l'IP du pirate.

* ### Le cache poisoning
Le cache poisoning, ou empoisonnement du cache, consiste à modifier les DNS records d'un serveur pour rediriger le trafic vers le site voulu par le pirate.

* ### Denial of Service (DoS)
Le déni de service consiste à inonder un serveur DNS de requête pour le rendre inaccessible aux clients.

## Les contre-mesures
Configurer Dnssec pour que si le pirate répond à la place du serveur DNS le client se rendra compte de la situation grâce à la clef Dnssec.

Désactiver le transfert de zone si on ne dispose que d'un serveur DNS pour éviter l'envoi des fichiers de zones à un autre serveur.

Cacher la version de Bind installée sur le serveur pour entraver la recherche de faille.

## Les configurations des contre-mesures

Tout d'abord, On configure Dnssec pour cela : <a href="https://www.digitalocean.com/community/tutorials/how-to-setup-dnssec-on-an-authoritative-bind-dns-server-2">Configurer Dnssec</a>.

Ensuite, on rajouter la commande `allow-transfer { none; };` dans le fichier **named.conf.options**. Cette commande n'authorise pas le transfert des fichiers de zone.

Enfin, on ajoute `version "Unknown";` dans le fichier **named.conf.options** ce qui camouflera la version de Bind installée sur le serveur.


Source principale : <a href="https://www.it-connect.fr/securiser-dns-bind9-serveur-unique%ef%bb%bf/">IT Connect</a><br>
Comprendre le Dnssec : <a href="https://youtu.be/p4cehmHRUmw">Video Dnssec</a><br>
Configurer Dnssec : <a href="https://www.digitalocean.com/community/tutorials/how-to-setup-dnssec-on-an-authoritative-bind-dns-server-2">Tuto</a>