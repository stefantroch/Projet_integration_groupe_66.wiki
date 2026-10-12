Expliquer l'hébergement de votre application. (Comment est-ce hébergé, quelles configuration, comment le mettre en place, ...)
Expliquer le déploiement de votre application.


Choix des tecnologies

avant d'aborder les tecnologies voici schéma de l'infra


ont peut constater que l'infrastructure n'esst pas une énomre infrastructure le choix délibrer de ne pas avoir fait un cluster avec plusieurs noeud est normal vu la petite taille pour l'instant de l'application et du faible trafic qu'il génère, une WAF exterieur a été envisagé mais n'est pas encore obligatoire voir util pour l'instant.

on retrouve différente couches dans ce même schéma : 
Internet : 
--> internet est ici répresenter comme le trafic exterieure le trafic venant d'internet dans un premier temps ce trafic est filter par Proxmox qui a des par feu par défaut (pve-firewall)

proxmox : 
--> une fois le trafic filter par les pve, celui passera par un WAF afin de verifier les requètes HTTPS et leur contenu on pourrait aisni prévenir les attaques par injection SQL ou XSS le scanner bots ect...

VM : 
--> une fois ce trafic filter par les pve et le WAF, il communique avec la VM, il passera là par un fireWall UFW et un revers proxy le revers proxy aura une couche sécurité supplémentaire grâce a un deuxème WAF local. 

sachez que dans la vm même les app et la base de donnée seront sur des reseau docker dans  la base de donnée uniquement joignable par les api, api qui elle passent forcément par le revers proxy