# 8. Architecture et schémas

## A. Fonctionnement et réseau

Proxmox, une VM par service, 2 pare-feu pfSense, 4 réseaux.

```mermaid
flowchart TB
    APP[App mobile / navigateur] -->|HTTPS| FW1[FW1 pfSense]
    subgraph DMZ[DMZ]
      TR[Traefik<br/>reverse proxy HTTPS]
      FR[Front<br/>nginx]
    end
    FW1 -->|80, 443| TR
    TR --> FR
    TR -->|/api| FW2[FW2 pfSense]
    subgraph API[VLAN API]
      BE[Backend<br/>NestJS :3000]
      IA[IA<br/>FastAPI + ResNet18 :8000]
    end
    subgraph DBN[VLAN DB]
      DB[(PostgreSQL 18)]
    end
    subgraph MG[VLAN MGMT]
      M[Management<br/>déploiement, Uptime Kuma]
    end
    FW2 --> BE
    BE --> IA
    BE -->|5432| DB
    EQ((Équipe)) -.->|Tailscale| M
    M -.->|SSH 1234| TR & FR & BE & IA & DB
```

| Réseau | Plage | Passerelle | VM |
| --- | --- | --- | --- |
| DMZ | `10.0.10.0/29` | `10.0.10.1` (FW1) | Traefik `.2`, Front `.3`, FW2 `.4` |
| API (VLAN 20) | `10.0.20.0/29` | `10.0.20.1` (FW2) | Backend `.2`, IA `.3` |
| DB (VLAN 30) | `10.0.30.x` | `10.0.30.1` (FW2) | PostgreSQL `.2` |
| MGMT (VLAN 40) | `10.0.40.0/29` | `10.0.40.1` (FW2) | Management `.3` |

| VM | OS | Service | Port |
| --- | --- | --- | --- |
| Traefik | Ubuntu | Traefik (Docker) | 80, 443 · dashboard 8443 (MGMT) |
| Front | Ubuntu | `capturama-frontend` (nginx) | 80 |
| Backend | Ubuntu | `capturama-backend` (NestJS) | 3000 |
| IA | Ubuntu | `capturama-recognition` (FastAPI) | 8000 |
| DB | Alpine | PostgreSQL 18 (sans Docker) | 5432 |
| Management | Ubuntu | `deploy-prod.sh` (timer), Uptime Kuma | 3001 (local) |

Toutes les VM : SSH sur le port 1234, depuis la Management uniquement.

| De | Vers | Port | Pour | Filtré par |
| --- | --- | --- | --- | --- |
| Internet | Traefik | 80, 443 | App | FW1 (NAT) |
| Traefik | Front | 80 | Pages web | DMZ |
| Traefik | Backend | 3000 | `/api` | FW2 |
| Backend | IA | 8000 | Reconnaissance | Pare-feu Proxmox |
| Backend | DB | 5432 | Données | FW2 + `pg_hba` |
| Management | Toutes les VM | 1234 | SSH, déploiement | FW2 + `AllowUsers` |
| Management | Backend, IA, DB, Front | 3000, 8000, 5432, 80 | Supervision | FW2 |
| Backend, IA, Front | Internet | 443 | Images GHCR | FW2 / FW1 |

Tout le reste est refusé. La DB et l'IA ne sont jamais exposées sur Internet.

### Schémas détaillés

**Schéma 3 — Flux de l'application.** La flèche part de celui qui ouvre la connexion (1–10 = matrice des flux applicatifs).

<img src="images/schema-3-flux-application.webp" width="900" alt="Schéma 3 : flux de l'application">

**Schéma 4 — Administration et supervision.** Sondes Uptime Kuma, déploiement et alertes Discord depuis la VM Management, accès distant par Tailscale (11–18 = matrice de gestion).

<img src="images/schema-4-administration-supervision.webp" width="900" alt="Schéma 4 : administration et supervision">

**Pourquoi :** une VM compromise ne donne pas accès aux autres (pare-feu entre chaque réseau), l'inférence (CPU) ne ralentit pas l'API, la supervision tourne hors des VM surveillées.

## B. Parcours d'une capture

```mermaid
sequenceDiagram
    actor U as Explorateur
    participant A as App mobile
    participant API as API NestJS
    participant IA as Service IA (FastAPI)
    participant DB as PostgreSQL
    U->>A: Prend ou importe une photo
    A->>A: Redimensionne (1024 px) et réencode en JPEG (retire le GPS)
    A->>API: POST /api/photos (photo + session)
    API->>API: Vérifie le type et la taille
    API->>IA: POST /predict (image)
    IA-->>API: top 3 { species, score }
    alt score < RECOGNITION_MIN_SCORE
      API-->>A: statut incertain
    else espèce absente de la base
      API-->>A: statut inconnu
    else reconnu
      API->>DB: AnimalDebloque (si nouveau) + Capture
      API-->>A: statut reconnu + nouveauDeblocage
    end
```

**Reconnaissance :** ResNet18 pré-entraîné sur ImageNet, affiné sur nos photos iNaturalist (US15, US16). Il renvoie une probabilité par espèce et répond toujours quelque chose, d'où le **seuil de confiance** côté back (US20). Classifieur d'images, pas un LLM.

