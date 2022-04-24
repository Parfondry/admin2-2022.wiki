## Schéma entreprise

![](https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/Sch%C3%A9ma%20entreprise/Blank%20diagram%20-%20Sch%C3%A9ma%20de%20l'entreprise.png?raw=true)


## Zone réseau interne:
Notre réseau LAN est constituée de tous les postes utilisateurs des employés de WoodyToys ainsi que les différents téléphones VoIP.

## Trusted zone:
La trusted zone est une zone protégée par un firewall. Il autorise certains trafic pour la récupération de données. Cette zone n'est accessible que depuis notre réseau interne. Nous y avons mis le SOA interne, résolveur interne et serveur web interne.

## Demilitarized Zone:
La DMZ est une zone séparée du réseau local par un firewall. Elle contient les serveurs qui sont accessible par internet. Elle est isolé du réseau local pour garantir sa sécurité et protégée par un firewall qui bloque les requêtes entrante vers le réseau local. En cas de problèmes, un pirate n'aura pas accès aux données se trouvant dans le réseau local.

Notre DMZ contient:
* Un serveur VoIP car les commerciaux et le secrétariat doivent être joignable depuis l'extérieur de l'entreprise.
* Un serveur mail qui doit être capable d'envoyer des mails en interne et en externe.
* Un serveur DNS
* Un serveur web qui contient le site web de l'entreprise.