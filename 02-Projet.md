# 2. Projet

## A. Description

App mobile (Android, iOS) pour identifier un animal sur photo et collectionner les animaux découverts.

**Parcours :**
1. Photo prise ou importée depuis la galerie.
2. L'API l'envoie à notre modèle (ResNet18 entraîné par l'équipe sur des photos iNaturalist).
3. Score sous le seuil de confiance → conseils pour reprendre la photo.
4. Nouvel animal → débloqué automatiquement. Déjà débloqué → la photo s'ajoute (5 max, suppression possible).
5. Fiche éducative (habitat, alimentation, description) et badges.
6. Suite possible : zoos partenaires, missions hebdomadaires.

Backend (API NestJS, service IA Python, PostgreSQL) en conteneurs Docker sur 2 machines (Proxmox et Linux). Web app admin en bonus.

### Maquettes

_À compléter : maquettes Figma._

| Écran | Contenu |
| --- | --- |
| Accueil | Tuiles Ma collection, Capturer, Profil, Succès |
| Résultat | « Nouvel animal ! », « Déjà dans ta collection (x/5) » ou limite atteinte, badges gagnés |
| Échec | Cause, conseils de prise de vue, « Réessayer » |
| Collection | Grille numérotée, débloqués en couleur, autres en silhouette, compteur |
| Fiche animal | Image, noms, famille, habitat, alimentation, description, mes photos (x/5) |
| Profil | Pseudo, progression par famille, déconnexion, suppression du compte |
| Succès | Badges obtenus et à gagner |

```mermaid
flowchart LR
    A[Accueil] --> B{Photo}
    B -->|Caméra| C[Aperçu]
    B -->|Galerie| C
    C --> D[Analyse IA]
    D -->|Nouvel animal| E[Nouvel animal !]
    D -->|Déjà débloqué| F[Déjà dans ta collection]
    D -->|Non reconnu| G[Écran d'échec]
    G -->|Réessayer| A
    E --> H[Fiche animal]
    F --> H
    H --> I[Collection]
```

## B. Objectif et valeur ajoutée

**Objectif :** donner envie d'observer la nature : chaque animal croisé devient une découverte à collectionner et une occasion d'apprendre.

| | Google Lens | iNaturalist / Seek | **Capturama** |
| --- | --- | --- | --- |
| Usage | Recherche visuelle générale | Science participative | **Collection ludique + apprentissage** |
| Collection, progression | Non | Oui (Seek) | **Oui : collection, badges** |
| Fiches grand public | Non | Partiel | **Oui** |
| Identification | IA Google | IA | **Modèle entraîné et hébergé par l'équipe** |
| Données envoyées à un tiers | Oui | Oui | **Non** |

_À compléter : sourcer ce tableau._

## C. Contraintes

| Type | Contrainte |
| --- | --- |
| Technique | Modèle entraîné et hébergé par l'équipe, backend Docker |
| Hébergement | 2 machines administrées par l'équipe (Proxmox, Linux), HTTPS avec nom de domaine |
| Plateformes | Android 10+, iOS 16+, pas de publication sur les stores |
| Temps | 6 étudiants, présentation le 15 décembre 2026 |
| Budget | Nul : outils gratuits, pas d'API d'IA payante |
| Utilisateur | Identification en 3 actions max, résultat en moins de 5 s |
| Légale | GDPR : photos traitées sur nos serveurs, suppression à la demande |

## D. DB

```mermaid
erDiagram
    Utilisateur ||--o{ session : "se connecte"
    Utilisateur ||--o{ account : "a un mot de passe"
    Utilisateur ||--o{ AnimalDebloque : "débloque"
    Animal      ||--o{ AnimalDebloque : "est débloqué"
    Utilisateur ||--o{ Capture : "prend (5 max par animal)"
    Animal      ||--o{ Capture : "apparaît sur"
    Utilisateur ||--o{ TropheeUtilisateur : "obtient"
    Trophee     ||--o{ TropheeUtilisateur : "est obtenu"

    Utilisateur {
        int id PK
        text pseudo UK
        text email UK
        boolean emailVerified
        text image "facultatif"
        timestamptz dateCreation
        timestamptz dateModification
    }
    session {
        int id PK
        int userId FK "cascade"
        text token UK
        timestamptz expiresAt
        text ipAddress "facultatif"
        text userAgent "facultatif"
    }
    account {
        int id PK
        int userId FK "cascade"
        text providerId
        text accountId
        text password "hash, facultatif"
    }
    verification {
        int id PK
        text identifier
        text value
        timestamptz expiresAt
    }
    Animal {
        int idAnimal PK
        int numero UK
        text cleModele UK "nom de classe renvoyé par l'IA"
        text nom
        text nomScientifique
        text famille
        text habitat
        text alimentation
        text description
        text imageFiche
    }
    AnimalDebloque {
        int idUtilisateur PK,FK
        int idAnimal PK,FK
        timestamptz dateDeblocage
    }
    Capture {
        int idCapture PK
        int idUtilisateur FK "cascade"
        int idAnimal FK
        text cheminPhoto "chemin du fichier sur le disque"
        float8 score "confiance de l'IA, 0 à 1"
        timestamptz dateCapture
    }
    Trophee {
        int idTrophee PK
        text nom
        text description
        text conditionObtention
        text icone
    }
    TropheeUtilisateur {
        int idUtilisateur PK,FK
        int idTrophee PK,FK
        timestamptz dateObtention
    }
```
