# 3. Backlog

**Outil :** [GitHub Project](https://github.com/users/stefantroch/projects/3/views/1). 1 US = 1 issue (tâches par couche dans l'issue). 1 epic = 1 issue parente, ses US en sous-issues.

**État au 14/12/2026 (gel du code le 11/12).** Le MVP est livré : photo → IA → déblocage → collection → fiche → badges. En plus : quiz, espace admin, profil modifiable, accessibilité. Ce qui reste ouvert est listé en [D](#d-ce-qui-nest-pas-fait).

**Conventions**
- **Code** `USxx`, repris dans le titre de l'issue, les branches et les commits.
- **Priorité** MoSCoW : `prio:M` (MVP), `prio:S` (souhaitable), `prio:C` (bonus).
- **Couches** : `couche:front` (Expo), `couche:back` (NestJS + Prisma), `couche:ia` (modèle + FastAPI), `couche:infra` (système et réseau), `couche:electronique` (borne).
- **Points** : Fibonacci (1 à 13), planning poker. Étalon : US05 = 3.
- **Valeur** : Haute (cœur), Moyenne (utile), Basse (bonus), Indirecte (technique, invisible pour l'utilisateur).

**Historique des révisions**
- **12–14/10** : backlog initial, 9 epics, 41 US.
- **05/11** : moteur OpenCV « sans IA » abandonné pour notre propre modèle (ResNet18), déblocage automatique, 5 photos max par animal, badges dans le MVP.
- **10/11** (review S3) : ajout de l'epic E10 Borne d'enclos.
- **Décembre** : infra passée de 2 machines à **une VM par service** sur Proxmox ([8. Architecture](08-Architecture)) ; quiz et espace admin tirés du bonus.

## A. Types d'utilisateurs

| Type | Accès | Description |
| --- | --- | --- |
| Visiteur | App, non connecté | Peut créer un compte et se connecter |
| Explorateur | App mobile ou web | Photographie des animaux, débloque sa collection, gagne des badges, fait le quiz, gère son profil |
| Administrateur | Écran Administration (depuis le profil) | E-mail listé dans `ADMIN_EMAILS` : voit et supprime des profils, peut tout débloquer pour la démo |
| Administrateur système | Serveurs (pas un rôle applicatif) | Installe, sécurise, déploie, supervise et sauvegarde les VM |

## B. Epics

| Epic | Objectif | Statut |
| --- | --- | --- |
| E1 — Socle | Dépôt, Docker Compose, VM Proxmox | ✅ Terminé |
| [E2 — Comptes et sécurité](https://github.com/stefantroch/Projet_integration_groupe_66/issues/62) | S'inscrire, rester connecté, gérer son profil | ✅ sauf suppression de son propre compte |
| [E3 — Capture et identification](https://github.com/stefantroch/Projet_integration_groupe_66/issues/63) | Photo → résultat (nouveau, déjà vu, échec) en 3 actions | ✅ |
| [E4 — Reconnaissance par IA](https://github.com/stefantroch/Projet_integration_groupe_66/issues/64) | Notre modèle reconnaît nos espèces et dit quand il n'est pas sûr | ✅ (évaluation formelle US20 ouverte) |
| [E5 — Collection et fiches](https://github.com/stefantroch/Projet_integration_groupe_66/issues/65) | Collection, fiches, habitats | ✅ sauf galerie de mes photos (US23, US24) |
| [E8 — Badges et progression](https://github.com/stefantroch/Projet_integration_groupe_66/issues/68) | Récompenser la progression | ✅ + quiz |
| [E9 — Infrastructure et exploitation](https://github.com/stefantroch/Projet_integration_groupe_66/issues/69) | VM par service, HTTPS, CI/CD, supervision, sauvegardes | ✅ sauf test de restauration (US40) |
| [E10 — Borne d'enclos](https://github.com/stefantroch/Projet_integration_groupe_66/issues/140) | Borne ESP32 qui réagit quand son animal est capturé | Non livrée |
| [E7 — Bonus](https://github.com/stefantroch/Projet_integration_groupe_66/issues/67) | Admin, quiz, missions, plus d'espèces… | Partiel (quiz, admin) |

E6 « Fiches éducatives » est fusionné dans E5.

## C. User stories livrées

| Code | Titre | Epic | Couches | Pts | Sprint | Preuve |
| --- | --- | --- | --- | --- | --- | --- |
| US01 | Dépôt GitHub structuré | E1 | infra | 2 | S2 | [#70](https://github.com/stefantroch/Projet_integration_groupe_66/issues/70) |
| US02 | Environnement local Docker Compose | E1 | infra | 5 | S2 | [#71](https://github.com/stefantroch/Projet_integration_groupe_66/issues/71) |
| US03 | VM Proxmox avec Docker | E1 | infra | 5 | S2 | [#72](https://github.com/stefantroch/Projet_integration_groupe_66/issues/72) |
| US05 | Création de compte | E2 | front, back | 3 | S2 | [#74](https://github.com/stefantroch/Projet_integration_groupe_66/issues/74) |
| US09 | Prendre une photo | E3 | front | 3 | S3 | [#78](https://github.com/stefantroch/Projet_integration_groupe_66/issues/78) |
| US16 | Entraîner le modèle | E4 | ia | 5 | S3 | [#85](https://github.com/stefantroch/Projet_integration_groupe_66/issues/85) |
| US19 | Service de reconnaissance (FastAPI) | E4 | ia, infra | 3 | S3 | [#88](https://github.com/stefantroch/Projet_integration_groupe_66/issues/88) |
| US37 | CI sur les pull requests | E9 | infra | 5 | S3 | PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134) |
| US06 | Connexion et déconnexion | E2 | front, back | 5 | S3 | PR [#135](https://github.com/stefantroch/Projet_integration_groupe_66/pull/135) |
| US46 | Sécuriser les machines | E9 | infra | 3 | S3 | [#128](https://github.com/stefantroch/Projet_integration_groupe_66/issues/128) |
| US10 | Importer une photo de la galerie | E3 | front | 2 | S4 | [#79](https://github.com/stefantroch/Projet_integration_groupe_66/issues/79) |
| US14 | Liste des espèces partagée | E4 | ia, back | 2 | S4 | [#83](https://github.com/stefantroch/Projet_integration_groupe_66/issues/83) |
| US28 | Remplir le référentiel (seed) | E5 | back | 3 | S4 | [#98](https://github.com/stefantroch/Projet_integration_groupe_66/issues/98) |
| US22 | Afficher ma collection | E5 | front, back | 3 | S4 | PR [#148](https://github.com/stefantroch/Projet_integration_groupe_66/pull/148) |
| US26 | Consulter la fiche d'un animal | E5 | front, back | 3 | S4 | [#96](https://github.com/stefantroch/Projet_integration_groupe_66/issues/96) |
| US34 | Attribuer les badges automatiquement | E8 | back | 5 | S4 | [#104](https://github.com/stefantroch/Projet_integration_groupe_66/issues/104) |
| US36 | Configurer les badges sans redéployer | E8 | back | 5 | S4 | [#106](https://github.com/stefantroch/Projet_integration_groupe_66/issues/106) |
| US43 | Voir mes succès | E8 | front | 3 | S4 | [#126](https://github.com/stefantroch/Projet_integration_groupe_66/issues/126) |
| US04 | HTTPS via reverse proxy | E9 | infra, front | 5 | S4 | [#73](https://github.com/stefantroch/Projet_integration_groupe_66/issues/73) |
| US45 | Architecture des machines | E9 | infra | 3 | S4 | [#127](https://github.com/stefantroch/Projet_integration_groupe_66/issues/127) |
| US11 | Envoyer la photo et identifier l'animal | E3 | front, back | 5 | S5 | PR [#152](https://github.com/stefantroch/Projet_integration_groupe_66/pull/152), [#153](https://github.com/stefantroch/Projet_integration_groupe_66/pull/153) |
| US12 | Débloquer un nouvel animal | E3 | front, back | 5 | S5 | PR [#152](https://github.com/stefantroch/Projet_integration_groupe_66/pull/152) |
| US13 | Gérer l'échec d'identification | E3 | front, back | 3 | S5 | [#82](https://github.com/stefantroch/Projet_integration_groupe_66/issues/82) |
| US15 | Constituer le dataset | E4 | ia | 3 | S5 | [#84](https://github.com/stefantroch/Projet_integration_groupe_66/issues/84) |
| US38 | Déploiement continu | E9 | infra | 5 | S5 | PR [#168](https://github.com/stefantroch/Projet_integration_groupe_66/pull/168) |
| US39 | Supervision et alertes | E9 | infra, back | 3 | S5 | PR [#162](https://github.com/stefantroch/Projet_integration_groupe_66/pull/162) |
| US47 | Service IA sur une VM dédiée | E9 | infra, ia | 3 | S5 | [#129](https://github.com/stefantroch/Projet_integration_groupe_66/issues/129) |
| US42 | Animal déjà découvert : ajouter ma photo (5 max) | E3 | front, back | 3 | S6 | [#125](https://github.com/stefantroch/Projet_integration_groupe_66/issues/125) (`PHOTOS_MAX_PAR_ANIMAL` dans `photos.service.ts`) |
| US35 | Quiz (facile, difficile, accessible) | E8 | front | 5 | S6 | PR [#178](https://github.com/stefantroch/Projet_integration_groupe_66/pull/178), [#182](https://github.com/stefantroch/Projet_integration_groupe_66/pull/182), [#187](https://github.com/stefantroch/Projet_integration_groupe_66/pull/187) |
| US29 + US32 | Espace admin : liste et suppression des profils | E7 | front, back | 8 | S6 | PR [#179](https://github.com/stefantroch/Projet_integration_groupe_66/pull/179) |
| US30 | Gérer les fiches espèces (vue admin) | E7 | front | 5 | S6 | [#100](https://github.com/stefantroch/Projet_integration_groupe_66/issues/100) — écran conçu, pas encore relié à l'API |

**Travail livré hors US** (S5–S6) : refonte graphique thème sombre ([#155](https://github.com/stefantroch/Projet_integration_groupe_66/pull/155)), animation de capture ([#157](https://github.com/stefantroch/Projet_integration_groupe_66/pull/157)), page Habitats ([#146](https://github.com/stefantroch/Projet_integration_groupe_66/pull/146)), photos sur Cloudinary ([#170](https://github.com/stefantroch/Projet_integration_groupe_66/pull/170)), trophée à la première capture ([#175](https://github.com/stefantroch/Projet_integration_groupe_66/pull/175)), bouton retour sur la capture ([#176](https://github.com/stefantroch/Projet_integration_groupe_66/pull/176)), modification du pseudo et du mot de passe ([#180](https://github.com/stefantroch/Projet_integration_groupe_66/pull/180), partie de US08), accessibilité et sobriété numérique ([#185](https://github.com/stefantroch/Projet_integration_groupe_66/pull/185)), scan OWASP ZAP en CI ([#165](https://github.com/stefantroch/Projet_integration_groupe_66/issues/165)).

## D. Ce qui n'est pas fait

| Code | Titre | Pts | État | Pourquoi |
| --- | --- | --- | --- | --- |
| US08 | Profil et suppression du compte (RGPD) | 3 | Partiel | Pseudo et mot de passe modifiables ; l'utilisateur ne peut pas encore supprimer son compte lui-même (l'admin peut) |
| US23 | Voir mes photos d'un animal | 3 | Non fait | Photos bien stockées, pas encore d'écran galerie |
| US24 | Supprimer une de mes photos | 2 | Non fait | Dépend de US23 |
| US33 | Progression par famille | 3 | Non fait | Progression globale seulement |
| US20 | Évaluer le modèle, fixer le seuil | 5 | Partiel | Seuil de 60 % en place et configurable, rapport d'évaluation à écrire |
| US40 | Sauvegardes et restauration | 5 | Partiel | `pg_dump` chaque nuit et avant chaque déploiement (14 jours en prod, 7 en dev) ; restauration non testée |
| US49–51 | Borne d'enclos (E10) | 10 | Non fait | Priorité donnée au MVP et aux VM |
| US07, US25, US44, US48 | Bonus | — | Non fait | Si le temps le permettait |

**Vélocité (points des US fermées)** : S2 17 · S3 13 · S4 18 (+16 en avance) · S5 27 · S6 ~19 (dont bonus). Après un S3 difficile (abandon d'OpenCV), l'équipe a rattrapé l'essentiel du MVP en S4–S5.

### US fermées lors de la révision du 5/11

| Code | Raison |
| --- | --- |
| US17, US18 | Moteur OpenCV « sans IA » abandonné |
| US41 | Analyse externe Google Vision inutile : nous avons notre propre modèle |
| US31 | Photos de référence propres au moteur OpenCV |
| US21 | Fusionnée dans US12 (déblocage automatique) |
| US27 | Fusionnée dans US26 (fiche verrouillée) |

## Definition of Done

- [ ] Tous les critères d'acceptation sont vérifiés
- [ ] Le code est relu et fusionné via une pull request
- [ ] La CI passe (lint et tests)
- [ ] La fonctionnalité est déployée sur notre infra et testée sur un vrai téléphone
- [ ] La documentation (README, API, wiki) est à jour

## E. Critères d'acceptation du parcours principal

Le reste est dans les issues.

### US05 — Création de compte *(E2 · 3 pts · ✅)*

> En tant que visiteur, je veux créer un compte avec mon e-mail et un mot de passe afin de commencer ma collection.

```gherkin
Scénario : inscription réussie
  Étant donné que je suis sur l'écran d'inscription
  Quand je saisis un e-mail valide, un pseudo et un mot de passe de 8 caractères ou plus
  Alors mon compte est créé et j'arrive sur l'accueil

Scénario : e-mail déjà utilisé
  Étant donné qu'un compte existe avec "lea@exemple.be"
  Quand je m'inscris avec "lea@exemple.be"
  Alors un message m'indique que cet e-mail est déjà utilisé et aucun compte n'est créé
```

### US11 — Envoyer la photo et identifier l'animal *(E3 · 5 pts · ✅)*

> En tant qu'explorateur, je veux appuyer sur « Reconnaître » et savoir quel animal j'ai photographié afin de le débloquer.

```gherkin
Scénario : analyse en cours
  Étant donné que j'ai pris ou importé une photo
  Quand j'appuie sur "Reconnaître"
  Alors la photo est envoyée à POST /api/photos
  Et un indicateur de chargement reste affiché jusqu'au résultat

Scénario : le modèle n'est pas assez sûr
  Étant donné que le meilleur score de l'IA est inférieur à RECOGNITION_MIN_SCORE (0,6)
  Alors l'API répond "incertain" et aucune photo n'est enregistrée
```

### US12 — Débloquer un nouvel animal *(E3 · 5 pts · ✅)*

```gherkin
Scénario : première rencontre avec le lion
  Étant donné que je n'ai pas encore débloqué le lion
  Quand ma photo est reconnue comme lion au-dessus du seuil
  Alors le lion est débloqué, ma photo est enregistrée et je vois "Nouvel animal !"
  Et si c'est mon premier animal, je reçois le trophée "Explorateur débutant"
```

### US42 — Animal déjà découvert *(E3 · 3 pts · ✅)*

```gherkin
Scénario : nouvelle photo d'un animal connu
  Étant donné que j'ai déjà 2 photos du lion
  Quand une nouvelle photo est reconnue comme lion
  Alors elle est ajoutée et je vois que le lion est déjà dans ma collection

Scénario : limite atteinte
  Étant donné que j'ai déjà 5 photos du lion
  Quand une nouvelle photo est reconnue comme lion
  Alors elle n'est pas enregistrée et un message m'indique la limite
```

### US13 — Gérer l'échec d'identification *(E3 · 3 pts · ✅)*

```gherkin
Scénario : service IA indisponible ou trop lent
  Quand j'envoie une photo et que le service de reconnaissance ne répond pas
  Alors je vois un message d'erreur (503 / 504) et je peux réessayer
```

### US35 — Quiz accessible *(E8 · 5 pts · ✅)*

```gherkin
Scénario : réponse en mode daltonien
  Étant donné que le mode daltonien est activé dans mon profil
  Quand je réponds à une question
  Alors la bonne réponse est en bleu, la mauvaise en orange, et "Vrai" / "Faux" est écrit

Scénario : lecture audio
  Quand j'appuie sur le bouton audio
  Alors la question est lue à voix haute (mobile et web)
```
