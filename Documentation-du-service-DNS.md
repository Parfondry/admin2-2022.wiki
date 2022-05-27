# Documentation du service DNS

## Modification du service

Une fois dans le fichier ```/etc/bind```, il vous suffit de vous rendre dans le fichier désiré, voire ici pour les spécifications, pour pouvoir modifier, supprimer et ajouter soit votre site web soit votre nouveau mail. 

* Pour modifier la zone ou en rajouter, il suffit de se rendre dans le fichier : ```named.conf.local``` qui se trouvent dans ```/etc/bind/```.
* Pour rajouter, supprimer ou modifier un ressource record cela se passe dans ce fichier : ```db.m1-1.ephec-ti.be.``` qui se trouvent dans ```/etc/bind/```.

[fichier de zone ](https://github.com/Parfondry/admin2-2022/blob/main/DNS/m1-1.ephec-ti.be)

## Mise à jour du ou des services

### Maj de Bind.
* Pour mettre à jour bind, vous devez arrêter le service bind : `service named stop` .
* Ensuite, vous devez vérifier s'il existe une nouvelle version de bind : `apt-get update bind9`  .(compare les versions et télécharge si nouvelle)
* Pour activer la mises à jour, il faut utiliser : `apt-get upgrade` .
* Puis redémarrer le service : `service named start` .

## Troubleshooting
Pour interroger directement le serveur DNS de son choix et obtenir de nombreuses informations, en plus de la résolution de noms et la résolution inverse.
On utilise la commande ```dig```

![Image de la commande dig](https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/screenshoot_dig.png)

Comme vous pouvez constater sur l'image ci-dessus la commande dig @localhost m1-1.ephec-ti.be. ou dig @adresse Vps m1-1.ephec-ti.be permet d'interroger le serveur afin d'obtenir une réponse qui ici est bien renvoyé.


Si vous voulez toute les explications sur la configuration c'est [ICI](https://github.com/Parfondry/admin2-2022/wiki/Etat-des-configurations-du-service-DNS) .


Source : https://wiki.debian.org/fr/Bind9





### LOGS

* Pour avoir un aperçu de tous les messages, hormis les connexions des utilisateurs. Aller consulter le fichier ```var/log/syslog```.
* Pour avoir un aperçu des échecs de connexion. Aller consulter le fichier ```var/log/faillog```
* Pour avoir un aperçu des informations de connexion récente de tous les utilisateurs. Aller consulter le fichier ```var/log/lastlog```. Vous devez 
  utiliser la commande ```lastlog``` pour afficher le contenu de ce fichier.
* Pour avoir un aperçu des erreurs lors de la création d'un conteneur : ```docker logs conteneur``` .

Commande : 
* Pour voir "en direct" les logs (tail -f) ```tail -f /var/log/nom_fichier_log```
* Rechercher un paquet en particulier ```grep -R "nom_du_paquet" /var/log/*```
* Avoir les 20 dernières lignes d'un fichier log ```tail -n 20 /var/log/messages |less```


## Erreurs fréquentes
 
### Première erreur

* Le fichier de zone était mal configuré : 
Solution : ```named-checkconf -z```

### Deuxième erreur

* Lors de la création du conteneur docker, nous souhaitons attribuer  le port 53 pour bind. Malheureusement le port était déjà utilisé par un autre processus.

* Solution : On utilise la commande ```netstat -tnaulp | grep :53``` pour savoir quel processus bloque( En mode root). Puis il suffit de désactiver le processus. Attention de ne pas kill le processus car cela peut engendrer des erreurs.