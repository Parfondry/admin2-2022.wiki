# Sécurisation du service Web

## Risques potentiels

A partir du moment ou le serveur Web a accès à internet, il est obligatoirement explosé aux différentes menaces comme : 

* Ddos
* Injection SQL
* DNS poisoning
* Defacing
* Requêtes intersites falsifiée
* ...

## Contre-mesures contrant les risques potentiels

### Mettre en place HTTPS

HTTPS utilise un protocoles pour l'authentification et le cryptage. Il s'agit de SSL/TLS

### Configurer SSL/TLS

Par défaut, Nginx laisse la possibilité l'utilisation d'anciennes versions de TLS qui ne sont plus sécurisées. Il est conseillé de modifier la configuration d'Nginx pour ne prendre en charge que les versions à jour et sécurisée ce qui évitera certains types d'attaques. 

Pour cela, le fichier à modifier est /etc/nginx/default.conf

### Mettre en place un pare-feu 

L'utilisation d'un pare-feu pour les applications web (WAF) est conseillé car il permet d'empêcher les tentatives d'exploitation de faille et  vulnérabilités. 

### Désactiver les ports qui ne sont pas utilisés

Moins il y a de ports ouvert, moins il y a de points d'accès ce qui permet de limiter les risques d'attaques.

### Mise à jour régulière du serveur web

Il est important de faire régulièrement les mises à jours car elles ont souvent des améliorations au niveau de la sécurité et des corrections pour certaines vulnérabilités plus facilement présentes dans d'anciennes versions.

### Empêcher les attaques par force brute

Fail2ban est un logiciel permettant d'empêcher ce genre d'attaque. Il vérifie les tentatives de connexions au serveur et banni l'adresse ip correspondante.

## Choix des contre-mesures et justification

### Sources

* https://blog.jbriault.fr/security-nginx/

* https://en.wikipedia.org/wiki/SQL_injection

* https://developer.mozilla.org/fr/docs/Learn/Server-side/First_steps/Website_security

* https://info.iweb.com/blog/understanding-distributed-denial-of-service-ddos-attacks