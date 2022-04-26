# Répartition des services
Il nous semblait logique de séparer la DMZ du réseau interne car ils n'ont pas le même besoin de sécurité ni d'accessibilité. La DMZ, qui contient le serveur web externe, le SOA externe, le VOIP et le mail, doit être accessible depuis l'extérieur du réseau de l'entreprise et doit donc avoir une grande sécurité. La zone interne est inaccessible de l'extérieur et doit se protéger que des attaques interne au réseau. Et cela nous permet d'être en adéquation avec ce que sera le réseau de l'entreprise.
* VPS - Mickael : Réseau interne et postes utilisateurs. 
* VPS - Robin : DMZ (VOIP et Mail)
* VPS - Nathan : DMZ (DNS externe et serveur web)

# Schéma Logique de nos VPS
Nous avons indiqué dans le schéma nos trois VPS avec les différents containers qu'ils contiennent ainsi que leurs ports ouverts.
![schéma logique](https://github.com/Parfondry/admin2-2022/blob/main/Image_wiki/proto/Blank%20diagram%20-%20Sch%C3%A9ma%20du%20prototype.png)


En cas de fusion avec une autres entreprises, nous garderons la même structures en vérifiant que les serveurs actuelles possèdent les capacités nécessaires pour absorber la seconde entreprises. Dans le cas contraires, ils nous faudra déployer de nouveaux serveurs mais pour cela une analyse des coûts sera demandés.