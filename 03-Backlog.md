# 3. Backlog

**Outil :** GitHub Project → **[À COMPLÉTER : lien vers le Project]**
Chaque US est une issue GitHub au format de l'équipe (description, maquettes, critères de validation, prérequis, infos techniques, tâches techniques). Chaque epic est une issue parente ; ses US y sont rattachées comme sous-issues.

**Conventions :**
- **Code unique** : `USxx` (identifiant stable, repris dans le titre de l'issue, les branches et les commits).
- **Priorité** : de 1 à 100, **le plus petit chiffre est le plus prioritaire**. 1–25 fondation · 26–60 cœur du MVP · 61–70 application complète · 71–100 bonus (coupé en premier en cas de retard).
- **Complexité** : story points en Fibonacci (1, 2, 3, 5, 8, 13), estimés en planning poker. Étalon : US05 = 3 points. 1 point ≈ 3 h.
- **Valeur client** : *Haute* (cœur de l'expérience), *Moyenne* (utile), *Basse* (confort ou bonus), *Indirecte* (tâche technique nécessaire mais invisible pour l'utilisateur).

## A. Types d'utilisateurs

| Type | Accès | Description |
| --- | --- | --- |
| Visiteur | App mobile, non connecté | Peut créer un compte et se connecter |
| Explorateur | App mobile | Utilisateur inscrit : identifie des animaux, gère son Pokédex et son profil |
| Administrateur | Web app d'administration | Gère les fiches espèces, les photos de référence et les comptes |
| Opérateur | Serveurs (pas un rôle applicatif) | Déploie, supervise, sauvegarde |

## B. Epics

| Prio | Epic | Objectif | US | Points |
| --- | --- | --- | --- | --- |
| 1 | E1 — Socle et infrastructure | Un environnement Docker sur Proxmox prêt pour toute l'équipe | 4 | 17 |
| 5 | E4 — Moteur d'analyse d'image | Un moteur maison, sans IA, qui compare aux photos de référence | 8 | 43 |
| 10 | E3 — Capture et identification | Photo → espèce en 3 actions maximum | 5 | 19 |
| 15 | E2 — Comptes utilisateurs | S'inscrire, se connecter, gérer son profil en sécurité | 4 | 16 |
| 20 | E9 — CI/CD, supervision, sauvegardes | Déployer automatiquement et ne rien perdre | 4 | 21 |
| 25 | E5 — Pokédex et observations | Collectionner ses découvertes | 5 | 16 |
| 30 | E6 — Fiches éducatives | Apprendre quelque chose sur chaque espèce | 3 | 10 |
| 35 | E7 — Web app d'administration | Gérer espèces, photos de référence et comptes | 4 | 18 |
| 90 | E8 — Progression : badges et quiz | Motiver l'utilisateur (bonus) | 4 | 18 |

## C. User stories par ordre de priorité

| Prio | Code | Titre | Epic | Type | Valeur client | Pts | Sprint |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | US01 | Dépôt GitHub structuré | E1 | Task | Indirecte | 2 | S2 |
| 3 | US02 | Environnement local Docker Compose | E1 | Task | Indirecte | 5 | S2 |
| 5 | US14 | Définir la liste des espèces | E4 | Task | Indirecte | 2 | S2 |
| 7 | US05 | Création de compte | E2 | Feature | Haute | 3 | S2 |
| 9 | US03 | VM Proxmox avec Docker | E1 | Task | Indirecte | 5 | S2 |
| 11 | US09 | Prendre une photo | E3 | Feature | Haute | 3 | S3 |
| 13 | US10 | Importer une image de la galerie | E3 | Feature | Haute | 5 | S3 |
| 15 | US15 | Base de photos de référence | E4 | Task | Indirecte | 5 | S3 |
| 17 | US16 | Prétraitement des images | E4 | Task | Indirecte | 5 | S3 |
| 19 | US17 | Signatures des photos de référence | E4 | Task | Indirecte | 8 | S3 |
| 21 | US06 | Connexion et déconnexion | E2 | Feature | Haute | 5 | S3 |
| 23 | US28 | Remplir le référentiel d'espèces | E6 | Task | Indirecte | 5 | S3 |
| 25 | US37 | CI sur les pull requests | E9 | Task | Indirecte | 5 | S3 |
| 27 | US18 | Comparaison et classement | E4 | Task | Indirecte | 8 | S4 |
| 29 | US19 | Service du moteur d'analyse | E4 | Task | Indirecte | 5 | S4 |
| 31 | US38 | Déploiement continu sur Proxmox | E9 | Task | Indirecte | 8 | S4 |
| 33 | US04 | HTTPS via reverse proxy | E1 | Task | Indirecte | 5 | S4 |
| 35 | US26 | Consulter une fiche espèce | E6 | Feature | Moyenne | 3 | S4 |
| 37 | US29 | Web app admin protégée | E7 | Task | Indirecte | 3 | S4 |
| 39 | US40 | Sauvegarde et restauration | E9 | Task | Indirecte | 5 | S4 |
| 41 | US08 | Profil et suppression du compte | E2 | Feature | Moyenne | 3 | S4 |
| 43 | US11 | Afficher le top 3 des espèces | E3 | Feature | Haute | 5 | S5 |
| 45 | US12 | Confirmer ou corriger l'espèce | E3 | Feature | Haute | 3 | S5 |
| 47 | US20 | Évaluer et régler le moteur | E4 | Task | Indirecte | 5 | S5 |
| 49 | US13 | Gérer l'échec d'identification | E3 | Feature | Moyenne | 3 | S5 |
| 51 | US21 | Ajout automatique au Pokédex | E5 | Feature | Haute | 3 | S5 |
| 53 | US22 | Afficher le Pokédex | E5 | Feature | Haute | 5 | S5 |
| 55 | US30 | Gérer les fiches espèces | E7 | Feature | Moyenne | 5 | S5 |
| 57 | US31 | Illustrations et photos de référence | E7 | Feature | Moyenne | 5 | S5 |
| 59 | US07 | Mot de passe oublié | E2 | Feature | Moyenne | 5 | S5 |
| 61 | US39 | Supervision et alertes | E9 | Task | Indirecte | 3 | S6 |
| 63 | US23 | Historique des observations | E5 | Feature | Moyenne | 3 | S6 |
| 65 | US24 | Supprimer une observation | E5 | Feature | Basse | 3 | S6 |
| 67 | US32 | Gérer les comptes | E7 | Feature | Basse | 5 | S6 |
| 69 | US25 | Rechercher et filtrer le Pokédex | E5 | Feature | Basse | 2 | S6 |
| 71 | US41 | Analyse externe de secours | E4 | Feature | Moyenne | 5 | S6 |
| 75 | US33 | Progression par catégorie | E8 | Feature | Basse | 3 | S6 |
| 80 | US27 | Aperçu des espèces non découvertes | E6 | Feature | Basse | 2 | S6 |
| 85 | US34 | Badges de découverte | E8 | Feature | Basse | 5 | S6 |
| 90 | US35 | Quiz sur les espèces découvertes | E8 | Feature | Basse | 5 | S6 |
| 95 | US36 | Configurer les badges | E8 | Feature | Basse | 5 | S6 |

**Total : 41 US · 178 points · environ 534 h**

## Definition of Done (commune à toutes les US)

- [ ] Tous les critères d'acceptation sont vérifiés
- [ ] Le code est relu et fusionné via une pull request
- [ ] La CI passe (lint et tests)
- [ ] La fonctionnalité est déployée sur Proxmox et testée sur un vrai téléphone
- [ ] La documentation (README, API, wiki) est à jour

## Description détaillée des US les plus prioritaires

Le détail complet de chaque US (description, maquettes, prérequis, infos techniques, tâches) se trouve dans son issue GitHub. Ci-dessous, les critères d'acceptation des US du parcours principal, sous forme de scénarios.

### US05 — Création de compte *(E2 · prio 7 · 3 pts · S2)*

> En tant que visiteur, je veux créer un compte depuis l'app avec mon e-mail et un mot de passe afin de commencer ma collection.

```gherkin
Scénario : inscription réussie
  Étant donné que je suis sur l'écran d'inscription
  Quand je saisis un e-mail valide, un pseudo et un mot de passe de 8 caractères ou plus
  Et que je valide
  Alors mon compte est créé avec un mot de passe haché
  Et je suis redirigé vers mon Pokédex vide

Scénario : e-mail déjà utilisé
  Étant donné qu'un compte existe avec l'e-mail "lea@exemple.be"
  Quand je m'inscris avec "lea@exemple.be"
  Alors un message m'indique que cet e-mail est déjà utilisé
  Et aucun compte n'est créé
```

### US09 — Prendre une photo *(E3 · prio 11 · 3 pts · S3)*

> En tant qu'explorateur, je veux prendre une photo avec la caméra de mon téléphone depuis l'app afin d'identifier un animal sur le terrain.

```gherkin
Scénario : première utilisation de la caméra
  Étant donné que je n'ai jamais autorisé l'accès à la caméra
  Quand j'appuie sur "Photographier"
  Alors l'app me demande l'autorisation une seule fois

Scénario : photo prise et validée
  Étant donné que la caméra est ouverte
  Quand je prends une photo
  Alors un aperçu plein écran s'affiche avec les boutons "Reprendre" et "Analyser"
  Quand j'appuie sur "Analyser"
  Alors la photo est compressée puis envoyée à l'API
```

### US11 — Afficher le top 3 des espèces *(E3 · prio 43 · 5 pts · S5)*

> En tant qu'explorateur, je veux voir les 3 espèces les plus ressemblantes avec leur score de similarité afin de juger moi-même le résultat.

```gherkin
Scénario : analyse réussie
  Étant donné que j'ai envoyé la photo d'un renard
  Quand l'analyse se termine
  Alors en moins de 5 secondes je vois 3 propositions
  Et chaque proposition affiche l'illustration, le nom de l'espèce et un score en %
  Et la proposition au score le plus élevé est mise en avant

Scénario : analyse en cours
  Étant donné que j'ai envoyé une photo
  Tant que le résultat n'est pas arrivé
  Alors un indicateur de chargement est affiché
```

### US12 — Confirmer ou corriger l'espèce *(E3 · prio 45 · 3 pts · S5)*

> En tant qu'explorateur, je veux confirmer l'espèce proposée ou en choisir une autre afin que mon Pokédex reste juste.

```gherkin
Scénario : confirmation d'une proposition
  Étant donné que le top 3 est affiché
  Quand j'appuie sur "C'est bien lui !" sous "Renard roux"
  Alors une observation "Renard roux" est enregistrée avec ma photo et la date

Scénario : aucune proposition ne convient
  Étant donné que le top 3 est affiché
  Quand j'appuie sur "Aucun de ceux-là"
  Alors je peux rechercher l'espèce dans la liste complète
  Et l'observation n'est enregistrée qu'après mon choix
```

**[À COMPLÉTER au fil des sprints : scénarios des US suivantes, analyse technique et décomposition en tâches avant chaque sprint planning]**
