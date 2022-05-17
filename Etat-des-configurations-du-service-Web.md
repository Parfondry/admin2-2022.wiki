# Configuration service Web
## Organisation des différentes configurations

Retrouvez [ici](https://github.com/Parfondry/admin2-2022/tree/web/Web) les fichiers de configurations pour le service Web.

L'organisation des fichiers que nous avons utilisé est la suivante:

* Les VirtualHost des différents site web sont dans config
* Les fichiers utilisés pour le site web public sont dans site/www
* Les fichiers utilisés pour le site web b2b sont dans site/b2b

## Maintenance du service Web
### Ajouts d'une nouvelle page web à l'un des sites

* Avant modifications, arrêter le service Apache2 : `apache2ctl stop`
* Ajouter la nouvelle page souhaitée dans le fichier du site public ou b2b
* Relancer le service Apache2 : `apache2ctl start`

### Mise à jour des différents services utilisés

Apache
* Regarder quel version d'Apache est installé actuellement : `apache2 -v`
* Arrêter le service Apache2 : `apache2ctl stop`
* Faire la mise à jour du gestionnaire de package : `apt-get update apache2`, `apt-get upgrade apache2`
* Réinstaller le gestionnaire de package : `apt-get install apache2`
* Relancer le service Apache2 : `apache2ctl start`
* Regarder quel version d'Apache est installé actuellement : `apache2 -v`

### Problèmes régulièrement rencontré

* Le port 80 est déjà utilisé et le serveur ne veut pas se lancer.
  * Vérifier quel processus tourne actuellement sur le port 80 et arrêter ce processus ou changer son port.
  * Modifier le port utilisé par Apache dans le fichier VirtualHosts.