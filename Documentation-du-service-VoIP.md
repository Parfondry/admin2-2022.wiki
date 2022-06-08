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

* Dans user.conf
  * `[numero de poste]username = <name>
     type = <type>			     
     host = <type>			
     dtmfmode = rfc2833		 
     disallow = all			  
     allow = ulaw			      
     secret = <psw>		  
     context = <context-user>     
     transfer = yes
     mailbox = <numero>`