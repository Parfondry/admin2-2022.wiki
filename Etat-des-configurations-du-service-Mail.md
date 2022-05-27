Responsable : **Castermane Robin**

## Configuration du service Mail 

Le serveur ou se situe le service mail à bien été sécuriser : 
* La connexion à ce serveur se fait uniquement via ssh (3 clefs des 3 étudiants du groupe)
* La connexion au root à été refusé ainsi que toute connexion demandant un mot de passe
* Installation et configuration de fail2ban (explication dans la section "prototype")
* Installation et configuration de UFW (voir détail ci-dessous)

> Explication dans la sécurité prototype 

* MTA : postfix installé et configuré
* DMA : dovecot installé et configuré

> Explication ci-dessous

## Ports ouvert sur le serveur mail

Tout les ports entrant sont bloquées par défaut via ```sudo ufw default deny incoming```

Voici les ports qui on été débloqués afin de subvenir au besoin du service mail (Postfix/Dovecot)

|<ins>Service</ins>|<ins>Logiciel</ins>|<ins>Protocole</ins>|<ins>Port</ins>|
| ---------------- | ----------------- | ------------------ | ------------- |
|   SMTP           |  Postfix          |   TCP              |  25           |
|   SMTPS          |  Postfix          |   TCP              |  465          |
|   POP3           |  Dovecot          |   TCP              |  110          |
|   POP3S          |  Dovecot          |   TCP              |  995          |
|   IMAP           |  Dovecot          |   TCP              |  143          |
|   IMAPS          |  Dovecot          |   TCP              |  993          |
|  Submission      |  Postfix          |   TCP              |  587          |

Ces derniers ont été ajoutés via la commande ```sudo ufw allow [PortNumber]/tcp```

Exemple : ```sudo ufw allow 993/tcp```

## Configuration DNS

Voici les ressources records nécessaire au bon fonctionnement du service mail 

|Numéro|  <ins>Hostname</ins>  |  <ins>Class</ins>  |  <ins>Type</ins>  |    <ins>Priorité</ins>  |    <ins>Valeur</ins>    |          validé          |
| -- | --------------------- | ------------------ | ----------------- | ----------------------- | ----------------------- | ------------------------ |
| 1 |         @             |        IN          |        MX         |     10                  |   mail.m1-1.ephec-ti.be.| <ul><li>- [x] </li></ul> |
| 2 |         mail          |        IN          |        A/AAAA     |     any                 |   176.96.231.197        | <ul><li>- [x] </li></ul> |
| 3 |         smtp          |        IN          |        CNAME      |     any                 |   mail                  | <ul><li>- [x] </li></ul> |
| 3 |         pop           |        IN          |        CNAME      |     any                 |   mail                  | <ul><li>- [x] </li></ul> |
| 3 |         imap          |        IN          |        CNAME      |     any                 |   mail                  | <ul><li>- [x] </li></ul> |
| 4 |         @             |        IN          |        TXT        |     any                 |"v=spf1 a mx ip4:176.96.231.197 ~all"| <ul><li>- [x] </li></ul> |
| 5 |      mail.domainkey   |        IN          |        TXT        |     any                 |   DKIM                  | <ul><li>- [x] </li></ul> |
| 6 |         _dmarc        |        IN          |        TXT        |     any                 |   DMARC                 | <ul><li>- [x] </li></ul> |

1. L'enregistrement MX permet de déterminer vers quel serveur un email doit être acheminé.
2. le « mail   A » permet d'identifié l'adresse IP du serveur mail.
3. les protocoles smtp/pop/imap sont facultatifs
4. Cette enregistrement a été créé pour aider à protéger les comptes de messagerie contre le spam.
5. Explication dans la section sécurité
6. Explication dans la section sécurité

## Base de données MySQL

Une base de données **mailserveur** a été créé avec 3 tables : 

| Tables in mailserveur |
| --------------------- |
|    virtual_domains    |
|    virtual_users      |
|    virtual_aliases    |

> Les fichiers de configuration pour la base de données sont disponible dans le code /Mail/ddb [script ddb](https://github.com/Parfondry/admin2-2022/blob/mail/Mail/ddb/db-init.sql)

1. La table virtual_domains permet de stocker le nom de domaine pour le service mail, dans notre cas ```m1-1.ephec-ti.be```
2. La table virtual_users permet de stocker et donc de créer de nouveaux utilisateurs, voir ci-dessous.
3. La table virtual_aliases pour les alias des emails.

Ex pour le 3. : ```INSERT INTO mailserver.virtual_aliases (domain_id, source, destination) VALUES ('1', 'directeur@m1-1.ephec-ti.be', 'robin@castermane.be');```

4 utilisateurs mails ont été créé : 

* directeur@m1-1.ephec-ti.be
* secretaire@m1-1.ephec-ti.be
* atelier@m1-1.ephec-ti.be
* robin@m1-1.ephec-ti.be

Voici le service MySQL qui tourne en local sur le serveur : 

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/mail/MySQL_Service.png">
<p/>


## Configuration Postfix : 

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/mail/Postfix_service.png">
<p/>

* Le service postfix a été installé et configuré sur le VPS.

* Les fichiers de configurations sont disponibles dans Mail/Postfix et sont implémentés sur le vps. Le service postifx tourne sans Docker. Des tests ont déjà été réalisé pour l'envoi de mail.

## Configuration Dovecot : 

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/mail/Dovecot_service.png">
<p/>

* Le service dovecot a été installé et configuré sur le VPS.

* Les fichiers de configurations sont disponibles dans Mail/Dovecot et sont implémenté sur le vps. Le service dovecot tourne sans Docker. Des tests ont déjà été réalisés pour la réception de mail.

* echo "Email body text" | sudo mail -s "Email subject line" robincastermane@outlook.com -aFrom:directeur@m1-1.ephec-ti.be : 

Mail reçu (Voir démo)

* J'ai également envoyé un mail depuis mon adresse outlook vers directeur@l2-7.ephec-ti.be :

Mail reçu (Voir démo)

* Et enfin, j'ai envoyé un mail depuis directeur@m1-1.ephec-ti.be vers secretaire@m1-1.ephec-ti.be : 

Mail reçu (Voir démo)

* Démonstration d'un envoie de mail vers mail-tester sans sécurité (dmarc, opendkim, spamassasion) :

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/mail/mail_tester.png">
<p/>



