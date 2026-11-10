# 3. Backlog

**Outil :** [GitHub Project](https://github.com/users/stefantroch/projects/3/views/1)
Chaque US est une issue GitHub au format de l'équipe (description, maquettes, critères de validation, prérequis, infos techniques, tâches techniques **par couche**). Chaque epic est une issue parente ; ses US y sont rattachées comme sous-issues.

> Backlog révisé le 5 novembre 2026 (sprint 3) pour coller à ce que nous développons réellement : reconnaissance par un **modèle d'IA entraîné par l'équipe** (le moteur OpenCV « sans IA » est abandonné, voir la rétrospective du sprint 2), déblocage automatique, 5 photos maximum par animal, badges dans le MVP, administration système sur 2 machines.

**Conventions :**
- **Code unique** : `USxx` (identifiant stable, repris dans le titre de l'issue, les branches et les commits).
- **Priorité MoSCoW** : `prio:M` (MVP), `prio:S` (souhaitable), `prio:C` (bonus, coupé en premier). Ordre fin dans le champ « Priority » du Project (1 à 100, le plus petit est le plus prioritaire).
- **Couches** : labels `couche:front` (app Expo), `couche:back` (API NestJS + Prisma), `couche:ia` (modèle + FastAPI), `couche:infra` (administration système et réseau). Chaque issue liste ses tâches par couche.
- **Complexité** : story points en Fibonacci (1, 2, 3, 5, 8, 13), estimés en planning poker. Étalon : US05 = 3 points.
- **Valeur client** : *Haute* (cœur de l'expérience), *Moyenne* (utile), *Basse* (confort ou bonus), *Indirecte* (tâche technique nécessaire mais invisible pour l'utilisateur).

## A. Types d'utilisateurs

| Type | Accès | Description |
| --- | --- | --- |
| Visiteur | App mobile, non connecté | Peut créer un compte et se connecter |
| Explorateur | App mobile | Utilisateur inscrit : photographie des animaux, débloque sa collection, gagne des badges, gère son profil |
| Administrateur | Routes d'administration (back-office web en bonus) | Configure les badges ; à terme gère les fiches et les comptes |
| Administrateur système | Serveurs (pas un rôle applicatif) | Installe, sécurise, déploie, supervise et sauvegarde les 2 machines |

## B. Epics

| Prio | Epic | Objectif | Statut |
| --- | --- | --- | --- |
| 1 | [E4 — Reconnaissance par IA](https://github.com/stefantroch/Projet_integration_groupe_66/issues/64) | Un modèle entraîné par l'équipe reconnaît nos espèces et sait dire quand il n'est pas sûr | Bien avancé |
| 2 | [E3 — Capture et identification](https://github.com/stefantroch/Projet_integration_groupe_66/issues/63) | De la photo au résultat (nouveau, déjà vu ou échec) en 3 actions | Cœur du MVP |
| 3 | [E5 — Collection et fiches](https://github.com/stefantroch/Projet_integration_groupe_66/issues/65) | Voir sa collection, apprendre sur chaque animal, gérer ses photos | MVP |
| 4 | [E8 — Badges et progression](https://github.com/stefantroch/Projet_integration_groupe_66/issues/68) | Récompenser la progression | MVP |
| 5 | [E9 — Infrastructure, réseau et exploitation](https://github.com/stefantroch/Projet_integration_groupe_66/issues/69) | 2 machines, HTTPS, déploiement continu, supervision, sauvegardes | Volet admin système |
| 6 | [E2 — Comptes et sécurité](https://github.com/stefantroch/Projet_integration_groupe_66/issues/62) | S'inscrire, rester connecté, contrôler ses données | En cours |
| — | E1 — Socle | Dépôt, Docker Compose, VM Proxmox | Terminé |
| 7 | [E10 — Borne d'enclos](https://github.com/stefantroch/Projet_integration_groupe_66/issues/140) | Une borne électronique devant l'enclos réagit quand son animal est capturé | Décidé en review S3 |
| — | [E7 — Bonus : pour aller plus loin](https://github.com/stefantroch/Projet_integration_groupe_66/issues/67) | Back-office web, missions, quiz, plus d'espèces… | Si le temps le permet |

L'ancien E6 « Fiches éducatives » est fusionné dans E5.

## C. User stories par sprint

| Prio | Code | Titre | Epic | Couches | Valeur | Pts | Sprint | Statut |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| — | US01 | Dépôt GitHub structuré | E1 | infra | Indirecte | 2 | S2 | ✅ |
| — | US02 | Environnement local Docker Compose | E1 | infra | Indirecte | 5 | S2 | ✅ |
| — | US03 | VM Proxmox avec Docker | E1 | infra | Indirecte | 5 | S2 | ✅ |
| — | US05 | Création de compte | E2 | front, back | Haute | 3 | S2 | ✅ |
| — | US09 | Prendre une photo | E3 | front | Haute | 3 | S3 | ✅ |
| — | US37 | CI sur les pull requests | E9 | infra | Indirecte | 5 | S3 | ✅ |
| 10 | US06 | Connexion et déconnexion | E2 | front, back | Haute | 5 | S3 | À valider |
| 12 | US10 | Importer une photo de la galerie | E3 | front | Haute | 2 | S4 | Reportée |
| 14 | US15 | Constituer le dataset | E4 | ia | Indirecte | 3 | S4 | Reportée (girafe 113/200) |
| — | US16 | Entraîner le modèle de reconnaissance | E4 | ia | Indirecte | 5 | S3 | ✅ |
| 20 | US28 | Remplir le référentiel (seed) | E5 | back | Indirecte | 3 | S4 | |
| 22 | US14 | Définir la liste des espèces partagée | E4 | ia, back | Indirecte | 2 | S4 | En cours |
| — | US19 | Service de reconnaissance (FastAPI) | E4 | ia, infra | Indirecte | 3 | S3 | ✅ |
| 26 | US11 | Envoyer la photo et identifier l'animal | E3 | front, back | Haute | 5 | S4 | |
| 28 | US20 | Évaluer le modèle et fixer le seuil de confiance | E4 | ia, back | Indirecte | 5 | S4 | |
| 30 | US22 | Afficher ma collection | E5 | front, back | Haute | 3 | S4 | |
| 32 | US45 | Concevoir l'architecture des 2 machines | E9 | infra | Indirecte | 3 | S4 | |
| — | US46 | Sécuriser les machines | E9 | infra | Indirecte | 3 | S3 | ✅ |
| 36 | US04 | HTTPS via reverse proxy | E9 | infra, front | Indirecte | 5 | S4 | |
| 38 | US49 | Borne : réagir à une capture | E10 | électronique | Moyenne | 5 | S4 | |
| 40 | US12 | Débloquer un nouvel animal | E3 | front, back | Haute | 5 | S5 | |
| 42 | US42 | Animal déjà découvert : ajouter ma photo | E3 | front, back | Haute | 3 | S5 | |
| 44 | US13 | Gérer l'échec d'identification | E3 | front, back | Moyenne | 3 | S5 | |
| 46 | US34 | Attribuer les badges automatiquement | E8 | back | Moyenne | 5 | S5 | En cours |
| 48 | US26 | Consulter la fiche d'un animal | E5 | front, back | Haute | 3 | S5 | |
| 50 | US23 | Voir mes photos d'un animal | E5 | front, back | Moyenne | 3 | S5 | |
| 52 | US47 | Héberger le service IA sur la machine Linux | E9 | infra, ia | Indirecte | 3 | S5 | |
| 54 | US38 | Déploiement continu | E9 | infra | Indirecte | 5 | S5 | |
| 56 | US39 | Supervision et alertes | E9 | infra, back | Indirecte | 3 | S5 | |
| 58 | US50 | Prévenir la borne d'un déblocage | E10 | back | Moyenne | 2 | S5 | |
| 59 | US51 | Borne : compteurs du jour et anecdote | E10 | électronique, back | Basse | 3 | S5 | |
| 60 | US24 | Supprimer une de mes photos | E5 | front, back | Moyenne | 2 | S6 | |
| 62 | US08 | Profil et suppression du compte (RGPD) | E2 | front, back | Moyenne | 3 | S6 | |
| 64 | US43 | Voir mes succès | E8 | front | Moyenne | 3 | S6 | |
| 66 | US33 | Voir ma progression par famille | E8 | front, back | Basse | 3 | S6 | En cours |
| 68 | US36 | Configurer les badges sans redéployer | E8 | back | Basse | 5 | S6 | En cours |
| 70 | US40 | Sauvegardes et restauration | E9 | infra | Indirecte | 5 | S6 | |

**Charge restante (après la review S3) : S4 36 pts · S5 38 pts · S6 21 pts (sprint d'une semaine, gel le 11/12). Vélocité réalisée au S3 : 13 pts.**

### Bonus (prio C, seulement si le MVP est terminé)

| Ordre | Code | Titre | Epic | Couches | Pts |
| --- | --- | --- | --- | --- | --- |
| 1 | US44 | Missions hebdomadaires (piste zoos partenaires) | E8 | front, back | 5 |
| 2 | US48 | Ajouter des espèces au modèle (5 → 10–15) | E4 | ia, back | 5 |
| 3 | US29 | Web app admin protégée | E7 | front, back | 3 |
| 4 | US30 | Gérer les fiches animaux | E7 | front, back | 5 |
| 5 | US32 | Gérer les comptes | E7 | front, back | 5 |
| 6 | US07 | Mot de passe oublié | E2 | front, back | 5 |
| 7 | US25 | Rechercher et filtrer la collection | E5 | front | 2 |
| 8 | US35 | Quiz sur les animaux découverts | E8 | front, back | 5 |

### US fermées lors de la révision

| Code | Raison |
| --- | --- |
| US17, US18 | Moteur OpenCV « sans IA » abandonné |
| US41 | Analyse externe Google Vision inutile : nous avons notre propre modèle |
| US31 | Photos de référence propres au moteur OpenCV |
| US21 | Fusionnée dans US12 (déblocage automatique) |
| US27 | Fusionnée dans US26 (fiche verrouillée) |

## Definition of Done (commune à toutes les US)

- [ ] Tous les critères d'acceptation sont vérifiés
- [ ] Le code est relu et fusionné via une pull request
- [ ] La CI passe (lint et tests)
- [ ] La fonctionnalité est déployée sur notre infra et testée sur un vrai téléphone
- [ ] La documentation (README, API, wiki) est à jour

## Description détaillée des US du parcours principal

Le détail complet de chaque US se trouve dans son issue GitHub. Ci-dessous, les critères d'acceptation du parcours principal, sous forme de scénarios.

### US05 — Création de compte *(E2 · 3 pts · S2 · ✅)*

> En tant que visiteur, je veux créer un compte depuis l'app avec mon e-mail et un mot de passe afin de commencer ma collection.

```gherkin
Scénario : inscription réussie
  Étant donné que je suis sur l'écran d'inscription
  Quand je saisis un e-mail valide, un pseudo et un mot de passe de 8 caractères ou plus
  Et que je valide
  Alors mon compte est créé
  Et j'arrive sur l'accueil de Capturama

Scénario : e-mail déjà utilisé
  Étant donné qu'un compte existe avec l'e-mail "lea@exemple.be"
  Quand je m'inscris avec "lea@exemple.be"
  Alors un message m'indique que cet e-mail est déjà utilisé
  Et aucun compte n'est créé
```

### US11 — Envoyer la photo et identifier l'animal *(E3 · 5 pts · S4)*

> En tant qu'explorateur, je veux appuyer sur « Analyser » et savoir quel animal j'ai photographié afin de le débloquer.

```gherkin
Scénario : analyse en cours
  Étant donné que j'ai pris une photo
  Quand j'appuie sur "Analyser"
  Alors la photo est envoyée à POST /api/captures
  Et un indicateur de chargement reste affiché jusqu'au résultat, en moins de 5 secondes

Scénario : le modèle n'est pas assez sûr
  Étant donné que le meilleur score renvoyé par l'IA est inférieur à SEUIL_CONFIANCE
  Alors le back répond 422 ANIMAL_NON_RECONNU
  Et aucune photo n'est enregistrée
```

### US12 — Débloquer un nouvel animal *(E3 · 5 pts · S5)*

> En tant qu'explorateur, je veux qu'un animal reconnu pour la première fois s'ajoute automatiquement à ma collection afin de voir ma collection grandir.

```gherkin
Scénario : première rencontre avec le lion
  Étant donné que je n'ai pas encore débloqué le lion
  Quand ma photo est reconnue comme "Panthera leo" au-dessus du seuil
  Alors le lion est débloqué et ma photo est enregistrée
  Et je vois l'écran "Nouvel animal !"
  Et si je gagne un badge, il s'affiche
```

### US42 — Animal déjà découvert *(E3 · 3 pts · S5)*

> En tant qu'explorateur, je veux garder jusqu'à 5 photos d'un même animal afin de conserver mes plus belles prises.

```gherkin
Scénario : nouvelle photo d'un animal connu
  Étant donné que j'ai déjà 2 photos du lion
  Quand une nouvelle photo est reconnue comme lion
  Alors elle est ajoutée et je vois "Déjà dans ta collection (3/5)"

Scénario : limite atteinte
  Étant donné que j'ai déjà 5 photos du lion
  Quand une nouvelle photo est reconnue comme lion
  Alors elle n'est pas enregistrée
  Et un message me propose de gérer mes photos pour en supprimer une
```

### US13 — Gérer l'échec d'identification *(E3 · 3 pts · S5)*

```gherkin
Scénario : service IA indisponible
  Étant donné que le service de reconnaissance ne répond pas en 10 secondes
  Quand j'envoie une photo
  Alors je vois un message "service indisponible" et un bouton "Réessayer"
```

**[À COMPLÉTER au fil des sprints : scénarios des US suivantes avant chaque sprint planning]**