**Erreurs :** `400` fichier refusé, `503` IA indisponible, `504` IA trop lente. Aucune photo enregistrée en cas d'échec. Limite de 5 photos par animal (US42) : au-delà, la photo n'est pas gardée.

## C. Base de données

Schéma : [2. Projet — D. DB](02-Projet#d-db). Photos des utilisateurs sur un volume Docker (`PHOTO_UPLOAD_DIR`), la base ne garde que le nom du fichier. Illustrations de l'app dans la table `Image` ou sur Cloudinary. La suppression d'un profil par l'admin efface tout dans une transaction : captures (et leurs fichiers), trophées, déblocages, sessions et compte. La suppression par l'utilisateur lui-même (US08) n'est pas encore disponible.

## D. API

Swagger sur `/api/docs` (hors production). Routes `/api/auth/*` fournies par Better Auth.

| Méthode | Route | Rôle | US | Statut |
| --- | --- | --- | --- | --- |
| POST | `/api/auth/sign-up/email` | Inscription | US05 | ✅ |
| POST | `/api/auth/sign-in/email` · `/api/auth/sign-out` | Connexion, déconnexion | US06 | ✅ |
| POST | `/api/auth/update-user` · `/change-password` · `/delete-user` | Profil, suppression | US08 | partiel |
| GET | `/api/animaux` | Collection (+ `debloque`) | US22 | ✅ |
| GET | `/api/animaux/:id` | Fiche (verrouillée si non débloqué) | US26 | ✅ |
| POST | `/api/photos` | Photo → identification → déblocage | US11, US12, US13 | ✅ |
| GET | `/api/images/:cle` | Illustration de l'app (public, cache 1 jour) | — | ✅ |
| GET | `/api/badges` · `/api/badges/:id` | Badges + `obtenu` | US43 | ✅ |
| GET | `/api/badges/progression` | Animaux débloqués / total | US43 | ✅ |
| GET · DELETE | `/api/animaux/:id/captures` · `/api/captures/:id` | Voir, supprimer mes photos | US23, US24 | non fait |
| GET | `/api/profil` | Stats par famille | US33 | non fait |
| GET · DELETE | `/api/admin/utilisateurs` · `/:id` | Lister, supprimer un profil (e-mail dans `ADMIN_EMAILS`) | US29, US32 | ✅ |
| POST | `/api/admin/debloquer-tout` | Tout débloquer pour l'admin (démo) | — | ✅ |
| GET | `/` | Contrôle de santé, sans session | US39 | ✅ |
| POST | `/predict` *(IA, interne)* | Top 3 pour une image | US19 | ✅ |
| GET | `/health` *(IA)* | Modèle chargé ou non | US19 | ✅ |

## E. Fonctionnements intéressants

| Mécanisme | Comment |
| --- | --- |
| Seuil de confiance | Le modèle répond toujours. Sous `RECOGNITION_MIN_SCORE` (0,6), l'API répond « incertain » et ne garde rien |
| Clé partagée IA ↔ base | Le nom de classe du modèle (`panthera_leo`…) est stocké dans `Animal.cleModele` (US14, US28) |
| Déblocage sans doublon | `ON CONFLICT` sur `AnimalDebloque` et `TropheeUtilisateur` : deux envois simultanés ne débloquent qu'une fois |
| Badges | Définis dans `backend/src/badges/trophees.ts` : 1, 2, 3 puis les 5 animaux débloqués ; le premier est donné dans la transaction de capture |
| Limite de 5 photos | Vérifiée avant l'écriture du fichier ; au-delà, la photo n'est pas gardée |
| Fichier sûr | Nom généré par le serveur, écriture exclusive (`wx`), fichier effacé si la transaction échoue |
| Admin sans migration | Rôle donné par la liste `ADMIN_EMAILS` ; l'app n'affiche le bouton Administration que si l'API répond 200 |
| Une VM par service | L'inférence (CPU) ne ralentit pas l'API ; une VM compromise n'ouvre pas les autres |

## F. Configuration

`backend/.env.example` versionné, les vrais `.env` jamais. En prod : `/opt/capturama/backend.env` sur la VM Backend (droits 600).

| Variable | Service | Exemple |
| --- | --- | --- |
| `DATABASE_URL` | API | `postgresql://dev:***@postgres:5432/projet66` |
| `FRONTEND_ORIGINS` | API | `http://localhost:8081` |
| `BETTER_AUTH_SECRET` · `BETTER_AUTH_URL` | API | secret aléatoire · `https://capturama.gregly.ovh` |
| `RECOGNITION_URL` | API | `http://recognition:8000` (dev) · `http://10.0.20.3:8000` (prod) |
| `RECOGNITION_MIN_SCORE` | API | `0.6` (défaut) |
| `PHOTO_UPLOAD_DIR` | API | `/app/uploads/photos` (volume) |
| `MODEL_PATH` | IA | `/models/best_model.pth` |
| `EXPO_PUBLIC_API_URL` | App | `https://capturama.gregly.ovh` |

## G. Documents utiles

- [Backlog](03-Backlog)
- Routes du backend : `backend/docs/routes.md`
