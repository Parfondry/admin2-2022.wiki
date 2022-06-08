# Organisation des fichiers de configurations

Tous les fichiers de configuration sont disponible dans le [fichier config](https://github.com/Parfondry/admin2-2022/tree/main/VoIP/config).

Ils sont organisé en 4 fichiers : 

* sip.conf : Contient les informations nécessaire au fonctionnement du service VoIP.

* users.conf : Contient la liste de tous les utilisateurs. Pour faciliter l'ajout d'utilisateur, nous utilisons le template ci-dessous.

Template
```
[general]
hasvoicemail = yes
hassip = yes
hasiax = no
callwaiting = yes
threewaycalling = yes
callwaitingcallerid = yes
canpark = yes
cancallforward = yes
callreturn = yes
callgroup = 1
pickupgroup = 1
```
Ajout d'un nouvel utilisateur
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

* extensions.conf : Contient le routage des différents appels. 

Exemple d'ajout d'un nouvel utilisateur
```
[secretaire-context]

exten => 200,1,Dial(SIP/${EXTEN},20)
exten => 200,2,VoiceMail(200@secretaire_voicemail,u)
exten => 200,3,Hangup

exten => *200,1,VoiceMailMain(200@secretaire_voicemail)
exten => n,2,Hangup

exten => 100,1,Goto(directeur-context,${EXTEN},1)
exten => 300,1,Goto(atelier-context,${EXTEN},1)
exten => 400,1,Goto(hangar-context,${EXTEN},1)
exten => 500,1,Goto(comptable-context,${EXTEN},1)
exten => 600,1,Goto(commerciaux-context,${EXTEN},1)
```

* voicemail.conf : Contient les éléments nécessaire pour la messagerie vocal de tous les utilisateurs. 

Exemple d'ajout d'un nouvel utilisateur
```
[secretaire_voicemail]
200 => 3107, secretaire
```

# Organisation du Dockerfile

* Mise à jour + Installation d'asterisk et des dépendances :

`RUN apt-get -y update && apt-get -y upgrade`

`RUN apt-get install dnsutils net-tools asterisk -y`

Copie des fichiers de configuration dans le container docker

```
COPY config/sip.conf /etc/asterisk/sip.conf
COPY config/users.conf /etc/asterisk/users.conf
COPY config/extensions.conf /etc/asterisk/extensions.conf
COPY config/voicemail.conf /etc/asterisk/voicemail.conf
```

Lancement d'asterisk

`ENTRYPOINT [ "/usr/sbin/asterisk", "-f" ]`