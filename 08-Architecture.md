# 8. Architecture et schémas

## A. Schéma de fonctionnement et schéma réseau

```mermaid
flowchart TB
    subgraph Téléphone
      APP[App mobile<br/>React Native + Expo]
    end
    subgraph Navigateur
      ADM[Web app admin]
    end
    GH[GitHub Actions] -->|déploie via SSH| VMAPP
    subgraph Proxmox[Cluster Proxmox]
      subgraph VMAPP[VM application — Docker Compose]
        RP[Reverse proxy<br/>HTTPS :443]
        API[API NestJS]
        ADMS[Web app admin]
        MOT[Moteur d'analyse<br/>FastAPI + OpenCV]
        DB[(PostgreSQL)]
        VOL[(Volume photos)]
      end
      subgraph VMOPS[VM ops]
        SUP[Uptime Kuma]
        BAK[Sauvegardes]
      end
    end
    APP -->|HTTPS| RP
    ADM -->|HTTPS| RP
    RP --> API
    RP --> ADMS
    API --> MOT
    API --> DB
    API --> VOL
    MOT -.->|secours, si activé| GV[Google Cloud Vision]
    SUP -.->|/health| API
    BAK -.-> DB
    BAK -.-> VOL
```

Seul le reverse proxy est exposé (ports 443 et 80 pour la redirection). Le moteur d'analyse et la base de données ne sont accessibles que sur le réseau Docker interne.

## B. Structure de l'application et parcours d'une analyse

```mermaid
sequenceDiagram
    actor U as Explorateur
    participant A as App mobile
    participant API as API NestJS
    participant M as Moteur Python
    participant DB as PostgreSQL
    U->>A: Prend une photo
    A->>A: Compression (1024 px) et retrait du GPS
    A->>API: POST /api/analyses (photo + jeton)
    API->>M: POST /analyse (image)
    M->>M: Prétraitement → signature → comparaison
    M-->>API: top 3 (species_id + score)
    API->>DB: Enregistre l'analyse
    API-->>A: top 3 avec noms et illustrations
    U->>A: « C'est bien lui ! »
    A->>API: POST /api/analyses/:id/confirm
    API->>DB: Crée l'observation
    API-->>A: Nouvelle espèce !
```

**Comment fonctionne le moteur d'analyse (sans IA) :**
1. **Une seule fois**, à l'ajout de chaque photo de référence : prétraitement, puis calcul de sa **signature** (histogramme de couleurs HSV, orientation des contours, points-clés ORB), stockée en base.
2. **À chaque analyse** : même prétraitement sur la photo de l'utilisateur, calcul de sa signature, comparaison avec toutes les signatures stockées, score par espèce (somme pondérée des critères), renvoi des 3 meilleures.

## C. Base de données
```mermaid
erDiagram
    Utilisateur ||--|| MotDePasse : "a pour"
    Utilisateur ||--o{ AnimalDebloque : debloque
    Animal ||--o{ AnimalDebloque : "est debloque par"
    Animal ||--|{ PhotoReference : "a pour reference"
    Utilisateur ||--o{ TropheeUtilisateur : obtient
    Trophee ||--o{ TropheeUtilisateur : "est obtenu par"

    MotDePasse {
      int idUtilisateur PK, FK
      string mdpHash
    }
    Utilisateur {
      int idUtilisateur PK
      string pseudo
      string email
      timestamp dateCreation
      string role
      boolean actif
    }
    AnimalDebloque {
      int idUtilisateur PK, FK
      int idAnimal PK, FK
      timestamp dateDeblocage
      string photo
      real scoreSimilarite
      real latitude
      real longitude
    }
    Animal {
      int idAnimal PK
      int numero
      string nom
      string nomScientifique
      string famille
      text habitat
      text alimentation
      text description
      string statutConservation
      string imageFiche
      boolean archive
    }
    PhotoReference {
      int idPhotoReference PK
      int idAnimal FK
      string cheminPhoto
      bytea signature
    }
    Trophee {
      int idTrophe PK
      string nom
      text description
      string conditionObtention
      string icone
    }
    TropheeUtilisateur {
      int idUtilisateur PK, FK
      int idTrophe PK, FK
      timestamp dateObtention
    }
```

Les photos sont stockées sur un volume Docker ; la base ne conserve que leur chemin.

## D. API

Documentation interactive : **[À COMPLÉTER : lien Swagger, par exemple `https://DOMAINE/api/docs`]** (générée automatiquement avec `@nestjs/swagger`).

| Méthode | Route | Rôle | US |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Inscription | US05 |
| POST | `/api/auth/login` · `/api/auth/logout` | Connexion, déconnexion | US06 |
| POST | `/api/auth/forgot` · `/api/auth/reset` | Mot de passe oublié | US07 |
| GET · PATCH · DELETE | `/api/me` | Profil, suppression du compte | US08 |
| POST | `/api/analyses` | Envoi d'une photo, renvoie le top 3 | US10, US11 |
| POST | `/api/analyses/:id/confirm` | Confirmation de l'espèce | US12, US21 |
| POST | `/api/analyses/:id/external` | Analyse externe de secours | US41 |
| GET | `/api/pokedex` | Pokédex de l'utilisateur | US22 |
| GET | `/api/species/:id` | Fiche espèce | US26 |
| GET | `/api/species/:id/observations` | Mes observations d'une espèce | US23 |
| DELETE | `/api/observations/:id` | Supprimer une observation | US24 |
| GET · POST · PATCH | `/api/admin/species` | Gestion des fiches | US30 |
| POST · DELETE | `/api/admin/species/:id/reference-photos` | Photos de référence | US31 |
| GET · PATCH · DELETE | `/api/admin/users` | Gestion des comptes | US32 |
| POST | `/analyse` *(moteur, interne)* | Top 3 pour une image | US19 |
| GET | `/health` *(chaque service)* | Supervision | US39 |

## E. Fonctionnements intéressants

**[À COMPLÉTER au fil du projet]** : réglage des poids du moteur, gestion des photos HEIC, attribution des badges…

## F. Configuration

Fichier `.env.example` versionné ; les vrais `.env` ne le sont jamais.

| Variable | Service | Exemple |
| --- | --- | --- |
| `DATABASE_URL` | API | `postgresql://animaldex:***@db:5432/animaldex` |
| `JWT_SECRET` | API | *(secret)* |
| `MOTEUR_URL` | API | `http://moteur:8000` |
| `SIMILARITY_THRESHOLD` | Moteur | `40` |
| `EXTERNAL_ANALYSIS_ENABLED` | Moteur | `false` |
| `GOOGLE_VISION_API_KEY` | Moteur | *(secret)* |
| `EXPO_PUBLIC_API_URL` | App mobile | `https://DOMAINE/api` |

## G. Documents utiles

- Cahier des charges : **[À COMPLÉTER : lien]**
- [Backlog](03-Backlog)
