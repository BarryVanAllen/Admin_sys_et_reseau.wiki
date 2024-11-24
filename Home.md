# ** A refaire dans le format que le prof veux **

### Rapport de Troubleshooting DNS
### 1er cas : Problème de requêtes récursives

Tout d'abord, j'ai effectué un ping vers "www.google.com", mais celui-ci n’a pas abouti. Pour investiguer davantage, j’ai refait le test tout en capturant les échanges réseau avec Wireshark. J’ai pu constater que les requêtes étaient bien transmises au résolveur via le switch, mais que le résolveur refusait les requêtes.

J’ai ensuite ouvert la console du résolveur pour examiner le fichier "named.conf". Après vérification, j’ai remarqué que l’adresse IP autorisée pour les requêtes récursives était incorrecte. Elle pointait sur une valeur erronée (192.168.1.0), que j’ai corrigée en "192.168.0.0".

J'ai redémarré le service avec la commande "service named restart"

le ping vers "www.woodytoys.lab" a fonctionné correctement.

### ## 2ème cas : Problème d’écoute des requêtes externes

J’ai testé un ping vers "www.google.com", qui fonctionnait parfaitement. Cependant, le même test vers "www.woodytoys.lab" a échoué avec l’erreur "_Name or service not known_". Un test avec nslookup a renvoyé :

"_NXDOMAIN_
_Server can't find www.woodytoys.lab._"

J’ai d’abord vérifié si le serveur SOA avait la bonne adresse IP attribuée et en effet elle était correct. J'ai ensuite vérifié le fichier "named.conf" du serveur SOA. Dans la directive "listen-on", seule l’adresse IP "127.0.0.1" (boucle locale) était configurée. Cela signifiait que le serveur SOA n’écoutait que les requêtes provenant de la machine elle-même, ce qui empêchait les requêtes des autres machines d'être entendu.

Pour corriger cela, j’ai modifié la directive listen-on en :

"_listen-on { any; };_"

Après avoir redémarré le service avec : service named restart

Le problème a été résolu et le ping vers "www.woodytoys.lab" a fonctionné.

### 3ème cas : Zones non définies sur le résolveur

Dans ce cas, un ping vers "www.google.com" fonctionnait normalement, mais pas celui vers "www.woodytoys.lab". Le test avec nslookup renvoyait une erreur :

"_NXDOMAIN_
_Server can't find www.woodytoys.lab._"

Pour investiguer, j’ai d’abord vérifié si le serveur SOA avait la bonne adresse IP attribuée, ce qui était bien le cas. Ensuite, j’ai inspecté la configuration du fichier named.conf du résolveur. J’ai découvert que les zones "woodytoys.lab" et "0.168.192.in-addr.arpa" n’étaient pas définies.

J’ai donc ajouté les configurations suivantes :

zone "woodytoys.lab" IN {
    type forward;
    forwarders { 192.168.0.3; };
    forward only;
};

zone "0.168.192.in-addr.arpa" IN {
    type forward;
    forwarders { 192.168.0.3; };
    forward only;
};

J’ai ensuite utilisé la commande **named-checkconf** pour vérifier la validité de la configuration. Une fois confirmé qu’il n’y avait aucune erreur, j’ai redémarré le service avec : service named restart .

Enfin, un test avec **nslookup** et ping vers "www.woodytoys.lab" a confirmé que le problème était résolu.

### Conclusion

Dans ces trois cas, l’approche méthodique d’investigation (analyse des logs, vérification de la configuration, et utilisation d’outils comme Wireshark, nslookup et named-checkconf) a permis d’identifier et de corriger les problèmes de manière efficace. Ces exercices m'ont permis de mieux comprendre les mécanismes de résolution DNS ainsi que les interactions entre le résolveur et le serveur SOA.
