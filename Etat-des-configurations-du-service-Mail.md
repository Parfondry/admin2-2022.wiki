Responsable : **Castermane Robin**

# Configuration du service Mail : 

Le serveur ou se situe le service mail à bien été sécuriser : 
* La connexion à se serveur se fait uniquement via ssh (3 clefs des 3 étudiants du groupe)
* La connexion au root à été refusé ainsi que toute connexion demandant un mot de passe
* Installation et configuration de fail2ban (explication dans la section "prototype")
* Installation et configuration de UFW (voir détail ci-dessous)

## Ports

Voici les ports qui on été débloquez afin de subvenir au besoin du service mail (Postfix/Dovecot)

|<ins>Service</ins>|<ins>Logiciel</ins>|<ins>Protocole</ins>|<ins>Port</ins>|
| ---------------- | ----------------- | ------------------ | ------------- |
|   SMTP           |  Postfix          |   TCP              |  25           |
|   SMTPS          |  Postfix          |   TCP              |  465          |
|   POP3           |  Dovecot          |   TCP              |  110          |
|   POP3S          |  Dovecot          |   TCP              |  995          |
|   IMAP           |  Dovecot          |   TCP              |  143          |
|   IMAPS          |  Dovecot          |   TCP              |  993          |
|  Submission      |  Postfix          |   TCP              |  587          |
