# **Problème initial  :**

* Les pings vers certains noms de domaine, comme www.google.com fonctionnaient, mais ceux vers www.woodytoys.lab échouaient avec l'erreur `Name or service not known`.

![Capture d'écran 2024-11-27 164607](https://github.com/user-attachments/assets/2ebfbf43-5a48-4fca-b30c-5a8dd3485f95)


## Symptômes observés :

* Si nous revenons sur La capture Wireshark, nous pouvons voir des requêtes DNS envoyées par le client `192.168.0.10` vers le résolveur `192.168.0.2` concernant le domaine www.woodytoys.lab. Le résolveur répond par `"No such name"`, indiquant qu'il ne peut pas résoudre ce domaine. Cela révèle un problème de configuration soit au niveau du résolveur, soit au niveau du serveur SOA (mauvaise configuration de la zone woodytoys.lab).

* Ensuite nous pouvons voir qu en faisant un dig vers l adresse du soa avec google.com nous avons les differentes informations qui sont envoyées et recu par le client (direction) l'erreur `destination unreachable` est affichée

![Capture d'écran 2024-11-27 165930](https://github.com/user-attachments/assets/4809a613-bcac-4e2d-ad31-a6a734064062)

#### `(la trace wireshark) ↓↓↓` 

![Capture d'écran 2024-11-27 170104](https://github.com/user-attachments/assets/1f4d23ee-4810-489c-be53-614e8852e0f1)

* A l'aide de la commande` netstat -nltpu`, j'ai constaté que le serveur SOA n'écoutait que sur l'adresse `127.0.0.1`, qui correspond à l'interface loopback. Cela signifie que le serveur DNS n'était accessible qu'à partir de lui-même et non depuis d'autres machines du réseau. Cette configuration incorrecte empêchait les clients ou les autres serveurs de communiquer avec le SOA pour résoudre les requêtes DNS.


![Capture d'écran 2024-12-04 231142](https://github.com/user-attachments/assets/eef8f104-5572-4b0b-b951-eb0217eae050)


## Description du problème : 
* Le fichier de zone SOA pour woodytoys.lab était mal configuré, ce qui empêchait la résolution des noms de domaine associés 
* Les autres zones fonctionnaient correctement, ce qui explique pourquoi www.google.com était résolu.
* Les requêtes pour www.woodytoys.lab échouaient car le serveur DNS ne trouvait pas les enregistrements correspondants dans la zone SOA configurée.
![Capture d'écran 2024-11-27 170217](https://github.com/user-attachments/assets/20ea9721-4fa2-4f79-87d2-fac8f7892d84)


## Proposition de solution : 


Le problème est dans la configuration de la directive `listen-on` dans le fichier named.conf du serveur SOA, qui était paramétrée pour écouter uniquement sur l’adresse `192.168.0.3`. Une fois cette configuration corrigée, le redémarrage du SOA a été effectué en arrêtant le processus avec la commande `kill`, suivi d’un redémarrage via la commande `named`.

## mise en pratique de la solution :

J'ai modifié l'adresse IP spécifiée dans la directive listen-on pour utiliser la valeur any. Cela permet au serveur DNS de répondre aux requêtes entrantes sur toutes les interfaces réseau disponibles. Dans le fichier de configuration `Bind (named.conf)`, la directive `listen-on` est utilisée pour définir précisément les interfaces ou adresses IP sur lesquelles le serveur DNS doit écouter. En configurant `any`, le serveur est configuré pour accepter des requêtes depuis toutes les **interfaces** sans restriction.

![Capture d'écran 2024-11-27 170409](https://github.com/user-attachments/assets/f3a700b8-dcf5-42bf-b51d-392dca82cbf5)

## Resultat : 

#### Pour terminer, les tests, tels que les commandes `ping` et `dig`, fonctionnent désormais sans problème, confirmant que le serveur DNS répond correctement aux requêtes. Le problème a été résolu en modifiant `listen-o`n dans le fichier de configuration du `named.conf` dans le `SOA`. Cette modification a permis au serveur d'écouter sur toutes les interfaces réseau disponibles, rétablissant ainsi son bon fonctionnement.


![Capture d'écran 2024-11-27 171159](https://github.com/user-attachments/assets/38051585-0a74-415d-bb31-29f2df6cdee2)

![Capture d'écran 2024-11-27 170702](https://github.com/user-attachments/assets/3b48c008-0c74-445f-a4e4-9dc590d403b8)

