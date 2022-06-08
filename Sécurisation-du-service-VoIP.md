# Identification des risques

### DDos
Une attaque DDos consiste à envoyer beaucoup de requêtes pour rendre indisponible un service par les utilisateurs. Pour la VoIP, une attaque DDos est possible en utilisant des botnets ce qui rend le service plus lent jusqu'à être inaccessible.

### Call Tracking
Cette attaque récupère les messages invite et bye ce qui permet de récolter certaines informations sur les appels (comme l'heure d'appel, la durée, ...).

### Man-in-the-middle
Grâce à un serveur de redirection, l'attaquant peut intercepter le trafic entre deux communication et se faire passer pour la personne qui appel.

### Ecoute clandestines
Cette attaque permet de récupérer et décoder des conversations vocales grâce à certains logiciels. Ils convertissent une conversation en un fichier wave et l'attaquant peut alors récupérer des informations sensible comme des mots de passes, ...

### Vishing
Le vishing est une attaque d'hameçonnage vocal. Le pirate appel en prenant l'identité de quelqu'un d'autre pour essayer de récupérer des informations sensible comme des mots de passes, ...


# Contre-mesures contrant les risques identifiés
Il existe des contre-mesures plus globale comme : 
* La mise à jour des services.
* L'utilisation de mot de passe fort.
* Crypter les données.
* ...

### DDos
* Placer la VoIP sur une connexion différente.

### Man-in-the-middle
* Mettre en place un cryptage WAP/WEP sur les différents points d'accès.
* Eviter les réseaux non sécurisé ou public.

### Ecoute clandestines
* Mettre TLS en place afin de sécuriser le trafic.
* Utiliser SRTP pour crypter la VoIP.
* Utiliser un VPN pour la sécurité.
* Crypter les appels avant de les envoyer.

### Vishing
* Ne donner aucune informations sensible par téléphone.

# Choix des contre-mesures et justification.

### Fail2Ban
Fail2Ban permet de vérifier les tentatives de connexions et de bannir les connexions indésirables et répétées.
