* Responsable : **Castermane Robin**

## Sécurité service interne

## Identification des risques

<ins>Résolveur et SOA interne</ins>

* **Attaque pas déni de services** : DDOS ou DOS, saturer de requête le service ce pour le rendre inaccessible.
* **DNS Cache poisonning** : attaque/empoisonnement du cache DNS avec de fausses informations pour rediriger les utilisateurs vers de mauvais sites web.
* **DNS Spoofing** : usurpation d'identité d'un serveur DNS afin de rediriger les utilisateurs.
* **L’ARP poisoning** (empoisonnement ARP) : est un type de cyberattaque qui exploite les faiblesses du protocole ARP (Address Resolution Protocol) très largement utilisé, pour interrompre, rediriger ou espionner le trafic réseau.
* Les phases d’un empoisonnement ARP:
   * L’attaquant choisit une ou plusieurs machines victimes
   * L’attaquant lance des outils et commence l’attaque
   * L’attaquant utilise le trafic qu’il a détourné
* Types d’empoisonnements ARP:
   * Attaque de l’homme du milieu (man-in-the-middle)
   * Attaque DoS (déni de service)
   * Piratage de session

<ins>Web interne</ins>

* **Injection SQL** : elle se produit généralement lorsque l'on demande à un utilisateur une entrée (input), comme son nom d'utilisateur/ID, et au lieu d'un nom/ID, l'utilisateur nous donne une instruction SQL que la base de données exécuteras sans le savoir.
* **Attaque pas déni de services** : DDOS ou DOS, saturer de requête le service ce pour le rendre inaccessible.

<ins>Serveur de fichier</ins>

* **Accès aux fichiers/dossiers confidentiels** : Il ne faut pas que les fichiers partagés en interne deviennent accessibles par des personnes non autorisées ou encore mal intentionnées. Les fichiers internes seront partagés sur un serveur SAMBA, un attaquant peut donc tenter d’accéder aux dossiers confidentiels

## Choix des contre-mesures et justification.

## Identification des risques résiduels (non-couverts par des contre-mesures)