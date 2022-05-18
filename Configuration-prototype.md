
## Bonnes pratiques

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

Nous avons décidé, en plus des cours pratiques qui ont lieux le mardi après-midi, de s'appeler 1 fois par semaine afin de 
 - montrer son avancement aux autres membres de groupes
 - de montrer sa motivation et son implication au sein du projet 
 - de demander de l'aide si l'un d'entre nous rencontre des difficultés 
 - et enfin de travailler en groupe.

## Méthode et développement

 - Nous avons décidé d'utilisé une branche GitHub, attribuée pour chaque service.

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/proto/developpement_methode_proto.png">
<p/>

## Docker 

L'outil Docker sera exploité dans presque tout les services. Un des services ou la mise en place avec Docker sera compliqué est le service mail.

Ils seront généralement tous lancé via la commande ```docker-compose up -d```. Nous utiliserons également des images déposées sur DockerHub.

Ceci nous permettra de facilement déployer nos services.

## Etat d'avancement et de fonctionnement du prototype

<ins>Service DNS</ins> :

- [x] configuré 
- [x] testé et fonctionnel
- [ ] documentation

<ins>Service Mail</ins> : 

- [x] configuré
- [x] testé et fonctionnel
- [ ] documentation

<ins>Service Web</ins> : 

- [x] configuré
- [ ] testé et fonctionnel
- [ ] documentation

<ins>Service VoIP</ins> : 

- [ ] configuré
- [ ] testé et fonctionnel
- [ ] documentation

<ins>Service Interne</ins> : 

- [ ] configuré
- [ ] testé et fonctionnel
- [ ] documentation

## Lien dockerHub

*  [DockerHub](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1/general)
*  [Web](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [DNS](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [db](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [php](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [Poste utilisateur](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)


## Automatisation : 

**Curl** sera utilisé afin d'installer les différents services. Ils seront dés lors installer en 4 étapes (par exemple avec le futur service DNS) : 
* ```curl -o download.sh https://raw.githubusercontent.com/Parfondry/admin2-2022/main/DNS/download.sh```
* ```chmod 777 download.sh```
* ```./download.sh```
* ```docker-compose up -d```

