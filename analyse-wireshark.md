DISCLAMER : j'ai utilisé le labo GNS3 web pour avoir plus facile a identifier et expliquer les traces wireshark et aussi parce que je n'arrivais pas à le faire avec mon vrai pc.

![Capture d’écran du 2024-12-19 12-01-21](https://github.com/user-attachments/assets/dde1e109-b777-4f2a-9cde-349893ae6233)



Dans un premier temps, nous pouvons apercevoir les différentes étapes du protocole SMTP qui rappelons le est le protocole qui etablit une connection entre le MTA source et le MTA de destination pour envoyer le mail (et aussi du MUA source au MTA source).

la trame n°4 est juste après la connection telnet et le serveur dit ok je suis prêt a échanger.


L'initialisation:
Le deuxième paquet (la trame n°6) est une initialisation de l'échange entre le client et le serveur, le client (192.168.0.10) avec la commande HELO s'identifie auprès du serveur (mail.woodytoys.lab).
![Capture d’écran du 2024-12-19 12-01-32](https://github.com/user-attachments/assets/5aa32091-1cf3-43c1-ab6e-878d9b381d5c)


3ème paquet : serveur dit ok bien réçu et qu'il est prêt pour la communication 

Envoi des infos de l'expéditeure : 
Avec la commande MAIL FROM, le client informe le serveur de l'adresse mail d'expedition.
![Capture d’écran du 2024-12-19 12-01-37](https://github.com/user-attachments/assets/a908c224-5e0d-4154-be4a-b190926eb98f)
ici c'est toto@ephec.be

Le serveur répond 250 ok == adresse accepté.

Envoi des infos du destinataire : 
MAIL FROM : cette commande informe le serveur de l'adresse mail de l'expéditeur, ici c'est tutu@woodytoys.lab
![Capture d’écran du 2024-12-19 12-01-43](https://github.com/user-attachments/assets/6c9f796a-18fb-4d93-991a-171dd9c07081)

le serveur répond 250 == ok adresse accepté.

contenu de l'email : 
DATA indique que l'expediteur va transmettre le contenu de l'email.
le serveur répond 354 == en attente de données et on peut observer "<CR><LF>.<CR><LF>" qui indique que le champ d'en-tête est terminer.
les données transmise : dans la trame n°25, se termine par un "." 
les trames n°21 et n°23 sont des fragments de DATA (des parties du contenu de l'email qui sont trop gros pour être envoyer en 1 TCP)
![Capture d’écran du 2024-12-19 12-01-56](https://github.com/user-attachments/assets/df027b3b-46ca-4814-b121-78207ec59414)

Il est vrai que j'aurais pu rajouter un subject line et

Trame n°27 le serveur dit ok c'est bon

trame 29 la session SMTP est fini avec la commande QUIT
le serveur envoie 221 2.0.0. BYE pour indiquer que la session est bien terminer proprement
