Etudiant : Théo Cahuzac HE202349 

classe : 2TL2 

Date : 29-11-2024

Disclamer : Dans tous les fichiers de configuration, il n'y avait pas les mentions "forward only;" dans le fichier named.conf du resolver. Dans certains cas, cela fonctionnait sans, mais dans d'autres cas, comme pour le deuxième dépannage, cela ne fonctionnait pas et il fallait les rajouter.

## Premier cas :
### Identification du problème : 
- Les PC clients n'arrivent pas à accéder à internet (les pings vers www.google.com et www.woodytoys.lab n'aboutissent pas).

### Collecte des symptômes : 
**premier outil** : Wireshark afin d'examiner les paquets envoyés depuis le PC client "direction" et identifier le ou les destinataires. 
![Capture d’écran du 2024-11-29 02-00-27](https://github.com/user-attachments/assets/1ac79e8c-1b10-4b11-bfc4-acdeee6f2a52)
Cela montre que les paquets partent bien vers le resolver (J'ai fait un ifconfig eth0 pour voir l'adresse IP du resolver), mais que les requêtes sont refusées par le resolver.

**deuxième outils** : nslookup www.google.com (fait depuis le PC client 'direction') qui me répond "Got recursion not available from 192.168.0.2" et que la connexion est refusée.

**Troisième outil **: netstat -nltpu qui m'indique sur quel port, quel programme écoute, et le programme avec le PID correspondant à dhcpd écoute sur tous les ports.
Grâce à ces résultats, je déduis qu'il y a un problème avec le resolver et plus particulièrement son fichier de configuration named.conf.

### Description du problème : 
En ouvrant le fichier named.conf pour vérification, j’ai remarqué que l’adresse IP autorisée pour les requêtes récursives était incorrecte. Elle pointait vers une valeur erronée (192.168.1.0).
Le resolver refusait toutes les requêtes de notre réseau car il était configuré pour accepter un autre réseau et non le nôtre, d'où le refus des requêtes récursives du PC client.

### Proposition de solution : 
Changer la valeur erronée "192.168.1.0" en "192.168.0.0".

J'ai redémarré le service avec la commande service named restart.
Ping vers www.google.com et www.woodytoys.lab : ![Capture d’écran du 2024-11-29 01-57-12](https://github.com/user-attachments/assets/fb4952f3-3ae5-4fbf-a7e8-d77e50768ed6)


## Deuxième cas : 
### Identification du problème : 
Les PC clients savent atteindre des sites comme Google, mais pas woodytoys.lab.
Le ping vers "www.google.com" fonctionne, mais le ping vers "www.woodytoys.lab" échoue avec l’erreur "Name or service not known".

### Collecte des symptômes : 
**Premier outil** : nslookup www.woodytoys.lab (fait depuis le PC client 'direction') et ça renvoie "NXDOMAIN Server can't find www.woodytoys.lab."
**Deuxième outil** : Wireshark. Pour être sûr que ce soit le SOA, j'ai fait une analyse Wireshark du PC client "direction", et j'aperçois que les paquets partent bien et arrivent bien au resolver, qui les accepte mais répond qu'il n'y a pas de serveur pour www.woodytoys.lab.
![Capture d’écran du 2024-11-29 02-07-49](https://github.com/user-attachments/assets/dfdd38ec-e49c-48fa-b29a-27ab0af41487)

**Troisème outils** : ifconfig eth0 sur le SOA pour vérifier que son adresse IP est correcte, et elle l'est.

Deux hypothèses me viennent à l'esprit :
- Le resolver n'a pas de zone www.woodytoys.lab dans son fichier named.conf ou il est mal configuré.
- Le SOA a été mal configuré, et soit il n'écoute pas sur les bons ports, soit les zones ont été mal configurées, etc.


### Description du problème : 

J'ai vérifié le fichier named.conf du serveur SOA. Dans la directive "listen-on", seule l’adresse IP "127.0.0.1" (boucle locale) était configurée. Cela signifiait que le serveur SOA n’écoutait que les requêtes provenant de la machine elle-même, ce qui empêchait les requêtes des autres machines d'être entendues.

### Proposition de solution :
Modifier la directive listen-on en :

"listen-on { any; };"

Après avoir redémarré le service avec service named restart, le problème a été résolu et le ping vers "www.woodytoys.lab" a fonctionné.

![Capture d’écran du 2024-11-29 02-18-15](https://github.com/user-attachments/assets/9394df67-d02d-4b0d-8b9f-b18645938da5)

## Troisème cas : 
### Identification du problème : 
C'est le même problème que le deuxième cas. Les PC clients savent atteindre des sites comme Google, mais pas woodytoys.lab.
Le ping vers "www.google.com" fonctionne, mais le ping vers "www.woodytoys.lab" échoue avec l’erreur "Name or service not known".

### Collecte des symptômes :
**Premier outil** : Je fais un dig www.woodytoys.lab qui retourne "NXDOMAIN", en clair il ne trouve pas de serveur DNS pour ce domaine.
**Deuxième outil** : ifconfig eth0 pour vérifier si l'adresse IP est correcte, et oui, elle l'est.

Deux hypothèses me viennent à l'esprit :
- Le resolver n'a pas de zone www.woodytoys.lab dans son fichier named.conf ou il est mal configuré.
- Le SOA a été mal configuré, et soit il n'écoute pas sur les bons ports, soit les zones ont été mal configurées, etc.

### Description du problème : 
J'ai vérifié le fichier named.conf du serveur SOA. Tout allait bien, donc j'ai vérifié dans le fichier named.conf du resolver, et en effet, ma première hypothèse était correcte : dans le fichier, les zones woodytoys.lab et 0.168.192.in-addr.arpa n’étaient pas définies.

J’ai donc ajouté les configurations suivantes :zone "woodytoys.lab" IN { type forward; forwarders { 192.168.0.3; }; forward only; };

zone "0.168.192.in-addr.arpa" IN { type forward; forwarders { 192.168.0.3; }; forward only; };

J’ai ensuite utilisé la commande named-checkconf pour vérifier la validité de la configuration. Une fois confirmé qu’il n’y avait aucune erreur, j’ai redémarré le service avec service named restart.
Enfin, un test avec nslookup et un ping vers "www.woodytoys.lab" ont confirmé que le problème était résolu.