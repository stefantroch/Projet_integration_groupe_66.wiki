# 11. Hébergement et déploiement

## Hébergement

Le backend est hébergé sur le **cluster Proxmox de l'école**, dans deux VM Linux.

| VM | OS | Rôle | Ressources | Adresse |
| --- | --- | --- | --- | --- |
| VM application | **[À COMPLÉTER : Debian 12 / Ubuntu 24.04]** | Docker Compose : reverse proxy, API, PostgreSQL (le service IA tourne sur la machine Linux) | **[À COMPLÉTER : vCPU, RAM, disque]** | **[À COMPLÉTER]** |
| VM ops | **[À COMPLÉTER]** | Uptime Kuma, sauvegardes, runner GitHub si nécessaire | | |

**Mise en place d'une VM (résumé) :**
1. Créer la VM depuis le template Proxmox **[À COMPLÉTER : nom du template]**.
2. Créer un utilisateur non-root et désactiver la connexion SSH par mot de passe.
3. Activer le pare-feu : `ufw allow 22/tcp && ufw allow 80/tcp && ufw allow 443/tcp && ufw enable`.
4. Installer Docker et Docker Compose.
5. Cloner le dossier `infra/`, créer le fichier `.env`, puis lancer `docker compose up -d`.

**Nom de domaine et certificat :** **[À COMPLÉTER]**

L'**app mobile** n'est pas hébergée : elle est distribuée via Expo (Expo Go ou build de développement) pour la démonstration, sans publication sur les stores.

## Déploiement

```mermaid
flowchart LR
    A[Merge sur main] --> B[GitHub Actions :<br/>lint + tests]
    B --> C[Build des images Docker]
    C --> D[Publication sur GHCR<br/>tag = SHA du commit]
    D --> E[SSH sur la VM application]
    E --> F[docker compose pull<br/>docker compose up -d]
    F --> G[Vérification /health]
```

**Retour arrière :** redéployer l'image du commit précédent en modifiant le tag dans `.env`, puis `docker compose up -d`.

**[À COMPLÉTER : captures d'un déploiement réussi, durée moyenne]**


# Choix des technologies

Avant d'aborder les technologies retenues, voici le schéma de l'infrastructure.


## Une infrastructure volontairement compacte

L'infrastructure n'est pas de grande taille, et c'est un choix délibéré. Nous n'avons pas mis en place de cluster à plusieurs nœuds : au vu de la taille actuelle de l'application et du faible trafic qu'elle génère, ce serait superflu. Un seul serveur limite la complexité, le coût et la maintenance, tout en laissant la possibilité de faire évoluer l'architecture si la charge augmente.

Un WAF externe a également été envisagé. Il n'est pas obligatoire, ni même utile à ce stade, et pourra être ajouté plus tard sans modifier le reste de l'architecture. Tel que l'infrastructure est conçue aujourd'hui, la protection repose sur le pare-feu de Proxmox, sur UFW, sur le reverse proxy et sur un WAF local.

## Les couches de l'infrastructure

Le schéma met en évidence plusieurs couches successives. Chacune filtre le trafic indépendamment des autres : si l'une est contournée ou mal configurée, les suivantes limitent l'impact.

### Internet

Internet représente le trafic extérieur à l'infrastructure, c'est-à-dire l'ensemble des requêtes envoyées par les utilisateurs, mais aussi par des robots et des attaquants potentiels. Ce trafic est considéré comme non fiable : il ne doit jamais atteindre directement les applications.

### Proxmox

Le trafic entrant est d'abord filtré par le pare-feu intégré de Proxmox (`pve-firewall`). Ce pare-feu s'exécute au niveau de l'hyperviseur, donc en dehors de la machine virtuelle : ses règles ne peuvent pas être modifiées depuis la VM, même si celle-ci est compromise. Il filtre les flux entrants et sortants selon les ports et les adresses IP, et ne laisse passer vers la VM que le trafic web légitime.

Ce filtrage ne regarde que le niveau réseau (ports et adresses IP) et pas le contenu des requêtes. Il reste donc nécessaire d'inspecter ce contenu dans une couche supérieure, ce qui est le rôle du WAF.

### Machine virtuelle

Une fois filtré par le pare-feu Proxmox, le trafic arrive dans la machine virtuelle et traverse trois éléments successifs :

1. **UFW**, un second pare-feu réseau, interne à la VM, qui n'ouvre que les ports strictement nécessaires.
2. **Le reverse proxy**, seul point d'entrée vers les applications. Il termine le chiffrement HTTPS et achemine chaque requête vers le bon service.
3. **Un WAF local**, intégré au reverse proxy. Il analyse le contenu des requêtes HTTP après le déchiffrement HTTPS, ce qui lui permet de détecter et de bloquer les injections SQL, les attaques XSS, les scans de robots à la recherche de failles, etc.

Le WAF doit se placer au niveau du reverse proxy car c'est à cet endroit seulement que les requêtes sont lisibles en clair.

### Réseaux Docker

Dans la machine virtuelle, les applications et la base de données s'exécutent dans des conteneurs Docker répartis sur des réseaux distincts :

- **Le reverse proxy** est le seul composant exposé vers l'extérieur.
- **Les API** ne sont joignables que par l'intermédiaire du reverse proxy.
- **La base de données** n'est joignable que par les API. Elle n'est accessible ni depuis le reverse proxy, ni depuis internet.

Les requêtes d'un utilisateur ne parviennent donc à la base de données qu'en passant dans l'ordre par le pare-feu Proxmox, UFW, le reverse proxy avec son WAF, puis une API.

## Limites assumées

- L'isolation entre le reverse proxy, les API et la base de données repose sur les réseaux Docker au sein d'une même machine virtuelle. Elle est moins forte qu'une séparation en machines virtuelles distinctes, qui pourra être envisagée si le projet grandit.
- Avec un seul serveur, il n'y a pas de haute disponibilité : ce risque est compensé par des sauvegardes régulières et des snapshots de la VM.
- Un WAF protège contre les attaques connues, mais ne remplace ni la sécurisation du code ni la mise à jour régulière des composants.