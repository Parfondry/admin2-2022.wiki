## Testing manuel du bon fonctionnement du service mail

Plusieurs lignes de commande vont être listées ci-dessous. Si toute les commandes répondent de la même manière que dans cette section, alors le service mail fonctionne correctement. Une dépendance du mauvais fonctionnement de ce service peut également venir d'un autre service, le DNS.

1. Vérifier que le DNS est bien activé : 

* ```dig @localhost m1-1.ephec-ti.be``` devrait répondre : 
```
...
status: NOERROR
...
;; QUESTION SECTION:
;m1-1.ephec-ti.be.			IN	A

;; ANSWER SECTION:
m1-1.ephec-ti.be.		3600	IN	A	176.96.231.195
```


* ```dig @localhost m1-1.ephec-ti.be MX``` devrait répondre : 
```
...
status: NOERROR
...
QUESTION SECTION:
;m1-1.ephec-ti.be.			IN	MX

;; AUTHORITY SECTION:
m1-1.ephec-ti.be.		        IN      ..
```