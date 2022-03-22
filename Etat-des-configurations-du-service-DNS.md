# Etat des configurations du service DNS


### Installation pour notre serveur DNS : 


### Fichier de configuration : 

La configuration de notre serveur DNS est divisé en 4 fichiers : 

1. [named.conf] : 

Le fichier principal pour une configuration à l'aide de BIND9. Je pourrais mettre toute ma configuration dans ce seul fichier, mais pour avoir une configuration propre, j'ai préféré juste inclure le fichier qui contient les options de ma configuration, la configuration locale du serveur DNS et notre zone. 

2.  [named.conf.options] : 

Ce fichier contient l'ensemble des options de configuration du serveur DNS. C'est sur ce fichier ou nous définirons la sécurité, gérer les accès, contrôler les requêtes ... .

3. [named.conf.local] : 

Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine. Il permet aussi l'ajout ou les suppressions de zones pour l'instant, je n'ai que mon domaine "tl1-3.ephec-ti.be". `

4. [db.tl1-3.ephec-ti.be] : 

Mon fichier de zone contenant tous les enregistrements nécessaires pour le domaine "tl1-3.ephec-ti.be". .