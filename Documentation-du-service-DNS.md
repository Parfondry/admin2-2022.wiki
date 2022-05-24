# Documentation du service DNS

## Modification du service

Une fois dans le fichier ```/etc/bind```, il vous suffit de voous rendre dans le fichier desiré, voir ici pour les spécifications, pour pouvoir modifier, supprimer et ajouter soit votre site web ou votre nouveau mail. 

* Pour modifier la zone ou en rajouter, il suffit de se rendre dans le fichier : ```named.conf.local``` qui se trouvent dans ```/etc/bind/```.
* Pour rajouter, supprimer ou modifier un ressource record cela se passe dans ce fichier : ```db.m1-1.ephec-ti.be.``` qui se trouvent dans ```/etc/bind/```.

![fichier de zone ](https://github.com/Parfondry/admin2-2022/blob/main/DNS/m1-1.ephec-ti.be)

## Mise à jour du ou des services

### Maj de Bind.
* Pour mettre a jour bind, vous devez arrêter le service bind : `service named stop` .
* Ensuite, vous devez vérifier si il exister une nouvelle version de bind : `apt-get update bind9`  .(compare les versions et télécharge si nouvelle)
* Pour activer la mises à jour, il faut utiliser : `apt-get upgrade` .
* Puis redemarrer le services : `service named start` .

## Troubleshooting

## Erreurs fréquentes 
