Responsable : **Castermane Robin**

## Testing manuel du bon fonctionnement du service mail

Plusieurs lignes de commande vont être listées ci-dessous. Si toute les commandes répondent de la même manière que dans cette section, alors le service mail fonctionne correctement. Une dépendance du mauvais fonctionnement de ce service peut également venir d'un autre service, le DNS.

1. Vérifier que le DNS est bien activé : 

* ```dig @localhost m1-1.ephec-ti.be``` devrait répondre : 
```
...

status: NOERROR

...

;; QUESTION SECTION:
;m1-1.ephec-ti.be.		IN	A

;; ANSWER SECTION:
m1-1.ephec-ti.be.	604800	IN	A	176.96.231.197

;; AUTHORITY SECTION:
m1-1.ephec-ti.be.	604800	IN	NS	ns.m1-1.ephec-ti.be.

;; ADDITIONAL SECTION:
ns.m1-1.ephec-ti.be.	604800	IN	A	176.96.231.197

...
```


* ```dig @localhost m1-1.ephec-ti.be MX``` devrait répondre : 
```
...

status: NOERROR

...

;; QUESTION SECTION:
;m1-1.ephec-ti.be.		IN	MX

;; ANSWER SECTION:
m1-1.ephec-ti.be.	604800	IN	MX	10 mail.m1-1.ephec-ti.be.

;; AUTHORITY SECTION:
m1-1.ephec-ti.be.	604800	IN	NS	ns.m1-1.ephec-ti.be.

;; ADDITIONAL SECTION:
mail.m1-1.ephec-ti.be.	604800	IN	A	176.96.231.197
ns.m1-1.ephec-ti.be.	604800	IN	A	176.96.231.197

...
```

2. Vérifier sur le serveur mail que les services sont tous actifs : 

* ```sudo systemctl status postfix.service```
```
Active: active (exited)
Main PID: .. (code exited, status=0/SUCCES)
```
* ```sudo systemctl status dovecot.service```
```
Active: active (running)
```
* ```sudo systemctl status mysql.service```
```
Active: active (running) 
Status: "Server is operational"
```
* ```sudo systemctl status opendkim.service```
```
Active: active (running)
```
* ```sudo systemctl status opendmarc.service```
```
Active: active (running)
```

3. Vérifier que le **firewall** ne bloque pas les ports utiles au service mail

* ```sudo ufw status``` 

UFW devrait dans un premier temps être actif, si il ne l'est pas : ```sudo ufw enable```. Après cela, la 1ère commande devrait répondre une liste de ports ouverts (ALLOW).

Comparez maintenant les ports listés avec la [liste](https://github.com/Parfondry/admin2-2022/wiki/Etat-des-configurations-du-service-Mail#ports-ouvert-sur-le-serveur-mail) des ports nécessaire au bon fonctionnement du service mail.

4. vérifier la communication avec la base de données

* ```sudo postmap -q m1-1.ephec-ti.be mysql:/etc/postfix/mysql-virtual-mailbox-domains.cf``` doit répondre **1**
* ```sudo postmap -q directeur@m1-1.ephec-ti.be mysql:/etc/postfix/mysql-virtual-mailbox-maps.cf``` doit répondre **1**
* ```sudo postmap -q robin@m1-1.ephec-ti.be mysql:/etc/postfix/mysql-virtual-alias-maps.cf``` doit répondre **he201674@students.ephec.be**

5. vérifier que l'envoi et la réception de mail

* ```echo "Email body text" | sudo mail -s "Email subject line" he201674@students.ephec.be -aFrom:directeur@m1-1.ephec-ti.be``` ici remplacez **he201674@students.ephec.be** par votre adresse mail et vérifiez que vous recevez bien un email.
* Envoyer maintenant un en réponse au directeur à l'adresse **directeur@m1-1.ephec-ti.be** ou à la secrétaire via **secretaire@m1-1.ephec-ti.be** et vérifier que le mail a bien été reçu via la commande : ```sudo mail -f /var/mail/vhosts/m1-1.ephec-ti.be/secretaire/```. Le mail que vous avez envoyer devrait s'y retrouver.

## Bonus / connexion au client Thunderbird 

1. Allez dans **paramètres** > **Gestion des comptes** < **Ajouter un compte de messagerie..**
2. Indiquez votre nom complet (au choix il n'a pas d'importance)
3. Votre adresse électronique et votre mot de passe fournit par votre entreprise
4. Si le client Thunderbird vous demande de communiquer les paramètre du serveur, les voici : 

|<ins>Serveur Entrant</ins>    | <ins>champ vide</ins> |
| ---------------------------- | ----------------- |
|   Protocole :                 |  IMAP |
|   Nom d'hôte :                |  imap.m1-1.ephec-ti.be |
|   Port :                      |  993 |
|   Sécurité de la connexion :  |  SSL/TLS |
|   Méthode d'authentification :|  Normal Password |
|   Nom d'utilisateur :         |  Adresse mail |


|<ins>Serveur Sortant</ins>    | <ins>champ vide</ins> |
| ---------------------------- | ----------------- |
|   Protocole :                 |  SMTP |
|   Nom d'hôte :                |  smtp.m1-1.ephec-ti.be |
|   Port :                      |  587 |
|   Sécurité de la connexion :  |  STARTTLS |
|   Méthode d'authentification :|  Normal Password |
|   Nom d'utilisateur :         |  Adresse mail |

