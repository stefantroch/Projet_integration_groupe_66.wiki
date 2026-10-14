# 2. Projet

## A. Description complète

Animal Dex est une application mobile (Android et iOS) qui permet d'identifier un animal à partir d'une photo et de collectionner les espèces découvertes, à la manière d'un Pokédex.

**Le parcours principal :**

1. L'utilisateur prend une photo avec son téléphone ou en importe une depuis sa galerie.
2. La photo est envoyée à l'API. Le **moteur d'analyse d'image**, développé par l'équipe sans IA, la compare à une base de photos de référence de chaque espèce (couleurs, contours, points-clés).
3. L'application affiche les **3 espèces les plus ressemblantes** avec un score de similarité.
4. L'utilisateur confirme la bonne espèce ou en choisit une autre.
5. L'espèce s'ajoute à son **Pokédex personnel** ; il peut consulter sa **fiche éducative** (habitat, alimentation, statut de conservation, anecdote).
6. Si le moteur ne reconnaît pas l'animal, une **analyse externe de secours** (Google Cloud Vision) peut être proposée, avec le consentement de l'utilisateur.

Une **web app d'administration** permet à l'équipe de gérer les fiches espèces, les photos de référence et les comptes. Le backend (API NestJS, moteur Python, PostgreSQL) tourne dans des conteneurs Docker sur des VM Proxmox.

## A (suite). Maquettes et schémas

**[À COMPLÉTER : insérer les maquettes Figma]**

Écrans à maquetter :

| Écran | Contenu |
| --- | --- |
| Accueil | Bouton « Photographier », bouton « Galerie », accès au Pokédex |
| Résultat | Photo, 3 cartes (illustration, nom, score), bouton « C'est bien lui ! » |
| Échec | Message selon la cause, conseils de prise de vue, « Réessayer » |
| Pokédex | Grille numérotée, espèces découvertes en couleur, autres en silhouette, compteur |
| Fiche espèce | Illustration, noms, habitat, alimentation, statut, anecdote, mes observations |
| Profil | Pseudo, progression, badges, déconnexion, suppression du compte |

```mermaid
flowchart LR
    A[Accueil] --> B{Photo}
    B -->|Caméra| C[Aperçu]
    B -->|Galerie| C
    C --> D[Analyse]
    D -->|Top 3| E[Résultat]
    D -->|Échec| F[Écran d'échec]
    F -->|Réessayer| A
    F -->|Analyse externe| E
    E -->|Confirmer| G[Nouvelle espèce !]
    G --> H[Fiche espèce]
    H --> I[Pokédex]
```

## B. Objectif et valeur ajoutée

**Objectif :** donner envie d'observer la nature en transformant chaque rencontre avec un animal en découverte à collectionner, tout en apprenant quelque chose sur l'espèce.

| | Google Lens | iNaturalist / Seek | **Animal Dex** |
| --- | --- | --- | --- |
| Usage principal | Recherche visuelle générale | Science participative, identification | **Collection ludique + apprentissage** |
| Collection / progression | Non | Oui (Seek) | **Oui : Pokédex, badges, quiz** |
| Fiches éducatives adaptées | Non | Partiel | **Oui, rédigées pour le grand public** |
| Technologie d'identification | IA | IA | **Moteur maison sans IA**, IA externe seulement en secours |
| Données envoyées à un tiers | Toujours | Oui | **Non par défaut**, uniquement avec consentement |

**[À COMPLÉTER : vérifier et sourcer ce tableau]**

## C. Contraintes

| Type | Contrainte |
| --- | --- |
| Technique | Moteur d'analyse sans IA ; backend conteneurisé (Docker) |
| Hébergement | VM Linux sur le cluster Proxmox de l'école |
| Plateformes | Android 10+ et iOS 16+ ; pas de publication sur les stores |
| Temps | Projet terminé et présenté le 15 décembre 2026 ; 6 étudiants |
| Financière | Budget nul : outils gratuits ; Cloud Vision limité à l'offre gratuite (1 000 analyses/mois) |
| Utilisateurs | Une identification en 3 actions maximum ; résultat en moins de 5 s |
| Légale | GDPR : consentement pour la localisation et pour l'analyse externe, suppression des données à la demande |
