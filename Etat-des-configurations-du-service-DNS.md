# Etat des configurations du service DNS


### Installation pour notre serveur DNS : 


### Fichier de configuration : 

La configuration de notre serveur DNS est divisé en 4 fichiers : 

1. [named.conf] : 

Le fichier principal pour une configuration à l'aide de BIND9. Je pourrais mettre toute ma configuration dans ce seul fichier, mais pour avoir une configuration propre, j'ai préféré juste inclure le fichier qui contient les options de ma configuration, la configuration locale du serveur DNS et notre zone. 

2.  [named.conf.options] : 

Ce fichier contient l'ensemble des options de configuration du serveur DNS. C'est sur ce fichier ou nous définirons la sécurité, gérer les accès, contrôler les requêtes ... .

3. [named.conf.local] : 

Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine. Il permet aussi l'ajout ou les suppressions de zones pour l'instant, je n'ai que mon domaine "m1-1.ephec-ti.be". `

4. [m1-1.ephec-ti.be] : 

Mon fichier de zone contenant tous les enregistrements nécessaires pour le domaine "m1-1.ephec-ti.be". . [Exemple](https://github.com/Parfondry/admin2-2022/blob/main/DNS/m1-1.ephec-ti.be)

### Etapes de configuration 

1. Une fois bind installé, dans notre cas via un Dockerfile et non installé directement sur le vps, on build l'image avec notre Dockerfile puis on run un container de cette image. On a maintenant un container possédant bind et une configuration basique de DNS.

Commandes utilisé : * `docker build - < Dockerfile`
                    * `docker run -tid -p [container-port]:[host-machine-port] --name [container-name] [image-name]`

2.Modification des différents fichiers présentés ci-dessus pour votre propre domaine.
