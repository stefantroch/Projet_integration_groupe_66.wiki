# 2. Projet

## A. Description

App mobile (Android, iOS) pour identifier un animal sur photo et collectionner les animaux découverts.

**Parcours :**
1. Photo prise ou importée depuis la galerie.
2. L'API l'envoie à notre modèle (ResNet18 entraîné par l'équipe sur des photos iNaturalist).
3. Score sous le seuil de confiance → conseils pour reprendre la photo.
4. Nouvel animal → débloqué automatiquement (trophée à la première capture). Déjà débloqué → la photo s'ajoute (5 max par animal).
5. Fiche éducative (famille, habitat, alimentation, description), habitats, badges et quiz.
6. Suite possible : zoos partenaires, missions hebdomadaires.

Backend (API NestJS, service IA Python, PostgreSQL) sur Proxmox, une VM par service. Espace administrateur intégré à l'app (bonus livré).

### Écrans

Maquettes Figma au début du projet ; captures des écrans finaux : [20. Vidéos et screenshots](20-Video-screenshots#c-screenshots).

| Écran | Contenu |
| --- | --- |
| Accueil | Tuiles Ma collection, Capturer, Habitat, Succès, Quiz ; bouton Profil |
| Capture | Prendre une photo ou importer une image, aperçu, « Reconnaître » |
| Résultat | « Nouvel animal ! » (avec trophée), « Déjà dans ta collection », limite de 5 photos atteinte |
| Échec | « Photo trop incertaine », reprendre une photo plus nette |
| Collection | Grille numérotée, débloqués en couleur, compteur « x / 5 » |
| Fiche animal | Photo, nom, famille, habitat, alimentation, description |
| Habitats | Savane, forêt tropicale… avec la progression de chaque habitat |
| Succès | Progression et badges obtenus ou à débloquer |
| Quiz | Questions sur les animaux, explication, lecture audio, mode daltonien |
| Profil | Pseudo, mot de passe, accessibilité, Administration (admin), déconnexion |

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


## C. Contraintes

| Type | Contrainte |
| --- | --- |
| Technique | Modèle entraîné et hébergé par l'équipe, backend Docker |
| Hébergement | Proxmox administré par l'équipe, une VM par service, HTTPS avec nom de domaine |
| Plateformes | Android 10+, iOS 16+ et web, pas de publication sur les stores |
| Temps | 6 étudiants, présentation le 15 décembre 2026 |
| Budget | Nul : outils gratuits, pas d'API d'IA payante |
| Utilisateur | Identification en 3 actions max, résultat en moins de 5 s |
| Légale | GDPR : photos traitées sur nos serveurs, suppression du compte |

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
        text cheminPhoto "nom du fichier sur le volume photos"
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
    Image {
        int idImage PK
        text cle UK "ex. animal-lion"
        text typeMime
        bytes contenu
    }
```

`Image` contient les illustrations de l'app (fiches, accueil, habitats), servies par `GET /api/images/:cle`. Elle n'est liée à aucune autre table.
