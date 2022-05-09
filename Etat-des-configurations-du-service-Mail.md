Responsable : **Castermane Robin**

## Configuration du service Mail 

Le serveur ou se situe le service mail à bien été sécuriser : 
* La connexion à se serveur se fait uniquement via ssh (3 clefs des 3 étudiants du groupe)
* La connexion au root à été refusé ainsi que toute connexion demandant un mot de passe
* Installation et configuration de fail2ban (explication dans la section "prototype")
* Installation et configuration de UFW (voir détail ci-dessous)

## Ports ouvert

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

## Configuration DNS

|  <ins>Hostname</ins>  |  <ins>Class</ins>  |  <ins>Type</ins>  |    <ins>Priorité</ins>  |    <ins>Valeur</ins>    |          validé          |
| --------------------- | ------------------ | ----------------- | ----------------------- | ----------------------- | ------------------------ |
|         @             |        IN          |        MX         |     10                  |   mail.m1-1.ephec-ti.be.| <ul><li>- [x] </li></ul> |
|         mail          |        IN          |        A/AAAA     |     any                 |   IpServeurMail         | <ul><li>- [x] </li></ul> |
|         spam          |        IN          |        CNAME      |     any                 |   mail.m1-1.ephec-ti.be.| <ul><li>- [ ] </li></ul> |
|         @             |        IN          |        TXT        |     any                 |   spf                   | <ul><li>- [ ] </li></ul> |
|      mail.domainkey   |        IN          |        TXT        |     any                 |   DKIM                  | <ul><li>- [ ] </li></ul> |
|         _dmarc        |        IN          |        TXT        |     any                 |   DMARC                 | <ul><li>- [ ] </li></ul> |


## Base de données MySQL

Une base de données **mailserveur** a été créé avec 3 tables : 

| Tables in mailserveur |
| --------------------- |
|    virtual_aliases    |
|    virtual_domains    |
|    virtual_users      |

4 utilisateurs mails ont été crée : 

* directeur@m1-1.ephec-ti.be
* secretaire@m1-1.ephec-ti.be
* atelier@m1-1.ephec-ti.be
* robin@m1-1.ephec-ti.be

Voici le service MySQL qui tourne sur le serveur : 

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/mail/MySQL_Service.png">
<p/>

