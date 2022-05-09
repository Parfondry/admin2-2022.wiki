# Besoin techniques
L'entreprise a besoin :

* un serveur SOA (permet d'affirmer que le serveur interrogé est le serveur qui gère la zone demandée.)
* un serveur ERP
* un serveur résolveur (permet de faire des requêtes récursives)
* une base de donnée MySQL (permettant de stocker les données relatives au site web)

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
### Résolveur et SOA
1. Bind 9 est un serveur DNS. C'est le plus régulièrement utilisé sur les systèmes Unix et le plus documenté. C'est également l'un des meilleurs au niveau sécurité.
2. Dnsmasq est un serveur qui permet de fournir différent services: DHCP, DNS, TFTP, ... et est compatible avec DNSSEC.
3. Powerdns est un serveur DNS qui permet grâce à des bases de données MySQL de gérer différents noms de domaines. Il est compatible avec DNSSEC et les adresse IP V6.

# Comparatif
| Server DNS | Authoritative | Recursive | Secondary mode | DNSSEC | IPV6 | gratuit          | Interface    |
|------------|---------------|-----------|----------------|--------|------|------------------|--------------|
| dnsmasq    | partiel       | oui       | non            | oui    | oui  | oui              | command line |
| bind       | oui           | oui       | oui            | oui    | oui  | oui              | command line |
| powerdns   | oui           | oui       | oui            | oui    | oui  | oui              | command line |

### Résolveur et SOA

Bind 9

Avantages
* Utilisé par 80% des serveur DNS.
* Sa documentation est l'une des plus complète.
* BIND 9 est une réécriture complète. Il est meilleur au niveau de la sécurité.
* Compatibilité avec le DNSSEC et IPv6.

Inconvénients
* Consomme beaucoup de mémoire.

Powerdns

Avantages
* Compatibilité avec DNSSEC.

Inconvénients
* Documentation moyenne.

Dnsmasq

Avantages
* Permet la mise en cache des requêtes DNS, augmente sa vitesse d’exécution.
* Compatibilité avec le DNSSEC et IPv6.

Inconvénients
* Assez peu de documentation.

# Choix, descriptif précis et justification de la solution

### Résolveur et SOA
Nous avons décidé d'utiliser Bind 9 car il est compatible avec DNSSEC pour la sécurité et compatible avec l'adressage ipv6. 

Il est également l'un des serveurs DNS les plus souvent utilisés et possède une documentation très complète.  Bind9 permet aussi de faire resolver, SOA et offre beaucoup d'outils pour la gestion d'un name server.

Bind9 est également l'un des seuls servers DNS qui s'occupe de toutes les fonctionnalités de base.

### ERP
Pour l'ERP, nous allons utiliser Apache. Il permet de traiter du PHP et est parfaitement adéquat pour la gestion du trafic du site de Woodytoys.

Il offre un hébergement stable, performant et rapide d'accès. Apache peut être configuré dynamiquement en fonction besoins de Woodytoys et est très bien sécurisé ce qui en fait pour l'instant l'un des hébergeur web le plus utilisé au monde.

# Différents éléments de configuration
### ERP
 * ajouter les site dans le serveur web.
 * ajouter un virtual hosting pour le web.
 * lier le site et la base de donnée.
### Résolveur et SOA
 modifier les fichiers du DNS
 * ajouter un fichier db.local
 * ajouter un fichier named.conf.internal
 * Intégrer le fichier named.conf.internal au fichier named.conf
