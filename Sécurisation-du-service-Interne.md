* Responsable : **Castermane Robin**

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

## Contre-mesures contrant les risques identifiés

<ins>Résolveur et SOA interne</ins>
* Garder le logiciel mise à jour
* Utilisation de DNSSEC 
* Limiter l'accès à la zone interne 

<ins>Web interne</ins>
* Les interfaces web du cloud interne sont accessibles uniquement en HTTPS
* Les bases de données sont adéquatement sécurisées

<ins>Serveur de fichier</ins>
* Groupe avec des privilèges d'accès, de lecture et d'écrite de fichiers.
* Inaccessible de l'extérieur

## Choix des contre-mesures et justification

<ins>Mise en place de DNSsec</ins>

DNSSEC utilise des signatures numériques basées sur la cryptographie à clé publique pour renforcer l'authentification DNS. Avec DNSSEC, les requêtes et les réponses DNS elles-mêmes ne sont pas signées de manière cryptographique, mais les données DNS sont signées par le propriétaire des données.

1. Pour activer DNSSEC, ouvrer le fichier /etc/bind/named.conf.options et ajouter ces deux lignes :

```
dnssec-enable yes;
dnssec-validation auto;
```

2. Générer la clé KSK : 
```
dnssec-keygen -a RSAMD5 -f KSK -b 4096 -n ZONE m1-1.ephec-ti.be
```
3. Générer la clé ZSK :
dnssec-keygen -a RSAMD5 -f ZSK -b 4096 -n ZONE m1-1.ephec-ti.be

4. Importer les clés dans le fichier de zone ```named.conf.local``` :
* $INCLUDE "/etc/bind/keys/l2-7.ephec-ti.be.zsk.key" ;
* $INCLUDE "/etc/bind/keys/l2-7.ephec-ti.be.ksk.key" ;
```
zone “m1-1.ephec-ti.be.” {
                        ..
                        key-directory “/etc/bind/keys”;
                        auto-dnssec maintain;
                        inline-signing yes;
};
```
5. Utilisation de **RNCD**
* rndc reload
* rndc reconfig
* rndc loadkeys m1-1.ephec-ti.be
* rndc signing -list m1-1.ephec-ti.be

6. Redemarrer BIND :
* systemctl restart bind9.service

<ins> Resolver </ins>

* Limiter l'accès de ce services aux IPs de l'entreprise
* Aller dans le fichier ```named.conf.options```
* Ajouter les lignes suivantes :
```allow-query {
		176.96.1.0/24; // Direction
		176.96.2.0/24; // Atelier
		176.96.3.0/24; // Administration
};
```

<ins>Web interne</ins>

* Uniquement accessible en https

HTTPS utilise un protocoles pour l'authentification et le cryptage. Il s'agit de SSL/TL

<ins>Serveur de fichier</ins>

* Contrôler l'accès des fichiers : modifier les permissions sur les fichiers, cela définit quel droit a un utilisateur sur un dossier/fichier particulier. Ces dernières sont implémentées dans ```/etc/samba/smb.conf```.

<ins>Contre-mesures générales</ins>

* Fail2Ban [voir sécurité prototype](https://github.com/Parfondry/admin2-2022/wiki/S%C3%A9curisation-Prototype#fail2ban)
   * Pour bannir les adresses qui tentes des attaques de force brut
* FireWall/UFW [voir sécurité prototype](https://github.com/Parfondry/admin2-2022/wiki/S%C3%A9curisation-Prototype#ufw)
  * Fermer les ports

## Identification des risques résiduels (non-couverts par des contre-mesures)