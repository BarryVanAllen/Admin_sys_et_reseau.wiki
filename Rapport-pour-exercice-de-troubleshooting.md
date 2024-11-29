Disclamer : dans tout les fichier config, il n'y avait pas les mentions "forward only;" dans le fichier named.conf du reslover et dans certain cas ca fonctionnais sans, dans d'autre cas comme le 2ème troubleshooting ca ne fonctionnais pas et il fallais les rajouter.

## Premier cas :
### Identification du problème : 
- Les pc clients n'arrivent pas à acceder à internet (les ping vers www.google.com, www.woodytoys.lab n'aboutissent pas).

### Collecte des symptômes : 
**premier outils** : wireshark afin d'examiner les paquets envoyer depuis le pc client "direction" et qui est le ou les destinataires.
![Capture d’écran du 2024-11-29 02-00-27](https://github.com/user-attachments/assets/1ac79e8c-1b10-4b11-bfc4-acdeee6f2a52)

Cela montre que les paquets partent bien vers le resolver (J'ai fait un ifconfig eth0 pour voir l'addresse ip du resolver) mais que les requêtes sont refusé par le resolver.
**deuxième outils** : nslookup www.google.com  (fait depuis le pc client 'direction') qui me répond "Got recursion not available from 192.168.0.2" et que la connexion est refusé.

grace à ces résultat je déduis que il y à un problème avec le resolver et plus particulièrement son fichier de configuration named.conf

### Description du problème : 
En ouvrant le fichier named.conf pour vérification, j’ai remarqué que l’adresse IP autorisée pour les requêtes récursives était incorrecte. Elle pointait sur une valeur erronée (192.168.1.0).
Le résolver refusait toutes les réquêtes de notre réseau car il était configurer pour accepter un autre réseau et non le notre. d'ou le refus des requêtes récursives du pc client.

### Proposition de solution : 
changer la valeur érronée : "192.168.1.0" en "192.168.0.0".

J'ai redémarré le service avec la commande "service named restart"
ping vers www.google.com et www.woodytoys.lab : ![Capture d’écran du 2024-11-29 01-57-12](https://github.com/user-attachments/assets/fb4952f3-3ae5-4fbf-a7e8-d77e50768ed6)


## Deuxième cas : 
### Identification du problème : 
Les pc clients savent atteindre les sites comme google mais pas woodytoys.lab
ping vers "www.google.com" fonctionne mais ping vers www.woodytoys.lab échoue avec l’erreur "Name or service not known". 

### Collecte des symptômes : 
Premier outil : nslookup www.woodytoys.lab (fait depuis le pc client 'direction') et ca renvoie "NXDOMAIN Server can't find www.woodytoys.lab."
Deuxième outil : wireshark, pour être sur que ce soit le soa je fait une analyse wireshark du pc client "direction" et j'apperçois que les paquet partent bien et arrivent bien au résolveur qui les acceptes mais qui répond que il n'y a pas de serveur www.woodytoys.lab.
![Capture d’écran du 2024-11-29 02-07-49](https://github.com/user-attachments/assets/dfdd38ec-e49c-48fa-b29a-27ab0af41487)

Troisème outils : ifconfig eth0 sur le soa pour vérifier que son addresse ip est correct et elle l'est.

2 hypothèses me viennent en tête : 
1 : le résolver n'a pas de zone www.woodytoys.lab dans son fichier named.conf ou il est mal configurer.
2 : le soa à été mal configurer et soit il n'écoute pas sur les bon port, soit les zones on été mal configurer, etc.


### Description du problème : 

J'ai vérifié le fichier "named.conf" du serveur SOA. Dans la directive "listen-on", seule l’adresse IP "127.0.0.1" (boucle locale) était configurée. Cela signifiait que le serveur SOA n’écoutait que les requêtes provenant de la machine elle-même, ce qui empêchait les requêtes des autres machines d'être entendu.

### Proposition de solution :
modifier la directive listen-on en :

"listen-on { any; };"

Après avoir redémarré le service avec : service named restart
Le problème a été résolu et le ping vers "www.woodytoys.lab" a fonctionné.

![Capture d’écran du 2024-11-29 02-18-15](https://github.com/user-attachments/assets/9394df67-d02d-4b0d-8b9f-b18645938da5)