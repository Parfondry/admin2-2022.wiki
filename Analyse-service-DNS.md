Responsable : Robin Castermane

# Besoins techniques

L’entreprise à besoin mettre en place différents services accessibles depuis un réseau externe:

* Un site vitrine sur le domaine www.m1-1.ephec-ti.be (woodytoys)
* Un site pour professionnel sur le domaine b2b.m1-1.ephec-ti.be (woodytoys)
* Un accès au service mail
* Un accès au service de voip

Pour répondre à cette question, nous devons mettre en place un DNS externe (SOA) qui contient tous les fichiers de zone nécessaires pour accéder aux sous-domaines mentionnés ci-dessus.

# Identification et comparaison des solutions possibles

## Descriptif de la solution nécessaire
Il existe de nombreuses solutions sur le marché pour mettre en place des serveurs DNS.

Techniquement, quand on parle de serveur DNS, il faut pouvoir mettre en place un **SOA** (Start Of Authority) et un **résolveur**.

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

La solution choisie est Bind (open source sous license MPL 2.0) car elle contient toutes les fonctionnalités nécessaires et respecte tous les critères. Par exemple, d'autres solutions telles que CoreDNS fournissent les fonctionnalités requises mais celle ci sont souvent utilisées pour offrir une solution plus légère et facile à implémenter dans un petit réseau. En plus de répondre aux besoins mentionnés ci-dessus, Bind (Bind9) est le logiciel DNS le plus utilisé au monde offrant un accès à une documentation importante via des sites officiels et des forums de discussion. De plus, les mises à jour y sont régulières.

Le choix a été fait de fournir la solution la plus complète capable de gérer de grands réseaux. En fait, la société peut avoir besoin d'évoluer et doit pouvoir continuer à fournir des services de haute qualité et durables.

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
