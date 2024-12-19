**DISCLAMER :** j'ai utilisé le labo GNS3 web pour avoir plus facile a identifier et expliquer les traces wireshark et aussi parce que je n'arrivais pas à le faire avec mon vrai pc.

**J'ai utilisé ChatGPT pour corriger les fautes éventuel de grammaire et d'orthographe. Et seulement dans ce but.**



# Pour SMTP

Dans un premier temps, nous pouvons apercevoir les différentes étapes du protocole SMTP qui rappelons le est le protocole qui etablit une connection entre le MTA source et le MTA de destination pour envoyer le mail (et aussi du MUA source au MTA source).
![Capture d’écran du 2024-12-19 12-01-21](https://github.com/user-attachments/assets/dde1e109-b777-4f2a-9cde-349893ae6233)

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

Explication dans les grandes lignes :
Nous pouvons observer les différentes étapes principales du protocole SMTP. Tout d'abord, il y a l'établissement de la connexion entre le MUA source (l'application où le mail est rédigé) et le MTA source (le serveur de messagerie de l'expéditeur).

Ensuite, l'expéditeur fournit son adresse e-mail, suivie de celle du destinataire. L'en-tête se termine par la séquence <CR><LF>.<CR><LF>, signalant la fin de l'en-tête et le début du contenu du corps du mail, désigné par la commande DATA.

Le corps de l'e-mail contient des informations telles que la ligne d'objet (Subject line), la date, et éventuellement des détails sur l'expéditeur. Ces informations sont suivies du contenu principal de l'e-mail.

Enfin, le serveur répond pour indiquer que tout a été correctement reçu et traité.

# POUR IMAP


![Capture d’écran du 2024-12-19 13-49-52](https://github.com/user-attachments/assets/65e56887-4ca1-4d92-aa1c-c907c11cf0c7)

La connexion commence par le 3-way handshake de TCP. Après cela, notre client est bien connecté au serveur de messagerie, avec le serveur qui répond "OK", indiquant qu'il écoute et qu'il est prêt. D'ailleurs, on peut voir le nom du serveur (Dovecot).
![Capture d’écran du 2024-12-19 13-49-05](https://github.com/user-attachments/assets/d560af0a-4262-4b82-ba51-2ea795e893f8)


![Capture d’écran du 2024-12-19 13-46-45](https://github.com/user-attachments/assets/4b6b3be3-b58d-4b0d-8a9f-241b4d71c357)


La trame 5 est simplement un ACK du client.

Authentification :
La trame 8 montre que le client fait une requête pour s'authentifier (sûrement que la personne veut accéder à sa boîte mail, et donc le client, via le MUA, doit s'authentifier auprès du serveur pour y accéder).
La trame 7 est un accusé de réception de la requête.

On a ensuite, dans la trame 8, la réponse du serveur mail confirmant que l'authentification a réussi et que le client a été connecté avec succès.

Trame 9 : le client demande les capacités du serveur (liste de fonctionnalités supplémentaires qu'un serveur mail peut offrir à un client).

La boîte mail :
Dans la trame 12, le client fait une requête pour accéder à la boîte mail (REQUEST SELECT "INBOX"), avec toujours la réponse "OK" du serveur mail.

La trame 14 demande au serveur d'aller chercher (FETCH) un mail ou plusieurs mails (dans notre cas, un mail).
Trame 15 : la réponse du serveur, qui envoie au client le contenu du mail (sujet, expéditeur, etc.).
On a ensuite le fameux ACK du client qui confirme la réception.
![Capture d’écran du 2024-12-19 14-06-23](https://github.com/user-attachments/assets/88da6407-ddc4-45d5-9c10-14aaabfaaa47)


La suite est la même que précédemment.

Puis, la fin de la conversation entre le client et le serveur avec FIN, ACK.


