Responsable : **Castermane Robin**

# Utilisation du service Docker

## Exemple d'utilisation de docker sur le service Web

Dès que l'étudiant responsable du service web a eu fini de déployer ce dernier en local, je me suis occupé de conteneuriser ce dernier.

1. Construction du Dockerfile

Créer et nommer un fichier ```Dockerfile``` : 

```
# Image nginx de dockerHub
FROM nginx:latest

# Installation des dépendances et mise à jour des paquets
RUN apt-get update && apt-get install -y nginx-full 

# exécution du site vitrine et b2b
RUN mkdir /usr/share/nginx/html/www 
RUN mkdir /usr/share/nginx/html/b2b

# Copie des fichiers de configuration nécessaire pour faire tourne le serveur web
COPY index.html /usr/share/nginx/html/www/
COPY index.php /usr/share/nginx/html/b2b/
COPY nginx.conf /etc/nginx/

# Déployer le service sur le port souhaité
EXPOSE 80
EXPOSE 443
```

2. Build et démarrer une image docker

* Build l'image : ```sudo docker build -t web .```

La plupart de nos images sont directement run via un docker compose, cependant pour run une image seule voici la commande adéquate: 
* Démarrer un conteneur sur base le l'image ci-dessus : ```sudo docker run -itd -p 80:80/tcp 443:443/tcp --name=web web```
* ```-d``` pour permettre de lancer le conteneur en arrière plan

3. Inspecter un container docker

* Interagir avec le conteneur : ```docker exec -it web bash```

# Utilisation du service docker-compose
```
version: "3"

services:
  web:
    image: web:latest
    container_name: web
    restart: always

  php:
    image: php:latest
    container_name: php
    restart: always
    volumes:
      - ./web/index.php:/usr/share/nginx/html/b2b/index.php
```

* Dans ce cas la, après avoir build l'image en local ou après l'avoir push sur DockerHub, il suffit de lancer via le docker-compose : 
   * ```sudo docker-compose up -d```
   * ```-d``` pour lancer le conteneur en arrière plan
   * ```sudo docker-compose down``` pour stopper les différents services
* Nous pouvons également rajouter les ports exposés dans ce fichier : 
```
ports:
      - "80:80/tcp"
      - "443:443/tcp"
```
* volumes : mécanisme utilisé par les conteneurs docker pour conserver les données générées.

## Fichiers de config
[docker-dockercompose](https://github.com/Parfondry/admin2-2022/tree/web/Web)