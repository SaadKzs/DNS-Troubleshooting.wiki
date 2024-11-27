# **Problème initial  :**

* Les pings vers certains noms de domaine, comme www.google.com, fonctionnaient, mais ceux vers www.woodytoys.lab échouaient avec l'erreur Name or service not known.
![Capture d'écran 2024-11-27 164607](https://github.com/user-attachments/assets/2ebfbf43-5a48-4fca-b30c-5a8dd3485f95)


## Symptômes observés :

* Le problème ne vient pas de la connectivité ou du serveur DNS lui-même, mais de la configuration des zones dans le fichier de zone SOA.
* On peut voir qu en faisant un dig vers l adresse du soa avec google.com on peut voir quand j ai lance wireshark pour avoir les differentes informations qui sont envoye et recu par le client (direction) on a une erreur, destination unreachable, suite a ca j ai compris que le probleme venait du SOA 
![Capture d'écran 2024-11-27 165930](https://github.com/user-attachments/assets/4809a613-bcac-4e2d-ad31-a6a734064062)
![Capture d'écran 2024-11-27 170104](https://github.com/user-attachments/assets/1f4d23ee-4810-489c-be53-614e8852e0f1)


## Description du problème : 
* Le fichier de zone SOA pour woodytoys.lab était mal configuré, ce qui empêchait la résolution des noms de domaine associés 
* Les autres zones fonctionnaient correctement, ce qui explique pourquoi www.google.com était résolu.
* Les requêtes pour www.woodytoys.lab échouaient car le serveur DNS ne trouvait pas les enregistrements correspondants dans la zone SOA configurée.
![Capture d'écran 2024-11-27 170217](https://github.com/user-attachments/assets/20ea9721-4fa2-4f79-87d2-fac8f7892d84)



## Proposition de solution : 

Le problème etait dans le listen-on qui etait defini par 192.168.0.3 dans le fichier de configuration named.conf du SOA. Apres ca il faut juste redemarrer le soa en utilisant kill puis named pour redemarrer 
## mise en pratique de la solution :

j ai change l add ip en any pour permettre le listen on d etre fonctionnel, le listen on permet dans le fichier de configuration de Bind named.conf de contrôler sur quelles interfaces réseau ou adresses IP spécifiques le serveur DNS écoute pour les requêtes DNS entrantes.
en mettant any il permet de repondre à toutes les interfaces 

![Capture d'écran 2024-11-27 170409](https://github.com/user-attachments/assets/f3a700b8-dcf5-42bf-b51d-392dca82cbf5)
## Resultat : 
### Pour finir on peut voir que les ping fonctionnent sans probleme et que les dig aussi, le probleme a ete resolu, au final il fallait juste changer le listen on 
![Capture d'écran 2024-11-27 171159](https://github.com/user-attachments/assets/38051585-0a74-415d-bb31-29f2df6cdee2)
![Capture d'écran 2024-11-27 170702](https://github.com/user-attachments/assets/3b48c008-0c74-445f-a4e4-9dc590d403b8)

