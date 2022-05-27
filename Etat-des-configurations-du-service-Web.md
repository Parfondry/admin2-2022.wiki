# Configuration : 

## Les sites web sont hébergés:

* Le site vitrine www.m1-1.ephec-ti.be est accessible.

* Le site dynamique http://b2b.m1-1.ephec-ti.be est accessible.

* Création de la page du site web public : [index.html](https://github.com/Parfondry/admin2-2022/blob/web/Web/vitrine/index.html)

* Création de la page du site web b2b : [index.php](https://github.com/Parfondry/admin2-2022/blob/web/Web/b2b/index.php)

* Configuration du serveur web : [nginx.conf](https://github.com/Parfondry/admin2-2022/blob/web/Web/nginx.conf)

## Etat de fonctionnement

Lorsque tout est configuré et en place, on peut vérifier que tous les services fonctionnent correctement en utilisant la commande : `docker-compose ps`

## Non terminé : 

* Le déploiement du https n'est pas terminé. La config de déploiement est présente et les certificats ont été générés mais ce n'est pas encore terminé. La config a été retirée pour que les sites reste accessibles. 