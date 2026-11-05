# 8. Architecture et schémas

## A. Schéma de fonctionnement et schéma réseau

Capturama est hébergé sur **2 machines** : une sous **Proxmox** (l'application) et une sous **Linux** (IA, supervision, sauvegardes, déploiement). Répartition proposée, à finaliser dans US45.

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

| De | Vers | Port | Pourquoi |
| --- | --- | --- | --- |
| Téléphones (Internet) | VM app | 443 (80 pour Let's Encrypt et la redirection) | App mobile → API |
| VM app | Machine Linux | 8000 | API → service IA |
| Machine Linux | VM app | 22, 443 | Déploiement, sauvegardes, sondes `/health` |
| Machine Linux | Proxmox | 8006 | Supervision de l'hyperviseur |
| Équipe (LAN ou VPN) | Les deux | 22 | Administration, SSH par clé uniquement |

Tout le reste est refusé (ufw en « deny » par défaut). PostgreSQL et le service IA ne sont jamais exposés sur Internet.

**Pourquoi cette répartition :** l'inférence (gourmande en CPU) est isolée de l'API ; la supervision tourne hors de la machine surveillée, donc elle alerte même si la machine Proxmox tombe ; les sauvegardes sont stockées sur une autre machine que les données.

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

**Comment fonctionne la reconnaissance :** un réseau de neurones convolutif **ResNet18**, pré-entraîné sur ImageNet, est affiné (transfer learning) sur nos photos iNaturalist (voir US15 et US16). Il renvoie une probabilité par espèce connue. Comme il répond toujours quelque chose, même pour une image sans animal, le back applique un **seuil de confiance** fixé à partir de l'évaluation (US20). Ce n'est pas un LLM : c'est un modèle de classification d'images.

Codes d'erreur communs : `400 IMAGE_INVALIDE`, `422 ANIMAL_NON_RECONNU`, `409 LIMITE_PHOTOS_ATTEINTE`, `503 SERVICE_INDISPONIBLE`.

## C. Base de données

Schéma cible après la migration du sprint 4. Les tables `session`, `account` et `verification` sont gérées par Better Auth.

```mermaid
erDiagram
    Utilisateur ||--o{ AnimalDebloque : debloque
    Animal ||--o{ AnimalDebloque : "est debloque par"
    AnimalDebloque ||--o{ Capture : "contient (5 max)"
    Utilisateur ||--o{ TropheeUtilisateur : obtient
    Trophee ||--o{ TropheeUtilisateur : "est obtenu par"

    Utilisateur {
      int idUtilisateur PK
      string pseudo
      string email
      boolean emailVerified
      timestamp dateCreation
    }
    Animal {
      int idAnimal PK
      int numero
      string cleModele "nom de classe du modele"
      string nom
      string nomScientifique
      string famille
      text habitat
      text alimentation
      text description
      string imageFiche
    }
    AnimalDebloque {
      int idUtilisateur PK, FK
      int idAnimal PK, FK
      timestamp dateDeblocage
    }
    Capture {
      int idCapture PK
      int idUtilisateur FK
      int idAnimal FK
      string cheminPhoto
      real score
      timestamp dateCapture
    }
    Trophee {
      int idTrophee PK
      string nom
      text description
      string conditionObtention "texte affiche"
      string typeCondition
      int seuil
      string famille
      string icone
    }
    TropheeUtilisateur {
      int idUtilisateur PK, FK
      int idTrophee PK, FK
      timestamp dateObtention
    }
```

Les photos sont stockées sur un volume Docker ; la base ne conserve que leur chemin. La suppression d'un compte supprime en cascade ses déblocages, captures, badges et fichiers (US08).

## D. API

Documentation interactive : Swagger sur `/api/docs` (hors production), générée avec `@nestjs/swagger`. Les routes `/api/auth/*` sont fournies par Better Auth.

| Méthode | Route | Rôle | US | Statut |
| --- | --- | --- | --- | --- |
| POST | `/api/auth/sign-up/email` | Inscription | US05 | ✅ |
| POST | `/api/auth/sign-in/email` · `/api/auth/sign-out` | Connexion, déconnexion | US06 | ✅ |
| POST | `/api/auth/update-user` · `/api/auth/change-password` · `/api/auth/delete-user` | Profil, suppression du compte | US08 | partiel |
| GET | `/api/animaux` | Collection (tous les animaux + `debloque`) | US22 | ✅ |
| GET | `/api/animaux/:id` | Fiche (verrouillée si non débloqué) | US26 | partiel |
| POST | `/api/captures` | Envoi d'une photo, identification, déblocage | US11, US12, US42, US13 | |
| GET | `/api/animaux/:id/captures` | Mes photos d'un animal | US23 | |
| GET | `/api/captures/:id/image` | Image d'une capture (propriétaire uniquement) | US23 | |
| DELETE | `/api/captures/:id` | Supprimer une de mes photos | US24 | |
| GET | `/api/badges` | Tous les badges + `obtenu` | US43 | ✅ |
| GET | `/api/profil` | Statistiques par famille | US33 | |
| POST · PATCH | `/api/admin/badges` | Configurer les badges (rôle admin) | US36 | |
| GET | `/api/health` | Supervision (API + base) | US39 | |
| POST | `/predict` *(service IA, interne)* | Top 3 pour une image | US19 | ✅ |
| GET | `/health` *(service IA)* | Modèle chargé ou non | US19 | ✅ |

## E. Fonctionnements intéressants

**[À COMPLÉTER au fil du projet]** : choix du seuil de confiance, règles des badges, limite des 5 photos, répartition sur 2 machines…

## F. Configuration

Fichier `.env.example` versionné ; les vrais `.env` ne le sont jamais.

| Variable | Service | Exemple |
| --- | --- | --- |
| `DATABASE_URL` | API | `postgresql://dev:***@postgres:5432/projet66` |
| `FRONTEND_ORIGINS` | API | `http://localhost:8081` |
| `RECOGNITION_URL` | API | `http://recognition:8000` (dev) · `http://<ip-linux>:8000` (prod) |
| `SEUIL_CONFIANCE` | API | fixé par US20 |
| `MODEL_PATH` | Service IA | `/models/best_model.pth` |
| `EXPO_PUBLIC_API_URL` | App mobile | `https://DOMAINE` |

## G. Documents utiles

- Cahier des charges : **[À COMPLÉTER : lien]**
- [Backlog](03-Backlog)
- Routes du backend : `backend/docs/routes.md`
