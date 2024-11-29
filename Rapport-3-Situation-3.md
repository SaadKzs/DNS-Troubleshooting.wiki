# **Problème initial  :**

* le Ping www.woodytoys.lab ne fonctionnait pas `(Name or service not known)`

![Capture d'écran 2024-11-29 002209](https://github.com/user-attachments/assets/feb132db-81f3-47d8-84c8-99c2daaf4f13)
![Capture d'écran 2024-11-29 002234](https://github.com/user-attachments/assets/337c023b-9bbf-41bb-8ba8-08225cba63eb)


## Symptômes observés :

* Apres avoir tester `dig @192.168.0.2 www.woodytoys.lab` pour vérifier si le resolveur on peut vite comprendre que le resolveur ne fonctionne pas comme il faut 
![Capture d'écran 2024-11-29 002542](https://github.com/user-attachments/assets/c4044e53-76d5-488c-aff1-2878e5225364)
* J'ai tester soa pour voir si il avait aussi un problème et j ai constaté qu'il fonctionnait mais aussi qu'en le comparant au resolveur que l adresse qui etait dans le **`AUTHORITY SECTION`** ne correspondait pas a **`woodytoys.lab`** mais à `root-server` 
* On peut comprendre que le serveur DNS ne redirige donc pas les bonne requêtes vers le serveur authoritaire qui est ici SOA concernant woodytoys.lab 

![Capture d'écran 2024-11-29 002731](https://github.com/user-attachments/assets/f728878f-1222-40a7-b28c-303f27088bf0)


* En allant verifier le fichier `named.conf` dans le `bind` du résolveur on peut constater qu'il n'y a pas de `zone woodytoys.lab` configuré, sans ça le résolveur ne redirigeait pas les requêtes vers le SOA (192.168.0.3)
![Capture d'écran 2024-11-29 003027](https://github.com/user-attachments/assets/b2b3fdc7-7cc3-4799-94e0-081620b1325b)



## Description du problème : 
Comme il n'existait pas de zone pour `woodytoys.lab` le dns utilisait sa zone qui interrogeait internet, c etait la seule qu il pouvait interroger, `woodytoys.lab` etant un `domain interne` et qui peut etre seulement s'etre autorisé l'acces par le `master SOA`, Suite à tout ca un code erreur nous est envoyé 
## Proposition de solution : 
Nous devons rajouter une zone `woodytoys.lab` dans le fichier `named.conf` du resolveur, enregistrer et `redemarrer` ca grace à `kill` puis `named`,
Quand ca sera fait le dns enverra les requete vers le SOA, en mettant l'adresse ip du SOA dans` le forwarders `et en le mettant en `type forwar`d (le SOA est en master). Le ping pourra enfin fonctionner après, au final c'est pas si long comme problème à régler, on peut remercier les dig qui nous guide pas mal avec les infos qu'ils nous fournissent, en allant vérifier les fichiers `named.conf` on trouve au final les choses à modifier 




## mise en pratique de la solution :

![Capture d'écran 2024-11-29 003142](https://github.com/user-attachments/assets/649f12d5-2f2c-4f5d-bb6f-649c53b322dd)

### * Maintenant que c'est configuré on peut relancer la machine et aller tester le ping 

![Capture d'écran 2024-11-29 003231](https://github.com/user-attachments/assets/06f9a5df-4ea7-47e6-ace3-5dc1cbd25cfb)

![Capture d'écran 2024-11-29 003319](https://github.com/user-attachments/assets/8a1931cc-2358-46aa-89d1-b963274fdfe5)
 

## **_`Tout fonctionne Parfaitement `_**
