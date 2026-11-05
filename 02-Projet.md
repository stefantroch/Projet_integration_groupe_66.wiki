# 2. Projet

## A. Description complète

Capturama est une application mobile (Android et iOS) qui permet d'identifier un animal à partir d'une photo et de collectionner les animaux découverts, avec une fiche éducative pour chacun et des badges pour récompenser la progression.

**Le parcours principal :**

1. L'utilisateur prend une photo avec son téléphone ou en importe une depuis sa galerie.
2. La photo est envoyée à l'API, qui la transmet à notre **modèle de reconnaissance d'images** (un ResNet18 entraîné par l'équipe sur des photos iNaturalist).
3. Si le modèle est assez sûr de lui (seuil de confiance), l'animal est reconnu ; sinon l'utilisateur reçoit des conseils pour reprendre sa photo.
4. Premier animal de cette espèce : il se **débloque automatiquement** dans la collection. Déjà débloqué : la photo s'ajoute à ses photos (5 maximum par animal, il peut en supprimer).
5. L'utilisateur consulte la **fiche éducative** (habitat, alimentation, description) et gagne des **badges** selon sa progression.
6. Piste pour la suite : proposer l'application aux **zoos** (cadre sûr, animaux identifiables), avec des missions hebdomadaires.

Le backend (API NestJS, service IA en Python, PostgreSQL) tourne dans des conteneurs Docker répartis sur deux machines : l'une sous Proxmox, l'autre sous Linux. Une web app d'administration est prévue en bonus.

## A (suite). Maquettes et schémas

**[À COMPLÉTER : insérer les maquettes Figma]**

Écrans à maquetter :

| Écran | Contenu |
| --- | --- |
| Accueil | Tuiles « Ma collection », « Capturer », « Profil », « Succès » |
| Résultat | « Nouvel animal ! », « Déjà dans ta collection (x/5) » ou limite atteinte ; badges gagnés |
| Échec | Message selon la cause, conseils de prise de vue, « Réessayer » |
| Collection | Grille numérotée, animaux débloqués en couleur, autres en silhouette, compteur |
| Fiche animal | Image, noms, famille, habitat, alimentation, description, mes photos (x/5) |
| Profil | Pseudo, progression par famille, déconnexion, suppression du compte |
| Succès | Badges obtenus et badges à gagner |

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

**Objectif :** donner envie d'observer la nature en transformant chaque rencontre avec un animal en découverte à collectionner, tout en apprenant quelque chose sur l'espèce.

| | Google Lens | iNaturalist / Seek | **Capturama** |
| --- | --- | --- | --- |
| Usage principal | Recherche visuelle générale | Science participative, identification | **Collection ludique + apprentissage** |
| Collection / progression | Non | Oui (Seek) | **Oui : collection, badges, missions (bonus)** |
| Fiches éducatives adaptées | Non | Partiel | **Oui, rédigées pour le grand public** |
| Technologie d'identification | IA (service Google) | IA | **Modèle d'IA entraîné et hébergé par l'équipe** |
| Données envoyées à un tiers | Toujours | Oui | **Non : tout est traité sur nos serveurs** |

**[À COMPLÉTER : vérifier et sourcer ce tableau]**

## C. Contraintes

| Type | Contrainte |
| --- | --- |
| Technique | Modèle de reconnaissance entraîné et hébergé par l'équipe ; backend conteneurisé (Docker) |
| Hébergement | Deux machines administrées par l'équipe (une sous Proxmox, une sous Linux), accessibles depuis Internet en HTTPS avec un nom de domaine |
| Plateformes | Android 10+ et iOS 16+ ; pas de publication sur les stores |
| Temps | Projet terminé et présenté le 15 décembre 2026 ; 6 étudiants |
| Financière | Budget nul : outils gratuits, pas d'API d'IA payante |
| Utilisateurs | Une identification en 3 actions maximum ; résultat en moins de 5 s |
| Légale | GDPR : photos traitées uniquement sur nos serveurs, suppression des photos et du compte à la demande |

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
