# Besoins techniques

Les besoin de l'entreprise:
* service IMAP/POP3 pour recevoir les mails.
* Pouvoir envoyer des mails à l'intérieur et à l'extérieur du réseau.
* service STMP pour l'envoie des mail.

# Les différentes solutions possibles
## Description des solutions possibles

### Le MDA (IMAP/POP)
1. procmail est un service MDA utilisé pour filtrer les emails. Il permet de filtrer les spams, les expéditeurs, ... Il est très souvent utiliser dans les systèmes Unix
2. dovecot est un service IPAM et POP3. Il est utilisé dans les systèmes Unix et sert à gérer la sécurité.

### Le MTA (SMTP)
1. sendmail est un Service SMTP open source qui permet d'envoyer des emails. Il peut être utilisé en mode graphique ou en ligne de commande.
2. qmail est un Service SMTP open source qui permet d'envoyer des emails. Il est souvent utilisé sur linux et d'autres systèmes Unix.
3. postfix est un Service SMTP open source qui permet l'envoie d'emails. Postfix à été créé dans le but d'être plus simple à gérer et plus sécurisé que d'autres services existant comme sendmail.

## Comparatif
### Le MTA
1. Sendmail
Un MTA est souvent utilisé pour le routage des e-mails. Il prend en charge plusieurs méthodes pour transférer les e-mails et les remettre, dans lesquels SMTP est utilisé pour envoyer des e-mails sur Internet. Certains avantages et inconvénients de Sendmail sont repris ci-dessous:

Avantages
* Portabilité
* Souplesse

Inconvénients
* Difficile à personnaliser
* Mécanisme de sécurité inadéquat

2. Qmail
un MTA pour linux et autres dérivés de Unix. Il possède la même utilité que sendmail mais possède une architecture modulaire.

Avantages
* Sécurité convenable
* Compatible avec sendmail

Inconvénients
* Peu de documentation

3. Postfix
Postfix est un MTA gratuit et open source souvent utilisé pour envoyer des e-mails. C'est un serveur de messagerie qui peut être installé sur beaucoup de systèmes d'exploitation UNIX.
Postfix se compose de nombreux programmes serveurs et clients, dans lesquels les programmes serveurs s'exécutent principalement dans le backend et les programmes clients sont appelés par l'administrateur système ou les programmes utilisateurs.

Avantages
* Serveur de messagerie axé sécurité
* Documentation détaillée
* Compatibilité Sendmail
* Développement actif
* Configuration assez simple

Inconvénients
* Difficile à personnaliser en fonction des besoins des utilisateurs

## Pour le MDA
1. procmail
Outil de traitement des e-mails qui peut en partie filtrer les e-mails. Il peut trier le courrier en fonction de beaucoup d'éléments. (Objets, expéditeurs,...)

2. dovecot
un serveur de messagerie open source IMAP et POP3 pour les systèmes de type Linux / UNIX, il est axé autour de la sécurité.

# Choix, descriptif précis et justification de la solution
Pour le MTA, nous allons utiliser Postfix. Il y a beaucoup de documentation détaillée, ce serveur de messagerie est axé sécurité. Sa configuration est simple. C'est un serveur de messagerie multi-plateformes qui peut être installé sur beaucoup de systèmes d'exploitations UNIX.

Pour le MDA, nous allons utiliser Dovecot qui permet de mettre en place le service POP3 et IMAP. Il offre aux administrateurs de nombreux outils de migration des serveurs Uw-IMAP, Uw-POP3, Linuxconf, VIMAP, Courier IMAP et POP3

# Eléments de configuration
Pour MTA:

* installer Postfix
* configurer le service

Pour DMA:

* installer dovecot-imapd et dovecot-pop3d
* configurer le service.

Effectuer des tests d'envoi de mail:

* intérieur vers intérieur
* intérieur vers extérieur
* extérieur vers intérieur