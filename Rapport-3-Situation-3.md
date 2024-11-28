# **Problème initial  :**

* le Ping www.woodytoys.lab ne fonctionnait pas 

![Capture d'écran 2024-11-29 002209](https://github.com/user-attachments/assets/feb132db-81f3-47d8-84c8-99c2daaf4f13)
![Capture d'écran 2024-11-29 002234](https://github.com/user-attachments/assets/337c023b-9bbf-41bb-8ba8-08225cba63eb)


## Symptômes observés :

* Apres avoir tester `dig @192.168.0.2 www.woodytoys.lab` pour vérifier si le resolveur on peut vite comprendre que le resolveur ne fonctionne pas comme il faut 
![Capture d'écran 2024-11-29 002542](https://github.com/user-attachments/assets/c4044e53-76d5-488c-aff1-2878e5225364)
* J'ai tester soa pour voir si il avait aussi un problème et j ai constaté qu'il fonctionnait mais aussi qu'en le comparant au resolveur que l adresse qui etait dans le **`AUTHORITY SECTION`** ne correspondait pas a **`woodytoys.lab`** mais à `root-server`
![Capture d'écran 2024-11-29 002731](https://github.com/user-attachments/assets/f728878f-1222-40a7-b28c-303f27088bf0)


* 



## Description du problème : 
## Proposition de solution : 
## mise en pratique de la solution :