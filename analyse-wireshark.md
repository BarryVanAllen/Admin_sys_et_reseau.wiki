DISCLAMER : j'ai utilisé le labo GNS3 web pour avoir plus facile a identifier et expliquer les traces wireshark et aussi parce que je n'arrivais pas à le faire avec mon vrai pc.

![Capture d’écran du 2024-12-19 11-51-41](https://github.com/user-attachments/assets/a4044e15-47d1-4d2e-8b23-4d3c510ef577)



Dans un premier temps, nous pouvons apercevoir les différentes étapes du protocole SMTP qui rappelons le est le protocole qui etablit une connection entre le MTA source et le MTA de destination pour envoyer le mail (et aussi du MUA source au MTA source).

la trame n°4 est juste après la connection telnet et le serveur dit ok je suis prêt a échanger.


L'initialisation:
Le deuxième paquet (la trame n°18) est une initialisation de l'échange entre le client et le serveur, le client (192.168.0.10) avec la commande HELO s'identifie auprès du serveur (mail.woodytoys.lab).

3ème paquet : serveur dit ok bien réçu et qu'il est prêt pour la communication 

Envoi des infos de l'expéditeure : 
Avec la commande MAIL FROM, le client informe le serveur de l'adresse mail d'expedition.
ici c'est toto@ephec.be
Le serveur répond 250 ok == adresse accepté.

Envoi des infos du destinataire : 
MAIL FROM : cette commande informe le serveur de l'adresse mail de l'expéditeur, ici c'est tutu@woodytoys.lab
le serveur répond 250 == ok adresse accepté.

contenu de l'email : 
DATA indique que l'expediteur va transmettre le contenu de l'email.
le serveur répond 354 == en attente de données et on peut observer "<CR><LF>.<CR><LF>" qui indique que le champ d'en-tête est terminer.
les données transmise : dans la trame n°26, se termine par un "." 
les trames n°22 et n°24 sont des fragments de DATA (des parties du contenu de l'email qui sont trop gros pour être envoyer en 1 TCP)

Il est vrai que j'aurais pu rajouter un subject line et

Trame n°28 le serveur dit ok c'est bon

trame 30 la session SMTP est fini avec la commande QUIT
le serveur envoie 221 2.0.0. BYE pour indiquer que la session est bien terminer proprement
