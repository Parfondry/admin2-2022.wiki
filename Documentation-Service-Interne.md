Le SOA externe et interne diffèrent par qui peut envoyer et recevoir des requêtes. Le SOA interne ne recevra comme son nom l'indique que des requêtes interne c'est à dire les requêtes venant du réseau locale d'une entreprise, par exemple les employés. Alors que le SOA externe gérera les requêtes venant de l'extérieur (internet) et certaines informations seront public. Cela signifie que la maintenance et le troubleshooting seront globalement les même entre les deux. Vous trouverez ci-dessous les informations qui diffères par rapport au SOA externe.(Les informations du externe se trouvent dans la section relatif) 

### Organisation des configurations

Les fichiers de configuration du service "Service interne" se trouvent [ici](https://github.com/Parfondry/admin2-2022/tree/main/Services%20Internes)

Ils sont organisés de la manière suivante :

### Dossier [resolver](https://github.com/Parfondry/admin2-2022/tree/main/Services%20Internes/resolver)

Contient la configuration du resolver situé sur un docker.

### Dossier [Soa interne](https://github.com/Parfondry/admin2-2022/tree/main/Services%20Internes/SOA%20interne)
On a les fichiers qui nous permettent de configurer notre zone. 
Dont le fichier de configuration de la zone [db.intranet.m1-1.ephec-ti.be](https://github.com/Parfondry/admin2-2022/blob/main/Services%20Internes/SOA%20interne/db.intranet.m1-1.ephec-ti.be)

### Dossier [samba](https://github.com/Parfondry/admin2-2022/tree/main/Services%20Internes/samba)
Sert au partage de fichier.

### Dossier [intranet](https://github.com/Parfondry/admin2-2022/tree/main/Services%20Internes/intranet)
Fichiers pour la configuration de l'intranet.

## Maintenance

Voir [ici](https://github.com/Parfondry/admin2-2022/wiki/Documentation-du-service-DNS)

Une fois dans le fichier ```/etc/bind```, il vous suffit de vous rendre dans le fichier désiré, voire ici pour les spécifications, pour pouvoir modifier, supprimer et ajouter soit votre site web soit votre nouveau mail. 

* Pour modifier la zone ou en rajouter, il suffit de se rendre dans le fichier : ```named.conf.local``` qui se trouvent dans ```/etc/bind/```.
  * Pour rajouter une zone, il suffit de copier la structure de l'exemple ci-dessus en changeant le nom de la zone (ici intranet.m1-1.ephec-ti.be) qui est notre zone interne 
```
zone "intranet.m1-1.ephec-ti.be" {

	  type master;
    file "/etc/bind/db.intranet.m1-1.ephec-ti.be";
};
```

* Pour rajouter, supprimer ou modifier un ressource record cela se passe dans ce fichier : ```db.intranet.m1-1.ephec-ti.be.``` qui se trouvent dans ```/etc/bind/```.

```
$ ORIGIN m1-1.ephec-ti.be.
$TTL	3600
@	    IN	    SOA	    ns.intranet.m1-1.ephec-ti.be.   root.m1-1.ephec-ti.be. (

		    		    2017060101  ; serial
                                    86400       ; refesh 
                                    3600        ; retry 
                                    3600000     ; expire 
                                    3600        ; minimun

; name servers - NS record
@				IN	NS			ns.intranet.m1-1.ephec-ti.be.
ns				IN	A	176.96.231.196


;Serveur Web
b2b			IN	A	176.96.231.196;
www			IN	A	176.96.231.196;

resolv			IN     A              176.96.231.195

```
### Afin d'ajouter un nouveau service : 

1. Dans le dossier du service nouvellement crée ajouter le ```Dockerfile``` et les fichiers de configurations.
2. Ajouter le nouveau service dans le docker compose selon la même structure que pour les autres services.
3. Rajouter le service dans le fichier de zone du Soa interne.
4. Rajouter aussi le service dans la reverse zone.

## Troubleshooting
Voir [ici](https://github.com/Parfondry/admin2-2022/wiki/Documentation-du-service-DNS)

La commande ```dig @localhost intranet.m1-1.ephec-ti.be``` peut aussi être utilisé pour le SOA interne et ainsi nous permettre de vérifier l'accessibilité. 

Pour déboguer votre conteneur :
```
docker logs -f <nom_conteneur>
```
### Tester à l’aide de la requête nslookup  
```
nslookup <IP>
```
Cela vous fournira des informations sur l'adresse du serveur DNS et la réponse du A records. 

Exécutez la commande suivante et vérifiez si le serveur DNS est accessible à partir des ordinateurs des utilisateurs.
```
nslookup <user name> <IP>
```
* Si le programme de résolution renvoie l’adresse IP du client, le serveur n’a aucun problème.

* Si le programme de résolution renvoie une réponse « défaillance du serveur » ou « requête refusée », la zone est probablement suspendue, ou le serveur est probablement surchargé. 

Utilisation de host : 
```
host <IP>
```
Cela vous dira rapidement si le le nom de domaine existe.
 
### Tester la connexion au soa interne

```
ping intranet.m1-1.ephec-ti.be
```
### Tester le partage de fichier samba
Vérifier si le port 139 de samba est bien accessible.

* Dans le conteneur
```nmap <ip server>``` 

Globalement la commande ```nmap -p <port>``` vous dira si le port en question est bien ouvert.


## Erreurs fréquentes
Voir [ici](https://github.com/Parfondry/admin2-2022/wiki/Documentation-du-service-DNS)

-Port déjà utilisé par un autre service --> stopper le processus en cours sur le dit port 
- Erreur de configuration des IP.