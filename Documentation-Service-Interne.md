### Organisation des configurations

Les fichiers de configuration du service "Service interne" se trouvent [ici](https://github.com/Parfondry/admin2-2022/tree/main/Services%20Internes)

Ils sont organisés de la manière suivante :

### Dossier [resolver](https://github.com/Parfondry/admin2-2022/tree/main/Services%20Internes/resolver)

Contient la configuration du resolver situé sur un docker.

### Dossier [Soa interne](https://github.com/Parfondry/admin2-2022/tree/main/Services%20Internes/SOA%20interne)
On a les fichiers qui nous permettent de configurer notre zone. 
Dont le fichier de configuration de la zone [db.intranet.m1-1.ephec-ti.be](https://github.com/Parfondry/admin2-2022/blob/main/Services%20Internes/SOA%20interne/db.intranet.m1-1.ephec-ti.be)

### Dossier samba
Sert au partage de fichier.

## Maintenance

Voir [ici](https://github.com/Parfondry/admin2-2022/wiki/Documentation-du-service-DNS)

## Troubleshooting
Voir [ici](https://github.com/Parfondry/admin2-2022/wiki/Documentation-du-service-DNS)

### Tester la connexion au soa interne

```
ping intranet.m1-1.ephec-ti.be
```
### Tester le partage de fichier samba
Vérifier si le port 139 de samba est bien accessible.

* Dans le conteneur
```nmap <ip server>``` 


## Erreurs fréquentes
Voir [ici](https://github.com/Parfondry/admin2-2022/wiki/Documentation-du-service-DNS)
