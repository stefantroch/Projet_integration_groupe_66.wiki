# 8. Architecture et schémas

## A. Fonctionnement et réseau

2 machines : **Proxmox** (l'application) et **Linux** (IA, supervision, sauvegardes, déploiement). Répartition à finaliser dans US45.

```mermaid
flowchart TB
    subgraph Téléphone
      APP[App mobile<br/>React Native + Expo]
    end
    INTERNET((Internet<br/>nom de domaine))
    subgraph M1[Machine 1 — Proxmox]
      subgraph VMAPP[VM app — Docker Compose]
        RP[Reverse proxy<br/>HTTPS :443 / :80]
        API[API NestJS<br/>Better Auth]
        DB[(PostgreSQL)]
        VOL[(Volume photos)]
      end
    end
    subgraph M2[Machine 2 — Linux]
      IA[Service IA<br/>FastAPI + ResNet18 :8000]
      SUP[Uptime Kuma]
      BAK[Sauvegardes]
      RUN[Runner GitHub Actions]
    end
    GH[GitHub] -->|jobs| RUN
    APP -->|HTTPS| INTERNET --> RP
    RP --> API
    API --> DB
    API --> VOL
    API -->|HTTP, IP de la VM app uniquement| IA
    SUP -.->|/health| API
    SUP -.->|/health| IA
    BAK -.->|pg_dump + photos via SSH| VMAPP
    RUN -.->|déploiement SSH| VMAPP
```

| De | Vers | Port | Pour |
| --- | --- | --- | --- |
| Internet | VM app | 443 (80 : Let's Encrypt, redirection) | App → API |
| VM app | Machine Linux | 8000 | API → IA |
| Machine Linux | VM app | 22, 443 | Déploiement, sauvegardes, `/health` |
| Machine Linux | Proxmox | 8006 | Supervision de l'hyperviseur |
| Équipe (LAN/VPN) | Les deux | 22 | Admin, SSH par clé uniquement |

Tout le reste est refusé (ufw *deny* par défaut). PostgreSQL et l'IA ne sont jamais exposés sur Internet.

**Pourquoi :** l'inférence (CPU) est isolée de l'API ; la supervision tourne hors de la machine surveillée ; les sauvegardes sont ailleurs que les données.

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
    A->>API: POST /api/captures (photo + session)
    API->>API: Vérifie le type et la taille
    API->>IA: POST /predict (image)
    IA-->>API: top 3 { species, score }
    alt score < SEUIL_CONFIANCE
      API-->>A: 422 ANIMAL_NON_RECONNU
    else animal pas encore débloqué
      API->>DB: AnimalDebloque + Capture + badges
      API-->>A: 201 NOUVEAU (+ badges obtenus)
    else déjà débloqué, moins de 5 photos
      API->>DB: Capture + badges
      API-->>A: 200 DEJA_DEBLOQUE
    else 5 photos atteintes
      API-->>A: 409 LIMITE_PHOTOS_ATTEINTE
    end
```

**Reconnaissance :** ResNet18 pré-entraîné sur ImageNet, affiné sur nos photos iNaturalist (US15, US16). Il renvoie une probabilité par espèce et répond toujours quelque chose, d'où le **seuil de confiance** côté back (US20). Classifieur d'images, pas un LLM.

**Erreurs :** `400 IMAGE_INVALIDE`, `422 ANIMAL_NON_RECONNU`, `409 LIMITE_PHOTOS_ATTEINTE`, `503 SERVICE_INDISPONIBLE`.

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
| POST | `/api/photos` | Envoi d'une photo (route actuelle) | US11 | ✅ |
| POST | `/api/captures` | Photo → identification → déblocage | US11, US12, US42, US13 | |
| GET | `/api/animaux/:id/captures` | Mes photos d'un animal | US23 | |
| GET | `/api/captures/:id/image` | Image (propriétaire uniquement) | US23 | |
| DELETE | `/api/captures/:id` | Supprimer une photo | US24 | |
| GET | `/api/badges` | Badges + `obtenu` | US43 | ✅ |
| GET | `/api/profil` | Stats par famille | US33 | |
| POST · PATCH | `/api/admin/badges` | Configurer les badges (admin) | US36 | |
| GET | `/api/health` | Supervision (API + base) | US39 | |
| POST | `/predict` *(IA, interne)* | Top 3 pour une image | US19 | ✅ |
| GET | `/health` *(IA)* | Modèle chargé ou non | US19 | ✅ |

## E. Fonctionnements intéressants

_À compléter : seuil de confiance, règles des badges, limite de 5 photos, répartition sur 2 machines._

## F. Configuration

`backend/.env.example` versionné, les vrais `.env` jamais.

| Variable | Service | Exemple |
| --- | --- | --- |
| `DATABASE_URL` | API | `postgresql://dev:***@postgres:5432/projet66` |
| `FRONTEND_ORIGINS` | API | `http://localhost:8081` |
| `RECOGNITION_URL` | API | `http://recognition:8000` (dev) · `http://<ip-linux>:8000` (prod) |
| `SEUIL_CONFIANCE` | API | fixé par US20 |
| `MODEL_PATH` | IA | `/models/best_model.pth` |
| `EXPO_PUBLIC_API_URL` | App | `https://DOMAINE` |

## G. Documents utiles

- Cahier des charges : _à compléter (lien)_
- [Backlog](03-Backlog)
- Routes du backend : `backend/docs/routes.md`
