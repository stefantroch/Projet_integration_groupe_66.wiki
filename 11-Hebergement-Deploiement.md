# 11. Hébergement et déploiement

## Hébergement

| | |
| --- | --- |
| Machines | Proxmox, une VM par service : schéma, adresses et flux dans [8. Architecture](08-Architecture#a-fonctionnement-et-réseau) |
| Domaine | `capturama.gregly.ovh` (zone OVH) |
| Certificat | Let's Encrypt via Traefik, challenge DNS OVH, renouvellement automatique |
| Accès admin | Tailscale → VM Management → SSH par clé vers les VM. Console Proxmox en secours |
| App mobile | Pas de store : Expo. Version web servie par la VM Front |

**Mise en place d'une VM :**
1. Ubuntu Server (Alpine pour la DB), IP fixe dans son VLAN, DNS = son pare-feu.
2. Clé de la Management, puis `sshd_config.d/00-durcissement.conf` : port 1234, clé uniquement, root interdit, `AllowUsers` limité à la Management.
3. IP ajoutée à l'alias `SSHCIBLES` sur FW2.
4. Docker (`docker.io`, `docker-compose-v2`), utilisateur `deploy`, dossier `/opt/capturama/`.
5. Script `/usr/local/bin/deploy-capturama` + clé de déploiement limitée à ce script (`command=…,restrict`).

## Défense en couches

| Couche | Rôle |
| --- | --- |
| FW1 (pfSense) | Seuls 80 et 443 entrent, redirigés vers Traefik |
| FW2 (pfSense) | Sépare DMZ, API, DB et MGMT, n'autorise que les flux de la [matrice](08-Architecture#a-fonctionnement-et-réseau) |
| Pare-feu Proxmox | Filtre dans un même VLAN (backend ↔ IA) |
| SSH | Clé uniquement, port 1234, depuis la Management seulement |
| Traefik | Seule entrée web, HTTPS, en-têtes de sécurité, limite de débit sur `/api` et l'auth |
| PostgreSQL | `pg_hba` : seul le backend, mot de passe SCRAM |

**Limites assumées :**
- Pas de haute disponibilité : une VM en panne = service coupé (alerte Uptime Kuma).
- Pas de WAF.
- Sauvegardes encore stockées sur la VM DB (US40).

## Déploiement (US38)

```mermaid
flowchart LR
    A[Merge sur main] --> B[Tests CI]
    B --> C[Build : 3 images<br/>GHCR, tag = SHA]
    C --> D[VM Management<br/>vérifie toutes les 5 min]
    D -->|SSH, clé limitée| E[Backend :<br/>pg_dump, migrations, seed]
    E --> F[Front]
    F --> G[IA]
```

Sur chaque VM : pull, démarrage, contrôle de santé, sinon retour automatique à la version précédente.

| VM | Contrôle de santé |
| --- | --- |
| Backend | `GET /` → 200 |
| Front | `GET /` → 200 |
| IA | `GET /health` → 200 (modèle chargé) |

**Pourquoi la Management tire au lieu que GitHub pousse :** dépôt public, donc pas de runner chez nous. Aucune clé SSH ni secret de l'infra chez GitHub, aucun port ouvert depuis Internet.

| Action | Commande (sur la Management) |
| --- | --- |
| Voir les déploiements | `journalctl -u deploy-prod -n 30` |
| Revenir à une version | `sudo -u management /usr/local/bin/deploy-prod.sh <sha>` |
| Geler les déploiements | `sudo systemctl stop deploy-prod.timer` |

Premier déploiement complet : 08/12/2026 (commit `6feed71`).

**Modèle IA :** `best_model.pth` n'est ni dans Git ni dans l'image. Copié à la main dans `/opt/capturama/models/` sur la VM IA.

**Serveur de dev :** `deploy/deploy-dev.sh` déploie le dernier commit de `dev` validé par la CI ([Infrastructure de développement](Infrastructure-de-développement)).

## Supervision (US39)

Vue d'ensemble des flux de gestion : [schéma 4](08-Architecture#schémas-détaillés).

Uptime Kuma sur la VM Management (port 3001 en local, accès par tunnel SSH). Alerte Discord après 3 échecs (environ 3 min).

| Sonde | Cible |
| --- | --- |
| Site public | `https://capturama.gregly.ovh/` + expiration du certificat |
| API publique | `https://capturama.gregly.ovh/api/auth/get-session` |
| Backend | `http://10.0.20.2:3000/` |
| IA | `http://10.0.20.3:8000/health` (`model_loaded = true`) |
| PostgreSQL | TCP `10.0.30.2:5432` |
| Front | `http://10.0.10.3/` |

## Sauvegardes (US40, en cours)

| Quoi | Quand | Où | Rétention |
| --- | --- | --- | --- |
| `pg_dump` de la base | Chaque nuit (2 h) | VM DB, `/var/backups/pg/` | 14 jours |
| `pg_dump` de la base | Avant chaque déploiement du backend | VM Backend, `/opt/capturama/backups/` | 14 jours |

Restauration : `sudo -u postgres pg_restore -c -d capturama <fichier>.dump` (VM DB).

**Pas encore fait :** copie des sauvegardes hors de la VM, sauvegarde du volume photos, snapshots `vzdump`, test de restauration complet.
