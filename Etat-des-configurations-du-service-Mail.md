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
| 2 |         mail          |        IN          |        A/AAAA     |     any                 |   IpServeurMail         | <ul><li>- [x] </li></ul> |
| 3 |         spam          |        IN          |        CNAME      |     any                 |   mail.m1-1.ephec-ti.be.| <ul><li>- [ ] </li></ul> |
| 4 |         @             |        IN          |        TXT        |     any                 |   spf                   | <ul><li>- [ ] </li></ul> |
| 5 |      mail.domainkey   |        IN          |        TXT        |     any                 |   DKIM                  | <ul><li>- [ ] </li></ul> |
| 6 |         _dmarc        |        IN          |        TXT        |     any                 |   DMARC                 | <ul><li>- [ ] </li></ul> |

1. Le « @    MX » permet d'identifié se serveur et le domaine pour le service mail
2. le « mail   A » permet d'identifié l'adresse IP du serveur mail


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


## Configuration Postfix : 

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/mail/Postfix_service.png">
<p/>

## Configuration Dovecot : 

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/mail/Dovecot_service.png">
<p/>




