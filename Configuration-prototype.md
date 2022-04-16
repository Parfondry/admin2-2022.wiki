
## Bonne pratique 

* Dans la racine des fichiers de GitHub, chaque service contient son propre dossier. Il est important de trier et de correctement nommer les fichiers de configurations que l'on push sur GitHub.
* Commenter ses configurations afin de permettre aux autres de les comprendre
* On ne modifie pas les fichiers de configuration des autres membres du groupe. Par exemple si le responsable mail à besoin d'indiquer un TXT dans le fichier de conf DNS, il en parle au responsable DNS.
* Commenter chaque commit, clair et pas trop long.

## Mise en place du wiki et structure 

* Afin d'assurer une bonne navigation dans le wiki, nous avons respecté la mise en page du Template imposé pour ce projet. Pour mener à bien cette mise en place, nous avons utilisé la "Slidebar" disponible dans la section en haut à droite du wiki. 
* Chaque service contient sa propre navigation : 
    * DNS
    * Web
    * Mail
    * Services Internes
    * VoIP
    * Prototype 
* Chaque image est suivie d'une explication.
* Nous indiquons tous nos codes entre des balises : ```Comme ceci```

## Organisation du projet

En dernières minutes, un étudiant s'est désisté. C'est pourquoi l'organisation et la répartition des dernières tâches fût assez compliquées. Etant donné que l'étudiant responsable du service VoIP et du Prototype s'est désisté, nous n'avons pas eu le temps de rattraper sa partie. Cependant, nous avons documenté au maximum la partie du prototype qui lui était dédiée.

## Méthode et développement

Nous avons décidé d'utilisé une branche GitHub attribué pour chaque service.

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/proto/developpement_methode_proto.png">
<p/>

## Docker 

L'outil Docker a pu être exploité dans presque tout les services. Le seul service qui n'a pas pu être mis en place avec Docker est le service mail.

Ils sont généralement tous lancé via la commande ```docker-compose up -d```. Nous utilisons également les images déposés sur DockerHub.

Ceci nous permet de déployer facilement nos services.

## Lien dockerHub

*  [Web](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [DNS](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [db](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [php](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [Poste utilisateur](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)

