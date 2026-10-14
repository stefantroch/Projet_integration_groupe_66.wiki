# 11. Hébergement et déploiement

## Hébergement

Le backend est hébergé sur le **cluster Proxmox de l'école**, dans deux VM Linux.

| VM | OS | Rôle | Ressources | Adresse |
| --- | --- | --- | --- | --- |
| VM application | **[À COMPLÉTER : Debian 12 / Ubuntu 24.04]** | Docker Compose : reverse proxy, API, web app admin, moteur, PostgreSQL | **[À COMPLÉTER : vCPU, RAM, disque]** | **[À COMPLÉTER]** |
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
