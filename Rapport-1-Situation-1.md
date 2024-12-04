Profil de l eleve : Zebiri Saad 2TM2

# **Problème initial  :**

***

## Symptômes observés :

* Les commandes ping www.google.com et ping www.woodytoys.com retournent des erreurs indiquant (Temporary failure in name resolution).

### Collecte des symptômes :


### on peut voir que les ping ne fonctionnent pas.

![Capture d'écran 2024-11-27 140513](https://github.com/user-attachments/assets/e49d7b4c-cec5-4d86-9f90-bcb631797a78)



* J ai decidé de lancer une requete wireshark et sur wireshark, nous observons que le client `192.168.0.10` envoie des requêtes DNS au résolveur `192.168.0.2` pour des enregistrements de type A et AAAA, notamment pour les domaines `www.google.com` et `www.woodytoys.lab`. Cependant, le résolveur répond avec le statut REFUSED, ce qui indique un rejet des requêtes. Les paquets montrent aussi que la récursion est désactivée sur le résolveur, du coup il ne peut plus traiter les demandes ou interroger d autres serveurs pour obtenir les informations manquantes. 
![Capture d'écran 2024-12-04 202503](https://github.com/user-attachments/assets/e70e134e-a607-4226-884b-9af142c84519)



## Description du problème : 

![Capture d'écran 2024-11-27 143123](https://github.com/user-attachments/assets/e224a03f-f644-48b7-9220-ccd22c1dd493)

En lancant les machines et en utilisant les` ping` et `wireshark`, `dig` et `nslookup` qui tous les trois renvoyaient une erreur `(REFUSED)` nous avons pu comprendre que le probleme venait de la recursion du DNS, la premiere chose a laquelle nous devons penser est le fichier **named.conf** du resolveur qui est surement le probleme, nous devons verifier qu'il est bien configuré.

L'image qui suit indique que le serveur DNS est correctement configuré pour écouter les requêtes sur les interfaces `127.0.0.1` et réseau local `192.168.0.2`, et est prêt à recevoir des requêtes sur les ports standards du DNS (53 en TCP et UDP). Le fait qu'il écoute sur ces adresses montre qu'il peut recevoir des requêtes des clients internes et fournir des réponses si la configuration est correcte.


![image](https://github.com/user-attachments/assets/a7d4d64b-7fd3-460a-a645-e3317310c23b)

## Proposition de solution : 

Concernant la recursion nous avons juste a rajouter la plage **_192.168.0.0/24_** dans le allow-recursion dans le named.conf et de redemarrer le resolveur en mettant ps -A et kill pour arreter le programme et relancer par la suite en tapant named 
Pour l adresse ip si le dhcp fonctionne bien il faut juste taper Ip addr pour qu une add ip soit configurer. 

## mise en pratique de la solution :


#### en allant verifier le named.conf dans le resolveur on realise que l add ip dans allow-recursion est mauvaise 

#### le serveur DNS donc était mal configuré pour autoriser les requêtes récursives sur le réseau 192.168.0.0/24

![Capture d'écran 2024-11-27 142825](https://github.com/user-attachments/assets/0d165bd6-8560-49f8-8d0f-9b9faf00d324)

###  une fois modifiée en mettant la bonne adresse ip : 

![Capture d'écran 2024-11-27 145318](https://github.com/user-attachments/assets/66df3293-4215-4bdd-9877-3715a883da6a)

#### On peut enfin voir que le dig fonctionne et que les ping fonctionnent aussi :

![Capture d'écran 2024-11-27 144021](https://github.com/user-attachments/assets/0dddaa87-6dbf-4100-b0ed-17e9658208bd)

![Capture d'écran 2024-11-27 152020](https://github.com/user-attachments/assets/267d0478-4256-4d3d-ab75-01ede34565f8)
![Capture d'écran 2024-11-27 144134](https://github.com/user-attachments/assets/e709db78-c330-493a-ae62-19ee1e12587f)

(jme suis trompe en pingant .be et pas .lab c est pour cela que j ai mis 2 screens concernant les ping )


