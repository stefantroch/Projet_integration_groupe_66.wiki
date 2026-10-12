Expliquer l'hébergement de votre application. (Comment est-ce hébergé, quelles configuration, comment le mettre en place, ...)
Expliquer le déploiement de votre application.


Choix des tecnologies

avant d'aborder les tecnologies voici schéma de l'infra


ont peut constater que l'infrastructure n'esst pas une énomre infrastructure le choix délibrer de ne pas avoir fait un cluster avec plusieurs noeud est normal vu la petite taille pour l'instant de l'application et du faible trafic qu'il génère, une WAF exterieur a été envisagé mais n'est pas encore obligatoire voir util pour l'instant.

on retrouve différente couches dans ce même schéma : 
Internet : 
--> internet est ici répresenter comme le trafic exterieure le trafic venant d'internet 