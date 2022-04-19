# Besoin techniques
L'entreprise a besoin :

* des postes utilisateurs
* un serveur SOA (permet d'affirmer que le serveur interrogé est le serveur qui gère la zone demandée.)
* un serveur ERP
* un serveur résolveur (permet de faire toutes les requêtes récursives)

# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
### Résolveur et SOA
1. Bind 9 serveur dns crée en 1980.
2. Dnsmasq serveur dns crée en 2001.
3. Powerdns serveur dns crée en 1999.

### Résolveur et SOA

Bind 9

Avantages
* Utilisé par 79% des serveur DNS.
* Sa documentation est très complète.
* BIND 9 est une réécriture complète il est donc mieux considéré sur le plan de la sécurité.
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
* Permet la mise en cache des requêtes DNS ce qui lui permet d’augmenter sa vitesse d’exécution.
* Compatibilité avec le DNSSEC et IPv6.

Inconvénients
* la documentation est moyenne.