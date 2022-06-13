# Configuration : 

## Les sites web sont hébergés:

* Le site vitrine www.m1-1.ephec-ti.be est accessible.

* Le site dynamique http://b2b.m1-1.ephec-ti.be est accessible.

# Organisation des différents fichiers

![](https://i.goopics.net/n9ep3v.png)

Dans le fichier Web, nous retrouvons plusieurs éléments ainsi que 2 fichiers.

* [b2b/index.php](https://github.com/Parfondry/admin2-2022/blob/web/Web/b2b/index.php) : Page d'accueil du site b2b et liaison à la DB MySQL.

* [vitrine/index.html](https://github.com/Parfondry/admin2-2022/blob/web/Web/vitrine/index.html) : Page d'accueil du site web public.

* [nginx.conf](https://github.com/Parfondry/admin2-2022/blob/web/Web/nginx.conf) : Contient les éléments de configuration du service nginx. C'est également ce fichier qu'on pourra modifier si à l'ajout d'un nouveau site ou suppression de l'un des sites actuelles.

# Déploiement du service web

* Un fichier [download.sh](https://github.com/Parfondry/admin2-2022/blob/web/Web/download.sh) a été créé permettant de déployer plus rapidement et plus facilement le service web. Ce fichier contient des curls de tous les fichiers de configs.

* Curl du fichier download.sh : `curl -o https://raw.githubusercontent.com/Parfondry/admin2-2022/web/Web/download.sh`

* Modifier les permissions pour le fichier download.sh : `chmod 777 download.sh`

* Création de l'image docker : `sudo docker build -t webim .`

* Mettre le docker compose sur un statut actif. Le -d permet de le lancer en arrière plan : `sudo docker-compose up -d`

# Etat de fonctionnement

Lorsque tout est configuré et en place, on peut vérifier que tous les services fonctionnent correctement et sont UP en utilisant la commande : `docker-compose ps`

## Non terminé : 

* Le déploiement du https n'est pas terminé. La config de déploiement est présente et les certificats ont été générés mais ce n'est pas encore terminé. La config a été retirée pour que les sites reste accessibles. 