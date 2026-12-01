# 11. Hébergement et déploiement

## Hébergement

Backend sur 2 machines (schéma : [8. Architecture](08-Architecture)).

| Machine | OS | Rôle | Ressources | Adresse |
| --- | --- | --- | --- | --- |
| 1 — Proxmox, VM app | _À compléter_ | Docker Compose : reverse proxy, API, PostgreSQL | _À compléter_ | _À compléter_ |
| 2 — Linux | _À compléter_ | Service IA, Uptime Kuma, sauvegardes, runner GitHub | | |

**Mise en place d'une VM :**
1. Créer la VM depuis le template Proxmox _(nom à compléter)_.
2. Utilisateur non-root, SSH par mot de passe désactivé.
3. `ufw allow 22/tcp && ufw allow 80/tcp && ufw allow 443/tcp && ufw enable`
4. Installer Docker et Docker Compose.
5. Cloner, créer le `.env`, `docker compose up -d`.

**Domaine et certificat :** _à compléter._

**App mobile :** pas hébergée, distribuée via Expo (Expo Go ou build de dev), pas de store.

## Défense en couches

Chaque couche filtre seule : si l'une cède, les suivantes limitent l'impact.

| Couche | Rôle |
| --- | --- |
| Internet | Trafic non fiable (utilisateurs, robots, attaquants), jamais directement vers les applis |
| Pare-feu Proxmox (`pve-firewall`) | Filtre ports et IP au niveau de l'hyperviseur, non modifiable depuis la VM même compromise |
| UFW (dans la VM) | N'ouvre que les ports nécessaires |
| Reverse proxy | Seule entrée vers les applis, termine le HTTPS, route vers le bon service |
| WAF local (dans le reverse proxy) | Lit les requêtes en clair après HTTPS, bloque injections SQL, XSS, scans |
| Réseaux Docker | Seul le proxy est exposé ; les API ne sont joignables que via le proxy ; la base que via les API |

**Choix :** pas de cluster multi-nœuds ni de WAF externe : inutile vu le trafic, ajoutables plus tard sans changer l'architecture.

**Limites assumées :**
- Isolation proxy / API / base par réseaux Docker dans une même VM : plus faible que des VM séparées.
- Pas de haute disponibilité : compensé par sauvegardes et snapshots.
- Un WAF ne remplace ni un code sûr ni les mises à jour.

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

**Retour arrière :** remettre le tag du commit précédent dans `.env`, puis `docker compose up -d`.

**Serveur de dev (en place) :** `deploy/deploy-dev.sh` déploie le dernier commit de `dev` validé par la CI : `pg_dump`, migrations, recréation des conteneurs, contrôle de santé.

_À compléter : captures d'un déploiement réussi, durée moyenne._
