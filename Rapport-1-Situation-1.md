# **Problème initial  :**

***

## Symptômes observés :

* Ma machine direction n avait pas d adresse dedie par dhcp 
* Les commandes ping www.google.com et ping www.woodytoys.com retournent des erreurs indiquant une défaillance de la résolution DNS (Temporary failure in name resolution).

### Collecte des symptômes :

* Le serveur DHCP ne fonctionne pas ou n'attribue pas correctement d'adresses IP ou n etais pas encore allume 
* Le serveur DNS (resolver) n'est pas accessible ou mal configuré.
![Capture d'écran 2024-11-27 140513](https://github.com/user-attachments/assets/e49d7b4c-cec5-4d86-9f90-bcb631797a78)

### on peut voir que les ping ne fonctionnent pas, suite a ça je suis partie allume le dhcp et lancée le dns et soa :
## Description du problème : 

En lancant les machines et en utilisant les ping et le dig nous avons pu comprendre que le probleme venait de la recursion du DNS, le probleme se trouvait dans le fichier **named.conf** du resolveur ou l adresse ip du reseau n etait pas la bonne plage d adresse, nous avions **_192.168.1.0/24_**

Nous avions un autre soucis concernant l adresse ip de mon client qui etait pas configure.

## Proposition de solution : 

Concernant la recursion nous avons juste a rajouter la plage **_192.168.0.0/24_** dans le allow-recursion dans le named.conf et de redemarrer le resolveur en mettant ps -A et kill pour arreter le programme et relancer par la suite en tapant named 
Pour l adresse ip si le dhcp fonctionne bien il faut juste taper Ip addr pour qu une add ip soit configurer. 

## mise en pratique de la solution :

![Capture d'écran 2024-11-27 143810](https://github.com/user-attachments/assets/8d8d7735-4c73-47bf-8c5e-72080ca831fd)

Le dhcp est maintenant actif, on peut partir lancer soa et le resolveur avec la commande named

### j ai attribue grace au dhcp une add ip a mon client :

![Capture d'écran 2024-11-27 143925](https://github.com/user-attachments/assets/13268ac2-908a-45f4-99e4-da3549b1e4d5)

**premier probleme regler **

### Suite à ça on peut verifier les differentes connexion avec la commande dig qui verifie la connectivité avec le dns :


![Capture d'écran 2024-11-27 143123](https://github.com/user-attachments/assets/e224a03f-f644-48b7-9220-ccd22c1dd493)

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


