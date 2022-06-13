Le SOA externe et interne diffèrent par qui peut envoyer et recevoir des requêtes. Le SOA interne ne recevra comme son nom l'indique que des requêtes interne c'est à dire les requêtes venant du réseau locale d'une entreprise, par exemple les employés. Alors que le SOA externe gérera les requêtes venant de l'extérieur (internet) et certaines informations seront public. Cela signifie que la maintenance et le troubleshooting seront globalement les même entre les deux. Vous trouverez ci-dessous les informations qui diffères par rapport au SOA externe.(Les informations du externe se trouvent dans la section relatif) 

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

Pour déboguer votre conteneur :
```
docker logs -f <nom_conteneur>
```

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
