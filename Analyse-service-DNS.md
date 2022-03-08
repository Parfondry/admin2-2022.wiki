# Besoins techniques

L’entreprise à besoin mettre en place différents services accessibles depuis un réseau externe:

* Un site vitrine sur le domaine www.woodytoys.be
* Un site pour professionnel sur le domaine b2b.woodytoys.be
* Un accès au service mail
* Un accès au service de voip

Pour répondre à cela nous devons mettre en place un DNS externe (SOA) contenant tous les fichiers de zone nécessaires pour accéder aux sous domaines mentionnés.

# Identification et comparaison des solutions possibles

## Descriptif de la solution nécessaire
Il existe énomément de solutions disponibles sur le marché pour mettre en place un serveur DNS.

Techniquement, il faut pouvoir mettre en place un SOA (Start Of Authority) et un résolveur.

Le DNS doit à minima pouvoir être installé sur un système d'exploitation de type Unix avec une préférence pour un support complet de toutes les platformes.

Le DNSSEC (Domain Name System Security Extensions) doit être disponible ainsi que le support d'adresse IPv6.

Enfin, une solution gratuite est souhaitable pour l'entreprise et indispensable pour le prototype mis en place.
 
## Comparatif des solutions disponibles

|   Solution    |      OS        |   SOA      |  Résolveur      |  DNSSEC    |  IPv6 support    |  Prix
| ------------- | ---------------| ---------- | --------------- | ---------- | ---------------- | --------- 
|    Bind 9     | All            |  oui       |   oui           |  oui       |   oui            |  gratuit
|   Dnsmasq     | Linux/Unix     |  oui       |   oui           |  oui       |   oui            |  gratuit
|   PowerDNS    | Linux/Unix     |  oui       |   oui           |  oui       |   oui            |  gratuit
|   Unbound     | All            |  limité    |   oui           |  oui       |   oui            |  gratuit
| Microsoft DNS | Windows        |  oui       |   oui           |  oui       |   oui            |  payant
|   CoreDNS     | All            |  oui       |   oui           |  oui       |   oui            |  gratuit
|   Knot        | Linux/Unix     |via Knot-DNS|via Knot-Resolver|  oui       |   oui            |  gratuit

## Choix et justification de la solution

La solution choisie est Bind (open source sous license MPL 2.0) car il comprend toutes les fonctionnalités nécessaires et répond à l'ensemble des critères. D'autres solutions, comme CoreDNS, par exemple, offrent les fonctionnalités souhaitées mais celle ci sont souvent utilisées pour offrir une solution plus légère et facile à implémenter dans un petit réseau. En plus de répondre aux besoins mentionnés, Bind (Bind9) est le logiciel DNS le plus utilisé au monde ce qui permet d'accéder à une documentation importante à travers le site officiel et les forums de discussions sur le sujet. Les mises à jour sont régulières.

Le choix à été effectué dans le soucis d'offrir la solution la plus complète et capable de gérer un réseau de grande taille. En effet, la sociètè peut être ammenée à évoluer et il faut pouvoir continuer de fournir un service de qualiter et maintenable.

## Eléments de configuration

* Installer Bind9
* Ajout du sous-domaine dans le domaine parent (délégation)
* Créer les fichiers de configurations
> * named.conf (point de départ pointant vers les autres fichiers de configuration)
> * named.conf.default-zones (zones par défaut)
> * named.conf.local (liste des zones locales)
> * named.conf.options (options pour le DNS)
> * fichier de zone (records d'une zone)
* Ajouter les records nécessaires pour chaque service
* Sécuriser le DNS
* Vérification de la configuration

## Sources

* https://www.isc.org/bind/
* https://en.wikipedia.org/wiki/Dnsmasq#:~:text=dnsmasq%20(short%20for%20DNS%20masquerade,not%20in%20the%20global%20DNS.
* https://www.nlnetlabs.nl/projects/unbound/about/
* https://www.powerdns.com/
* https://coredns.io/
* https://www.knot-dns.cz/
* https://azure.microsoft.com/en-us/services/dns/
* https://computingforgeeks.com/bind-vs-dnsmasq-vs-powerdns-vs-unbound/
