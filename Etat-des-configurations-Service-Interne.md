# Etat de fonctionnement
### L'installation via docker :
* ```docker build . -t <nom image>``` ou se situe le dockerfile.
* ```docker run --name <nom image> -d -p <port> <nom container>``` permet de créer un container baser sur l'image build.
* ```docker exec -it <nom container> /bin/bash ``` permet d'entrer dans le conteneur et d'accéder au différents fichiers de configuration. 

### L'instalation via docker-compose : 

* Rédiger son docker-compose.yml 
* Utiliser la commande : ```sudo docker-compose up -d``` (le -d pour faire tourner le container en arrière-plan ).
* ``` sudo docker-compose down``` pour stop. 

### Le résolveur :
* Configurations des options :
```
options {
        directory "/var/cache/bind";
        
        querylog yes;

        listen-on { any; };
        listen-on-v6 { any; };
       
        allow-query {
                any;
        };

       allow-recursion {
           any;
        };
        recursion yes;
        
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-enable no;
        dnssec-validation no;
};
```

###  Le SOA interne :
  * Configuration des options :
```
options {
        directory "/var/cache/bind";

        querylog yes;
        
        listen-on { any; };
        listen-on-v6 { any; };
        allow-query {
                any;
        };

        // SOA do not accept recursive requests
        allow-recursion {
           none;
        };
        recursion no;
        
        pid-file "/var/run/named/named.pid";
        allow-transfer { none; };
        dnssec-enable no;
        dnssec-validation no;
};
```

* Pour la zone interne :
zone "intranet.m1-1.ephec-ti.be"{

   type master;
   file "/etc/bind/db.intranet.m1-1.ephec-ti.be";
}; 

* Et le fichier de zone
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
@				IN	NS			ns.m1-1.ephec-ti.be.


; name servers - A record
@				  IN	A	176.96.231.195
;@				IN	AAAA	fe80::250:56ff:feaa:91ce
ns				IN	A	176.96.231.195
;				  IN	AAAA	fe80::250:56ff:feaa:91ce

;Serveur Web
b2b			IN	A	176.96.231.196;
www			IN	A	176.96.231.196;
```

### Samba :
* Installation du paquet Samba
```sudo apt install samba``` 

* le fichier [smb.conf](https://github.com/Parfondry/admin2-2022/blob/main/Services%20Internes/samba/smb.conf). Ce fichier se trouve dans ´´´/etc/samba/smb.conf´´´ et permet de configurer Samba.

* Le fichier share.conf décrit la politique de partage des fichiers et se trouve dans ´´´/etc/samba/shares.conf´´´
```
[Public Files]
path = /share/public_files
force user = smbuser
force group = smbgroup
create mask = 0664
force create mode = 0664
directory mask = 0775
force directory mask = 0775
public = yes
writable = yes

[Protected Files]
path = /share/private_files
force user = smbuser
force group = smbgroup
create mask = 0664
force create mode = 0664
directory mask = 0775
force directory mask = 0775
public = yes
writable = no
```



