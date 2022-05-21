Responsable : **Castermane Robin**

# 1. Menaces / Risques / Conséquences

## Le spam / virus / vers : 

Spam : il s'agit en général d'envois de mail en grande quantité effectuées à des fins publicitaires. Ils représentent une grande partie du flux des emails. Il sera donc important d'activer un filtre anti spam.

## Atteintes aux flux légitimes : 

Ce sont des menaces telles que l'interception de message, la perte de message, l'usurpation identité, etc.

Une autre menace serait également de capturer les trames d'envoie de mail. Il sera donc nécessaire d'avoir une méthode permettant de chiffrer les mails.

## Création de nouveaux utilisateurs ou d'ancien membre de la société : 

Lors du départ d'un membre de la société, si on ne lui retire pas l'accès à la messagerie électronique, celui-ci pourrait toujours avoir accès à des fichiers partagé, aux différents plannings ou autres.

## Chiffrement des données : 

Nous ne voulons pas que les données transmises entre le client de messagerie, l'utilisateur et le serveur de messagerie soit lisible par des personnes mal intentionné ayant accès au trafic du réseau.

## Mauvaise configuration : 

Si un serveur de courrier se voit être mal configuré, il est possible qu'il soit utilisé comme relais afin de diffuser des virus ou des spams. De plus, celui-ci peut se trouver enregistré dans une blacklist.

## Base de données : 

Il est préférable de séparer la basse de données mail de la base de données Web par exemple, afin de limiter le risque de perdre toute les données du client. Si le port ```3306``` de la base de données n'est pas fermé vers l'extérieur des personnes mal intentionné pourrait supprimer cette dernière. Elle ne doit également pas être accessible depuis l'utilisateur root.

# 2. Contres mesures possibles  : 

