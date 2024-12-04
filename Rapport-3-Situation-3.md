# **Problème initial  :**

* le Ping www.woodytoys.lab ne fonctionnait pas `(Name or service not known)` alors que `ping www.google.com` fonctionne sans soucis 

![Capture d'écran 2024-11-29 002209](https://github.com/user-attachments/assets/feb132db-81f3-47d8-84c8-99c2daaf4f13)

![Capture d'écran 2024-11-29 002234](https://github.com/user-attachments/assets/337c023b-9bbf-41bb-8ba8-08225cba63eb)


## Symptômes observés :

* En testant la commande dig pour interroger le résolveur sur le domaine www.woodytoys.lab, la réponse obtenue dans la AUTHORITY SECTION indique que le serveur fait référence au serveur racine (a.root-servers.net) comme autorité. Cela signifie que le résolveur ne possède pas d'information sur la zone woodytoys.lab et tente de déléguer la requête aux serveurs racines.

![Capture d'écran 2024-11-29 002542](https://github.com/user-attachments/assets/c4044e53-76d5-488c-aff1-2878e5225364)

* J'ai teste SOA de la meme maniere pour voir si il avait aussi un problème en utilisant la commande` dig @192.168.0.3 www.woodytoys.lab`. Les résultats montrent que le SOA fonctionne normalement, ce qui indique que le problème est localisé au niveau du résolveur. 

* On peut comprendre que le serveur DNS ne redirige donc pas les bonne requêtes vers le serveur authoritaire qui est ici SOA concernant woodytoys.lab 

![Capture d'écran 2024-11-29 002731](https://github.com/user-attachments/assets/f728878f-1222-40a7-b28c-303f27088bf0)


* En allant verifier le fichier `named.conf` dans le `bind` du résolveur on peut constater qu'il n'y a pas de `zone woodytoys.lab` configuré, sans ça le résolveur ne redirigeait pas les requêtes vers le SOA (192.168.0.3)

![Capture d'écran 2024-11-29 003027](https://github.com/user-attachments/assets/b2b3fdc7-7cc3-4799-94e0-081620b1325b)



## Description du problème : 

Comme aucune zone spécifique n'était définie pour le domaine `woodytoys.lab`, le résolveur DNS s'appuyait par défaut sur la zone racine pour effectuer ses requêtes, ce qui l'amenait à interroger Internet. Cependant, étant donné que woodytoys.lab est un domaine interne, il ne peut être résolu que par le serveur maître SOA qui détient les informations associées à ce domaine. Sans accès à cette zone interne, le résolveur ne trouvait aucune correspondance pour le domaine demandé. Cette situation entraînait alors l'envoi d'un code d'erreur indiquant l'impossibilité de résoudre la requête.

## Proposition de solution : 

Pour résoudre ce problème, il a suffi d’ajouter une `zone woodytoys.lab` dans le fichier `named.conf` du **résolveur**, puis de redémarrer le service à l’aide des commandes `kill` et `named`. Cette zone a été configurée pour rediriger les requêtes vers le SOA en spécifiant son adresse IP dans les forwarders et en définissant le type de zone sur forward, le `SOA `étant configuré en mode master.

Une fois ces modifications apportées, les pings ont commencé à fonctionner normalement. Ce type de problème, bien que technique, se résout assez rapidement. La commande `dig` s’est avérée d’une grande aide en fournissant des informations claires qui ont permis de cibler rapidement l’origine du dysfonctionnement. En vérifiant les fichiers `named.conf`, il a été possible de repérer et de corriger les éléments nécessaires pour rétablir le bon fonctionnement du DNS.




## mise en pratique de la solution :

![Capture d'écran 2024-11-29 003142](https://github.com/user-attachments/assets/649f12d5-2f2c-4f5d-bb6f-649c53b322dd)

### Maintenant que c'est configuré nous pouvons relancer la machine et aller tester le ping 

![Capture d'écran 2024-11-29 003231](https://github.com/user-attachments/assets/06f9a5df-4ea7-47e6-ace3-5dc1cbd25cfb)

![Capture d'écran 2024-11-29 003319](https://github.com/user-attachments/assets/8a1931cc-2358-46aa-89d1-b963274fdfe5)
 

## **_`Tout fonctionne Parfaitement `_**
