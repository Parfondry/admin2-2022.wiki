# Etat des configurations du service DNS


### Installation pour notre serveur DNS : 


### Fichier de configuration : 

La configuration de notre serveur DNS est divisé en 4 fichiers : 

1. [named.conf] : 

Le fichier principal pour une configuration à l'aide de BIND9. Je pourrais mettre toute ma configuration dans ce seul fichier, mais pour avoir une configuration propre, j'ai préféré juste inclure le fichier qui contient les options de ma configuration, la configuration locale du serveur DNS et notre zone. 

2.  [named.conf.options] : 

Ce fichier contient l'ensemble des options de configuration du serveur DNS. C'est sur ce fichier ou nous définirons la sécurité, gérer les accès, contrôler les requêtes ... .

3. [named.conf.local] : 

Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine. Il permet aussi l'ajout ou les suppressions de zones pour l'instant, je n'ai que mon domaine "m1-1.ephec-ti.be". `

4. [db.m1-1.ephec-ti.be] : 

Mon fichier de zone contenant tous les enregistrements nécessaires pour le domaine "m1-1.ephec-ti.be". . [Exemple](https://github.com/Parfondry/admin2-2022/blob/main/DNS/m1-1.ephec-ti.be)

### Etapes de configuration 

1. Une fois bind installé, dans notre cas via un Dockerfile et non installé directement sur le vps, on build l'image avec notre Dockerfile puis on run un container de cette image. On a maintenant un container possédant bind et une configuration basique de DNS.

2.Modification des différents fichiers présentés ci-dessus pour votre propre domaine.

# Etat de fonctionnement

### Votre fichier named.conf 

* Définition des différents fichiers utilisés. ( nous avons choisis de diviser en plusieurs fichiers)

```
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
```
### Votre fichier named.conf.local

* Pour rajouter votre zone. 
  * Example avec la zone m1-1.ephec-ti.be
```
//
// Do any local configuration here
//

// Consider adding the 1918 zones here, if they are not used in your
// organization
//include "/etc/bind/zones.rfc1918";

zone "m1-1.ephec-ti.be" {
	type master;

	file "/etc/bind/db.m1-1.ephec-ti.be";
};

```

### Votre fichier named.conf.options

* Rajouter les options de configuration ci-dessous.

```
//Ce fichier contient l'ensemble des options de configuration du serveur DNS. 
options {
	directory "/var/cache/bind";

	querylog yes;

	listen-on { any; };
	allow-query { any; };

	// If there is a firewall between you and nameservers you want
	// to talk to, you may need to fix the firewall to allow multiple
	// ports to talk.  See http://www.kb.cert.org/vuls/id/800113

	// If your ISP provided one or more IP addresses for stable 
	// nameservers, you probably want to use them as forwarders.  
	// Uncomment the following block, and insert the addresses replacing 
	// the all-0's placeholder.

	// forwarders {
	// 	172.17.0.2;
	// };

	//========================================================================
	// If BIND logs error messages about the root key being expired,
	// you will need to update your keys.  See https://www.isc.org/bind-keys
	//========================================================================

	dnssec-enable yes;
	dnssec-validation auto;

	
	recursion no;
	allow-transfer { none; };
	auth-nxdomain no;    # conform to RFC1035
	listen-on-v6 { any; };
};

```

### Création de notre fichier de zone. 

* Pour cela, faites la commande ```cp [options] db.local db.<votre_zone> ```
* Une fois le fichier copié (si il n'existe pas, il sera crée automatiquement), édité le. 
* Modifier le  m1-3.ephec-ti.be par <votre_domain_name>
```
$ ORIGIN m1-1.ephec-ti.be.
$TTL	3600
@	    IN	    SOA	    ns.m1-1.ephec-ti.be.   root.m1-1.ephec-ti.be. (

		        2	        ; Serial
			3600		; Refresh
			600		; Retry
			86400		; Expire
			600 	        ; Negative Cache TTL
			)


;Nom de serveur faisant autoriter sur le domaine m1-1.ephec-ti.be.
m1-1.ephec-ti.be.      IN      NS      ns.m1-1.ephec-ti.be.



;Le nom de mon serveur assigner à son IP
ns			IN	A	<ip name server>          #remplacer par l'ip de votre name server

; Serveur Mail
mail			IN	A	<ip mail server>          #remplacer par l'ip de votre mail server
@			IN	MX	10	mail.m1-1.ephec-ti.be.
```
### Construire l'image à partir du Dockerfile.

* Créer une image : ```docker build -t [image-name] ```.

### Construire le conteneur à partir de l'image précédente.

* Créer un container : ```docker run -tid -p [container-port]:[host-machine-port] --name [container-name] [image-name]```

* Exemple : ```docker run -dit -p 53:53 -p 53:53/udp --name bind bind:latest```

* Pour lancer le container : ```docker start <id_container>``` (les 2 premiers caractère de l'id suffise)