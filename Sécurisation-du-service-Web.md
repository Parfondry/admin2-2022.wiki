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