* Utilisation d'un **certificat SSL** afin d'authentifié l'identité sur serveur de messagerie et de cryptés les données transmises.
* **Sécuriser la base de données** ```sudo mysql_secure_installation``` et créer un utilisateur ```mailuser``` qui aura moins de droit que le root.
* Installation et configuration d'**OpenDKIM**
* Ajouter un **enregistrement SPF**
* Règles **DMARC**
* Installation et configuration de **SpamAssassin**
* la sécurité concernant le **VPS** lui-même tel que les ports ouvert/fermés, l'accès ssh sur le serveur, bloqués l'accès au root, pare-feu, etc.. est expliquée dans la section [sécurité prototype](https://github.com/Parfondry/admin2-2022/wiki/S%C3%A9curisation-Prototype)

# 3. Comment avons-nous fait face à ces menaces : 

## Le spam

Il s'agit ici de la réception d'email pas voulu, ces mails sont souvent envoyés en grand nombre à des fins publicitaires. Si notre serveur mail se retrouve mal configuré, il peut servir de serveur relais. Notre serveur peut donc se retrouver black listé.

<ins>Solution</ins> : **SpamAssassin** 

C'est une plateforme gratuite et open source qui nous permet de trouver et de filtrer les courriers électroniques indésirables. Ce logiciel est généralement utilisé avec Postfix et Dovecot.

1. Installation du service SpamAssasin

```sudo apt-get install spamassassion spamc```

2. Ensuite nous avons crée un utilisateur spamd

```sudo adduser spamd --disabled-login```

3. De plus nous avons configurer le fichier ```/etc/default/spamassassin``` comme suit

```
...

HOMEDIR="/home/spamd/"

OPTIONS="--create-prefs --max-children 5 --username spamd --helper-home-dir ${HOMEDIR} -s ${HOMEDIR}spamd.log"

PIDFILE="${HOMEDIR}spamd.pid"

...

CRON=1
```

4. De plus, il nous avons du modifier les fichiers de configurations de Postfix afin de faire communiquer ces deux services ensemble

* ```sudo nano /etc/postfix/master.cf```

Ligne de code à ajouter : 

```
smtp      inet  n       -       -       -       -       smtpd
-o content_filter=spamassassin
```

```
spamassassin unix -     n       n       -       -       pipe
user=spamd argv=/usr/bin/spamc -f -e
/usr/sbin/sendmail -oi -f ${sender} ${recipient}
```

5. Pour finir il est nécessaire de démarrer spamassassin ainsi que de redémarrer postfix

* ```sudo systemctl start spamassassin```
* ```sudo systemctl enable spamassassin```
* ```sudo systemctl restart postfix```

## Atteintes aux flux légitimes et usurpation d'identité

<ins>Solution</ins> :

* Chiffrement SSL
* Enregistrement OpenDKIM
* Règles DMARC

### Chiffrement SSL 

Nous avons installer un certificat SSL via les instructions de Certbot depuis la commande : ```sudo certbot certonly --standalone```.

Nous avions juste à entre notre nom de domaine. La configuration DNS devait bien sûr être finie. Après cela, nous avons noter l'emplacement des fichiers (clé privée et certificat).

* Certificat : ```/etc/ssl/fullchain.pem```
* Clé privée : ```/etc/ssl/privkey.pem```


### OpenDKIM 

Le MTA (Mail Transfert Agent => Postfix), se charge de signer numériquement tous les émails envoyés avec une clé privée contenue sur le serveur. Le destinataire peut alors vérifier l'intégrité du corps ainsi que les en-têtes du message grâce à la clé publique fournie par le domainkey, qui est un champ TXT contenu dans les fichiers de zone de vos DNS.

* Nous avons du installer OpenDKIM via les paquets : 

```apt-get install opendkim opendkim-tools```.

* Dans le fichier ```opendkim.conf```, il nous a été demandé de mettre l'emplacement du **Socket** qui est l'élément principal afin de faire communiquer ce service avec Postfix : 

```Socket local:/var/spool/postfix/opendkim/opendkim.sock````.

* Après avoir configuré les fichiers OpenDKIM, nous avons généré des clés de chiffrement : 

```opendkim-genkey -s mail -d m1-1.ephec-ti.be -b 2048```

Ce qui a donné lui a 2 fichiers : 

* mail.private
* mail.txt (pour l'enregistrement DNS)

Exemple de configuration dans le fichier de zone DNS : 
```
mail._domainkey	IN	TXT	( "v=DKIM1; h=sha256; k=rsa; "
	  "p=**********" )  ; ----- Clé mail pour le domaine m1-1.ephec-ti.be
```

Afin de propager les changements, tous les services ont du être redémarrer : 

* systemctl restart postfix.service
* systemctl restart dovecot.service
* systemctl restart opendkim.service


### DMARC : 
Cette spécification permet de réduire l'usage abusif des emails, tels que le spam, le phishing en ajoutant une couche supplémentaire dans le processus d'authentification des mails. Elle permet aux expéditeurs et destinataires d’améliorer et vérifier la protection du domaine contre les emails frauduleux.

Celui-ci utilise **DKIM** et **SPF** et permet d'informer les autres fournisseurs de mail des actions à entreprendre lorsqu'ils reçoivent un mail provenant de notre domaine. Il est donc important de vérifier que ces derniers fonctionnent correctement (voir image ci-dessous).

* Dans ```/etc/opendmarc.conf``` se trouve également l'emplacement pour un socket : 

```Socket local:/var/spool/postfix/opendmarc/opendmarc.sock```

* Ce dernier sera utiliser dans le fichier de configuration Postfix :  

```/etc/postfix/main.cf```


<ins>Exemple</ins> : Nous envoyons un mail depuis robin@m1-1.ephec-ti.be à un client chez Outlook. Celui-ci va utiliser **DMARC** et demander à notre serveur ce qu'il doit faire quand il reçoit un email de notre part (de notre nom de domaine). A ce niveau la, une vérification de de DKIM et SPF est d'abord effectué. Ensuite, si tout a été validé, l'email peut être envoyé.


Exemple de configuration dans le fichier de zone DNS : 
```
_dmarc          IN  TXT ("v=DMARC1;p=reject;sp=reject;pct=10;adkim=s;aspf=s;")
```

* Résultat après l'envoie d'un mail sur [mailtester](https://www.mail-tester.com/) 

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/mail/Securite.png">
<p/>

Un autre service a été implémenté afin d'éviter l'usurpation de l’identité ainsi que le spam : 

### SPF
Il valide le courrier électronique pour empêcher les spammeurs d'envoyer des messages au nom de notre domaine.

Exemple de configuration dans le fichier de zone DNS : 
```
@               IN     TXT             "v=spf1 a mx ip4:176.96.231.197 ~all"
```



### Sécurité MySQL 

L'installation et la configuration de la base de données est expliqué dans la section [configuration mail](https://github.com/Parfondry/admin2-2022/wiki/Etat-des-configurations-du-service-Mail)

* La première étape permet de configurer les options de sécurité tel qu'interdire la connexion à distance de l'utilisateur root.

Commande : ```sudo mysql_secure_installation```

* La deuxième étape consiste à créer un utilisateur avec les permissions adéquates (simplement pouvoir sélectionné les données).

Commandes : ```CREATE USER 'mailuser'@'127.0.0.1' IDENTIFIED BY 'password';``` et ```GRANT SELECT ON mailserver.* TO 'mailuser'@'127.0.0.1';```


## Source 

* https://www.linode.com/docs/guides/email-with-postfix-dovecot-and-mysql/
* https://www.mail-tester.com/
* https://mondedie.fr/d/5750-tuto-installer-un-serveur-de-mail-avec-postfix-dovecot-et-rainloop/2

