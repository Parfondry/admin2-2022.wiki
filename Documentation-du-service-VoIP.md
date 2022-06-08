# Organisation des configurations

Les fichiers de configuration du service VoIP se trouvent ici : [Config VoIP](https://github.com/Parfondry/admin2-2022/tree/main/VoIP)

Ils sont organisés de la manière suivante : 

* Un Dockerfile qui permet d'installer asterisk

* Un fichier contenant toutes les configs du service VoIP
  * extensions.conf : Permet de gérer le rootage des différents appels sur le serveur.
  * sip.conf : Permet de déterminer les adresses que les utilisateurs utilisent et le port d'écoute.
  * user.conf : Permet de gérer les valeurs pour la configuration de différents utilisateurs. L'ajout d'un nouvel utilisateur peut se faire facilement.
  * voicemail.conf : Permet d'avoir un système de messagerie pour laisser un message lorsqu'un utilisateur n'est pas disponible.

# Maintenance
## Procédure pour mettre à jour asterisk : 

* Pour arrêter le service : `service asterisk stop`
* Pour créer une sauvegarde des anciens fichiers : `cp "FichierSource" "FichierDestination"`
* Pour mettre à jour asterisk : `apt-get update` `apt-get update asterisk`
* Pour redémarrer le service : `service asterisk start`

## Procédure en cas d'ajout d'un nouvel utilisateur

* Dans [user.conf](https://github.com/Parfondry/admin2-2022/blob/main/VoIP/config/users.conf)
```
[numero de poste]
username = <name>
type = <type>			     
host = <type>			
dtmfmode = rfc2833		 
disallow = all			  
allow = ulaw			      
secret = <psw>		  
context = <context-user>     
transfer = yes
mailbox = <numero>
```

* Dans [extensions.conf](https://github.com/Parfondry/admin2-2022/blob/main/VoIP/config/extensions.conf)
```
[<nom du contexte>]
exten => [numero],1,Dial(SIP/{EXTEN},20)
exten => [numero],2,Hangup
```

* Dans [voicemail.conf](https://github.com/Parfondry/admin2-2022/blob/main/VoIP/config/voicemail.conf)
```
<numero> => <MDP>, <nom zone>
```

Ensuite, relancer asterisk pour que le nouvel utilisateur soit pris en compte.

## Procédure en cas de départ d'un employé

* Dans user.conf : Supprimer les différentes lignes en lien avec le poste de l'utilisateur ayant quitté l'entreprise.
* Dans voicemail.conf : Supprimer la configuration de la boite vocale de l'utilisateur ayant quitté l'entreprise.
* Dans extensions.conf : Supprimer les routes en lien avec l'utilisateur ayant quitté l'entreprise.

# Troubleshooting

## Procédures et collecte d'information

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug : 

* Vérifier le statut du service : `service asterisk status`

* Les logs : Ils sont accessible dans `/var/log/asterisk`

* Les logs des erreurs : Ils sont accessible dans `/var/log/asterisk/cdr-csv`

* La perte de paquets : Cette commande permet de voir le nombre de paquet envoyé et reçu ce qui nous donne le taux de perte de paquets lorsque l'on est en appel : `asterisk -rx 'core show channels'`

* Les utilisateurs connecté : Il est possible de voir les utilisateurs connecté en utilisant `asterisk -rx 'sip show peers'`. Un tableau est ensuite renvoyé contenant le poste, l'adresse IP, son état, ...

### Ne fonctionne pas : 

* Voicemail ne fonctionne pas lorsque l'on appel un poste ou personne n'est connecté, l'appel raccroche automatiquement après quelques secondes.