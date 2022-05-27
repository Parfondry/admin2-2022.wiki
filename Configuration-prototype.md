Responsable : **Castermane Robin**

# Conventions et bonnes pratiques pour le repository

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

# Workflow de développement

 - Nous avons décidé d'utilisé une branche GitHub, attribuée pour chaque services (DNS / Web / Mail / VoIP / Service interne).
 - Chaque services est installé et testé en local.
 - Quand le service en question est fonctionnel en local, une première version du service est déployé via Docker et est également testé.
 - Quand le service fonctionne correctement via Docker run (ou docker-compose up), alors une image doit être build sur le DockerHub du groupe.
 - Pour finir, présenter et déployer le service via l'image Docker.

<p align="center">
   <img size 40% src="https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/proto/developpement_methode_proto.png">
<p/>


# Etat d'avancement et de fonctionnement du prototype

<ins>Service DNS</ins> : (En cours de sécurisation)

- [x] configuré 
- [x] testé et fonctionnel
- [ ] documentation

<ins>Service Mail</ins> : (Fini au complet)

- [x] configuré
- [x] testé et fonctionnel
- [x] documentation

<ins>Service Web</ins> : (En cours de configuration)

- [x] configuré
- [ ] testé et fonctionnel
- [ ] documentation

<ins>Service VoIP</ins> : (En cours de configuration)

- [ ] configuré
- [ ] testé et fonctionnel
- [ ] documentation

<ins>Service Interne</ins> : (En cours de configuration)

- [ ] configuré
- [ ] testé et fonctionnel
- [ ] documentation

## Organisation du projet

Nous avons décidé, en plus des cours pratiques qui ont lieux le mardi après-midi, de s'appeler 1 fois par semaine afin de 
 - montrer son avancement aux autres membres de groupes
 - de montrer sa motivation et son implication au sein du projet 
 - de demander de l'aide si l'un d'entre nous rencontre des difficultés 
 - et enfin de travailler en groupe.

### Bilan 1 au 26/04 

Etat d'avancement lent mais présent. Analyse DNS, Web, schéma prototype et entreprise validés.

### Bilan 2 au 17/05

Etant d'avancement plus rapide. Analyse VoIp, Mail et service interne validés. Démo de la configuration DNS et Mail fonctionnel, il ne manque plus que les explications sur le wiki.

<isn>Objectif pour le 27/05</isn>

- Finir la doc pour le Mail, le Web, le DNS et le prototype.
- Finir la sécu pour le Mail, le DNS, le Web et le prototype.

### Bilan 3 au 27/05

- Toutes les analyses sont validés
- Les configurations Mail, Web, Dns et prototype ont été présentées afin de recevoir un feedback
- Les documentations Mail, Web et Dns ont été présentées afin de recevoir un feedback
- Les sécurités Mail et Dns ont été présentées afin de recevoir un feedback

# Bonus (en cours)

## Docker 

L'outil Docker sera exploité dans presque tout les services. Un des services ou la mise en place avec Docker sera compliqué est le service mail.

Ils seront généralement tous lancé via la commande ```docker-compose up -d```. Nous utiliserons également des images déposées sur DockerHub.

Ceci nous permettra de facilement déployer nos services.

## Lien dockerHub

*  [DockerHub](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1/general)
*  [Web](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [DNS](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [db](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [php](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)
*  [Poste utilisateur](https://hub.docker.com/repository/docker/castermanerobin/admin_sys_reseaux_m1-1)


## Automatisation : 

L'outil **Curl** sera utilisé afin d'installer les différents services. Ils seront dés lors installer en 4 étapes (par exemple avec le futur service DNS) : 
* ```curl -o download.sh https://raw.githubusercontent.com/Parfondry/admin2-2022/main/DNS/download.sh```
* ```chmod 777 download.sh```
* ```./download.sh```
* ```docker-compose up -d```

