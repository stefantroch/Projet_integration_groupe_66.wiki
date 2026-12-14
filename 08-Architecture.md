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

Schéma : [2. Projet — D. DB](02-Projet#d-db). Photos sur un volume Docker, la base ne garde que leur chemin. US08 : supprimer un compte doit effacer déblocages, captures, badges et fichiers (en base aujourd'hui, la cascade ne couvre que sessions, comptes et captures).

## D. API

Swagger sur `/api/docs` (hors production). Routes `/api/auth/*` fournies par Better Auth.

| Méthode | Route | Rôle | US | Statut |
| --- | --- | --- | --- | --- |
| POST | `/api/auth/sign-up/email` | Inscription | US05 | ✅ |
| POST | `/api/auth/sign-in/email` · `/api/auth/sign-out` | Connexion, déconnexion | US06 | ✅ |
| POST | `/api/auth/update-user` · `/change-password` · `/delete-user` | Profil, suppression | US08 | partiel |
| GET | `/api/animaux` | Collection (+ `debloque`) | US22 | ✅ |
| GET | `/api/animaux/:id` | Fiche (verrouillée si non débloqué) | US26 | partiel |
| POST | `/api/photos` | Photo → identification → déblocage | US11, US12, US13 | ✅ |
| GET | `/api/animaux/:id/captures` | Mes photos d'un animal | US23 | |
| GET | `/api/captures/:id/image` | Image (propriétaire uniquement) | US23 | |
| DELETE | `/api/captures/:id` | Supprimer une photo | US24 | |
| GET | `/api/badges` | Badges + `obtenu` | US43 | ✅ |
| GET | `/api/profil` | Stats par famille | US33 | |
| POST · PATCH | `/api/admin/badges` | Configurer les badges (admin) | US36 | |
| GET · DELETE | `/api/admin/utilisateurs` · `/:id` | Lister, supprimer un profil (e-mail dans `ADMIN_EMAILS`) | US29, US32 | ✅ |
| POST | `/api/admin/debloquer-tout` | Tout débloquer pour l'admin (démo) | — | ✅ |
| GET | `/` | Contrôle de santé, sans session | US39 | ✅ |
| POST | `/predict` *(IA, interne)* | Top 3 pour une image | US19 | ✅ |
| GET | `/health` *(IA)* | Modèle chargé ou non | US19 | ✅ |

## E. Fonctionnements intéressants

_À compléter : seuil de confiance, règles des badges, limite de 5 photos, répartition sur 2 machines._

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

- Cahier des charges : _à compléter (lien)_
- [Backlog](03-Backlog)
- Routes du backend : `backend/docs/routes.md`
