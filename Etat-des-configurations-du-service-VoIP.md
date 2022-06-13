# Organisation des fichiers de configurations

Tous les fichiers de configuration sont disponible dans le [fichier config](https://github.com/Parfondry/admin2-2022/tree/main/VoIP/config).

Ils sont organisé en 4 fichiers : 

* sip.conf : Contient les informations nécessaire au fonctionnement du service VoIP.

* users.conf : Contient la liste de tous les utilisateurs.

Pour ajouter un nouvel utilisateur, il suffit d'ajouter les lignes ci-dessous à la suite du fichier users.conf en modifiant les éléments suivants. 

Voici un exemple avec le directeur.
```
[100]				   ; Numéro SIP
username = directeur               ; Nom d'utilisateur
secret=P4ssw0rd			   ; Mot de passe
context = directeur-context        ; Contexte (exploité par le fichier extensions.conf)
mailbox = 100
```

Pour la modification ou la suppression d'un utilisateur, il n'y a que les éléments ci-dessus à modifier ou supprimer du fichier users.conf en fonction du poste. 

* extensions.conf : Contient le routage/redirection des différents appels. 

Pour l'ajout d'un nouvel utilisateur, il suffit d'ajouter les lignes ci-dessous à la suite du fichier extensions.conf en modifiant les éléments nécessaire.

Voici un exemple avec le secrétaire.
```
[secretaire-context]

exten => 200,1,Dial(SIP/${EXTEN},20)                     ; Lorsqu'on appel le 200, après 20 secondes,
exten => 200,2,VoiceMail(200@secretaire_voicemail,u)     ; l'appel passe automatiquement sur la boite vocal
exten => 200,3,Hangup                                    ; ensuite, l'appel est coupé.

exten => *200,1,VoiceMailMain(200@secretaire_voicemail)  ; Appel au 200, sonne au secrétariat
exten => n,2,Hangup

exten => 100,1,Goto(directeur-context,${EXTEN},1)        ; Appel au 100, sonne à la direction
exten => 300,1,Goto(atelier-context,${EXTEN},1)          ; Appel au 300, sonne à l'atelier. (Ajouter
                                                         ; autant de ligne ci-contre que besoin pour la redirection au différents postes).
```

Pour la modification ou la suppression d'un utilisateur, il n'y a que les éléments ci-dessus à modifier ou supprimer du fichier extensions.conf en fonction du poste. 

* voicemail.conf : Contient les éléments nécessaire pour la messagerie vocal de tous les utilisateurs. 

Pour l'ajout d'un nouvel utilisateur, il suffit d'ajouter les lignes ci-dessous à la suite du fichier voicemail.conf en modifiant les éléments nécessaire.

Voici un exemple avec le secrétaire.
```
[secretaire_voicemail]          ; Context (Lié au context notifié dans users.conf)
200 => 3107, secretaire         ; Numéro SIP => Mot de passe à définir, username
```

# Installation du service

Création d'un Dockerfile permettant de créer l'image docker.

* Mise à jour + Installation d'asterisk et des dépendances :

`RUN apt-get -y update && apt-get -y upgrade`

`RUN apt-get install dnsutils net-tools asterisk -y`

Copie des fichiers de configuration dans le répertoire /etc/asterisk/

```
COPY config/sip.conf /etc/asterisk/sip.conf
COPY config/users.conf /etc/asterisk/users.conf
COPY config/extensions.conf /etc/asterisk/extensions.conf
COPY config/voicemail.conf /etc/asterisk/voicemail.conf
```

Lancement du service

`ENTRYPOINT [ "/usr/sbin/asterisk", "-f" ]`