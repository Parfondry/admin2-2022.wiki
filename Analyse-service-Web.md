Responsable : Robin Castermane

# Besoins techniques

WoodyToys souhaite mettre à disposition un site web vitrine (www.m1-1.ephec-ti.be) présentant l'entreprise et un site de type b2b ([b2b.m1-1.ephec-ti.be](http://b2b.m1-1.ephec-ti.be/)) afin que les professionnels puissent voir la liste des produits disponibles à la vente et passer éventuellement commande.

Pour cela il faut mettre en place un serveur web qui permet de publier d'un site web statique (html, css et js) et un site web dynamique (html, css, js et un backend en php) permettant d'effectuer des requêtes sur une base de données (MySql).

C'est pourquoi il faut un serveur web sécurisé pour héberger les deux sites et d'un serveur de base de données pour héberger les données des produits à vendre. 

# Identification et comparaison des solutions possibles

## Solutions disponibles

Pour la base de données, nous avons simplement besoin d'un serveur sur lequel MySql est installé et configuré avec les données nécessaires.

Pour le serveur Web en lui même, plusieurs solutions s'offrent à nous dont voici les deux incontournables:

* Nginx: Serveur Web le plus utilisé (33.2% selon w3techs en 2022 avec une tendance constante)
* Apache: Deuxième serveur le plus utilisé (31.5% selon w3techs en 2022 mais avec une tendance à la hausse)

Une autre solution est la création d'un serveur avec NodeJS qui permet de réaliser sois même le serveur avec du code JavaScript mais cela nous expose également à plus de possibilités d'erreurs et de problèmes de performance pour des sites avec un grand nombre d'utilisateur. Cette solution est très utilisée en phase de développement mais en production la grande majorité des sites sont déployés sur des serveurs Apache ou Nginx.

## Choix et justification de la solution

Les deux technologies les plus répandues pour la création de serveur web sont Apache et Nginx. Les principales différences se font au niveau des performances lors de la gestion des requêtes et au niveau de l’utilisation des modules.

En effet, Nginx utilise moins de ressources pour répondre aux requêtes et cette différence croit de manière exponentielle lorsque le nombre de requête par unité de temps augmente comme le montre le tableau suivant.

![Nginx vs Apache performance](https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/web/performance-impact-nginx-vs-apache.png)

En ce qui concerne la gestion des modules, Apache offre une gestion dynamique qui permet aux modules d’être installés après l’installation et le lancement du serveur alors que Nginx requiert que tous les modules soient en place avant l’installation du serveur.

Même si techniquement pour le projet une solution comme Apache voire un serveur NodeJS aurait largement suffit, nous avons décidé d’utiliser Nginx pour offrir les meilleures performances possibles en imaginant que la société WoodyToys gère un trafic important qui pourrait encore croître.

D’un point de vue popularité, les deux technologies sont autant présentes sur le marché l’une que l’autre.

![Nginx vs Apache popularité](https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/web/ws-apache%2Cws-nginx.png)

## Eléments de configuration

* installer Nginx
* intégrer les fichiers des différents sites web
* installer MySql sur un sevreur et y créé la base de données
* sécuriser l'accès à la base de données (site et un admin)
* mettre en place l'accessibilité uniquement via https
* tester les configurations

## Sources

* https://w3techs.com/technologies/comparison/ws-apache,ws-nginx
* https://www.plesk.com/blog/various/nginx-vs-apache-which-is-the-best-web-server/
* https://www.nginx.com/
* https://projects.apache.org/project.html?httpd-http_server


