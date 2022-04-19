# Besoins techniques

Les besoin de l'entreprise:
* Un service IMAP/POP3 pour recevoir les mails.
* Pouvoir envoyer des mails à l'intérieur et à l'extérieur du réseau.
* Un service STMP pour l'envoie des mail.

# Les différentes solutions possibles
## Description des solutions possibles
### Le MTA (SMTP)
1. sendmail Service SMTP open source créé en 1983
2. qmail Service SMTP open source créé en 1998
3. postfix Service SMTP open source créé en 1995

### Le MDA (IMAP/POP)
1. procmail créé en 1990 (service MDA)
2. dovecot créé en 2002 (Service IMAP et POP incluant un MDA)

## Comparatif
### Le MTA
1. Sendmail
Un MTA généralement utilisé pour le routage des e-mails. Il prend en charge différents types de méthodes de transfert d'e-mails et de remise d'e-mails, dans lesquels SMTP (Simple Mail Transfer Protocol) est utilisé pour transporter des e-mails sur Internet. Certains des avantages et des inconvénients de Sendmail sont indiqués ci-dessous:

Avantages
* Portabilité
* Souplesse

Inconvénients
* Difficile à personnaliser
* Mécanisme de sécurité inadéquat

2. Qmail
un MTA pour linux et autres dérivés d'Unix. Il possède la même utilité que sendmail mais possède une architecture modulaire.

Avantages
* Sécurité convenable (qmail possède une architecture modulaire composée de composant qui ne se font pas confiance entre eux.)
* Compatible avec sendmail

Inconvénients
* Documentation limité

3. Postfix
Un MTA gratuit et open source le plus couramment utilisé pour décider des itinéraires et envoyer des e-mails. Il s'agit d'un serveur de messagerie multi-plateformes qui peut être installé sur la plupart des systèmes d'exploitation UNIX. Postfix se compose de nombreux programmes serveurs et clients, dans lesquels les programmes serveurs s'exécutent principalement dans le backend et les programmes clients sont appelés par l'administrateur système ou les programmes utilisateurs.

Avantages
* Serveur de messagerie orienté sécurité
* Fournit une documentation détaillée
* Fonctionne bien dans les opérations de mise en file d'attente élevée
* Fournit la compatibilité Sendmail
* Développement actif
* Configuration est simple, selon les paramètres du fichier de configuration

Inconvénients
* Difficile à personnaliser selon les besoins des utilisateurs