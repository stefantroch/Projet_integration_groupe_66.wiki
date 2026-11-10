# 5. Sprints

Sprints de 2 semaines. Vélocité visée : environ 40 points par sprint à partir du sprint 3.

## Responsables des rapports (proposition)

20 rapports (5 sprints × 4 aspects). Chaque étudiant est responsable au moins 3 fois, sur 3 aspects différents.

| Sprint | A. Planning | B. Daily | C. Review | D. Rétrospective |
| --- | --- | --- | --- | --- |
| S2 | Stéfan TROCH | Benjamin JUNION | Grégory LY | Gildas KOCKEROLS |
| S3 | Gaspard MUNGUIA COCA | Lucas DESBEEK | Stéfan TROCH | Benjamin JUNION |
| S4 | Grégory LY | Gildas KOCKEROLS | Gaspard MUNGUIA COCA | Lucas DESBEEK |
| S5 | Benjamin JUNION | Stéfan TROCH | Lucas DESBEEK | Gaspard MUNGUIA COCA |
| S6 | Gildas KOCKEROLS | Grégory LY | Benjamin JUNION | Stéfan TROCH |

**[À VALIDER en équipe, et à adapter si le sprint 1 doit aussi être documenté]**

## Rôles Scrum

| Rôle | S2 | S3 | S4 | S5 | S6 |
| --- | --- | --- | --- | --- | --- |
| Product Owner | Stéfan TROCH | Stéfan TROCH | | | |
| Scrum Master | Stéfan TROCH | Stéfan TROCH | | | |
| Équipe de développement | Les autres membres | Everybody | | | |

---

## Sprint 1 — 22Septembre au 6 octobre 2026

Nous avons passés beaucoup de temps a brainstormer. 

* 1ère Idée : gestion & réservation de locaux
* 2ème idée : Analyse des sons émis par les animaux & les identifier
*  3ème idée : Analyse d'image afin d'identifier un animal, fournir une description détaillée et obtenir des badges. Application plutôt éducative & interative / ludique.

---


## Sprint 2 — 7 au 20 octobre 2026

**Objectif :** que toute l'équipe puisse travailler (dépôt, Docker local, serveur, liste des espèces, inscription).

### A. Sprint Planning Meeting — *Responsable : Stéfan TROCH*
- **Date, heure, durée, présents :** 13 octobre 2026 14:00
- **US choisies :** US01 (2), US02 (5), US14 (2), US05 (3), US03 (5) → **17 points**
- **Déroulement :** le backlog a été entièrement repris avant ce sprint : 9 epics, 41 US rédigées au format de l'équipe, priorisées de 1 à 100 et estimées en story points. Les US ont été estimées en planning poker, avec la création de compte (US05 = 3 points) comme référence. Nous avons choisi des US de fondation, pour que chacun puisse ensuite travailler en parallèle.
- **Points de désaccord :** l'estimation du moteur d'analyse d'image a fait débat. Nous avions d'abord prévu un moteur sans IA, mais l'équipe doutait de sa faisabilité dans les délais. Ce doute s'est confirmé pendant le sprint (voir la rétrospective).

### B. Daily Scrum — *Responsable : Benjamin JUNION*
- **Outils et rythme de communication :** échanges quotidiens sur [Discord / WhatsApp / Teams], suivi des tâches dans le GitHub Project, code partagé via GitHub (branches et pull requests).
- **Daily organisés :** daily courts lors des journées de cours communes : chacun dit ce qu'il a fait, ce qu'il va faire et ce qui le bloque. Les autres jours, chacun poste un message court sur le même modèle.
- **Alternatives :** pour les blocages techniques (notamment le déploiement), des sessions de travail à plusieurs ont été organisées plutôt que d'attendre le daily suivant.

### C. Sprint Review — *Responsable : Grégory LY*
- **Démo :** présentation du dépôt structuré, de l'environnement Docker qui démarre toute l'application en une commande, de la création de compte et de la liste des espèces retenues. Nous avons aussi montré les premiers essais de reconnaissance d'image, en avance sur le planning.
- **Avis du client :** [à compléter]
- **Impact sur la suite :** la reconnaissance d'image reposera sur un modèle d'IA existant, entraîné avec nos propres données, plutôt que sur un moteur entièrement développé par l'équipe. L'EPIC 4 du backlog est à adapter en conséquence.

### D. Sprint Retrospective — *Responsable : Troch Stéfan*
- **Date, heure, durée, présents :** 15:45 Tous présents
- **Vélocité prévue / réalisée :** 17/17. Le travail commencé en avance sur la reconnaissance d'image n'est pas compté ici : en Scrum, seules les US terminées comptent.
- **Ce qui s'est bien passé :**
  - Toute l'équipe s'est impliquée, et les fondations du projet sont en place.
  - Le backlog, le GitHub Project et le wiki sont structurés et à jour.
  - Nous avons pris de l'avance sur la reconnaissance d'image, la partie la plus risquée du projet.
- **Problèmes rencontrés :**
  - **Déploiement :** difficultés à mettre en place l'hébergement sur Proxmox [préciser : accès aux VM, configuration réseau, Docker…]. Ce point a pris plus de temps que prévu.
  - **Reconnaissance d'image :** développer un moteur de reconnaissance entièrement à partir de zéro s'est révélé irréaliste dans le temps imparti & nous n'avons clairement pas les compétences actuellement. Décision : partir d'un modèle d'IA existant et l'entraîner avec nos propres photos d'animaux. On a déjà une librairie de photo, on a entrainé le modèle, le modèle fonctionne, il reste la doc & l'architecture a fournir. 
  - **Départ d'un membre :** Gildas KOCKEROLS a quitté le projet. L'équipe passe de 6 à 5 personnes. ( a confirmer car c'est possible que non)
- **Ce qui doit changer, et comment :**
  - Revoir la vélocité à la baisse (environ 5/6 de la capacité prévue) et redistribuer les US et les rapports de Gildas.
  - Mettre à jour l'EPIC 4 et le cahier des charges pour le passage à un modèle d'IA.
  - Documenter la procédure de déploiement dès qu'elle fonctionne, pour ne pas reperdre de temps.
- **Résultats obtenus :** objectifs du sprint atteints malgré les imprévus, et une avance prise sur la partie la plus critique.
- **Efficacité et relations dans l'équipe :** bonne dynamique et entraide, notamment sur le déploiement. Le départ d'un membre a été absorbé sans bloquer le sprint.
- **Méthodes et outils :** Scrum avec backlog priorisé et planning poker ; GitHub (code, issues, Project) ; wiki ; fichier Excel de suivi des heures.
- **Pour améliorer notre productivité :** se fixer des créneaux de travail communs, signaler les blocages dès qu'ils apparaissent, et fusionner plus souvent de petites pull requests.
---

## Sprint 3 — 19 octobre au 10 novembre 2026

**Objectif :** capture photo dans l'app et premières étapes du moteur d'analyse (photos de référence, prétraitement, signatures).

### A. Sprint Planning Meeting — *Responsable : Stéfan Troch*
- **Date, heure, durée, présents :** 19/10/2026, 14h00, 1h30. Présents : Gregory, Gaspard, Benjamin, Lucas et moi-même.
- **US choisies :** US09 (3), US10 (5), US15 (5), US16 (5), US17 (8), US06 (5), US28 (5), US37 (5) → **41 points**
- **Déroulement :** relecture de l'objectif, puis estimation des US au planning poker. Le sprint dure exceptionnellement 3 semaines, donc on a pris plus de points que d'habitude.
- **Désaccords :** l'US17 allait de 3 à 13 au premier tour. Après discussion, on s'est mis d'accord sur 8. L'US37 a été gardée en dernière priorité.

### B. Daily Scrum — *Responsable :  Stéfan Troch*
- Environ 3 dailies par semaine, 15 minutes : ce que j'ai fait, ce que je vais faire, ce qui me bloque.
- Problème de permissions caméra en semaine 1, résolu rapidement.
- Retard sur l'US17 en semaine 3 : deux membres sont venus aider, et l'US37 a été décalée en fin de sprint.

### C. Sprint Review — *Responsable : Stéfan TROCH*
- **Date :** 10/11/2026.
- **Démo :**
  - Création de compte, connexion et déconnexion (US05, US06) depuis Expo Go.
  - Prise de photo dans l'app (US09).
  - Service de reconnaissance FastAPI : `/predict` renvoie l'espèce et son score (US19).
  - Modèle ResNet18 entraîné sur nos 5 espèces (lion, tigre, girafe, zèbre, éléphant d'Afrique) : **89,05 %** de bonnes réponses sur le jeu de test (122 images sur 137), 86,86 % en validation (US16).
  - CI sur les pull requests vers `dev` et `main` : tests du front et de l'API (US37).
- **Avis du client :** [à compléter]

**Bilan des US du sprint**

| US | Titre | Pts | Résultat |
| --- | --- | --- | --- |
| US09 | Prendre une photo | 3 | ✅ Validée |
| US16 | Entraîner le modèle de reconnaissance | 5 | ✅ Validée |
| US37 | CI sur les pull requests | 5 | ✅ Validée (PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134), 09/11) |
| US06 | Connexion et déconnexion | 5 | ⏳ PR [#135](https://github.com/stefantroch/Projet_integration_groupe_66/pull/135) fusionnée dans `dev`, issue encore ouverte : critères à vérifier |
| US15 | Constituer le dataset | 5 | ↪ Reportée au S4 : la girafe n'a que 113 images sur les 200 visées |
| US10 | Importer une photo de la galerie | 5 | ↪ Reportée au S4 |
| US28 | Remplir le référentiel (seed) | 5 | ↪ Non démarrée, reportée au S4 |
| US17 | Signatures des photos de référence | 8 | ✖ Abandonnée : moteur OpenCV remplacé par le modèle IA (révision du backlog du 05/11) |

**Livré en avance (prévu au S4, non compté dans la vélocité) :** US19 — service FastAPI (3 pts) et US46 — sécuriser les machines (3 pts, fermée à la review).

**Décisions prises en review**
- **US14 :** Grégory et Lucas valident ensemble les 5 animaux intégrés dans l'app. Ils doivent correspondre aux 5 classes du modèle et au seed (US28).
- **Badges (US33, US34, US36) :** restent en cours au S4. La PR [#133](https://github.com/stefantroch/Projet_integration_groupe_66/pull/133) apporte la liste des badges, la progression globale et l'écran « Succès », mais pas encore l'attribution automatique, la progression par famille ni l'administration des badges. Retour détaillé en commentaire de la PR.
- **Élément électronique :** l'équipe choisit la **borne d'enclos** (option B) : une borne ESP32 avec écran, LED et buzzer réagit quand l'animal de son enclos est capturé. Nouvel epic [E10](https://github.com/stefantroch/Projet_integration_groupe_66/issues/140) : [US49](https://github.com/stefantroch/Projet_integration_groupe_66/issues/137) au S4, [US50](https://github.com/stefantroch/Projet_integration_groupe_66/issues/138) et [US51](https://github.com/stefantroch/Projet_integration_groupe_66/issues/139) au S5.
- **Planning :** les milestones sont recalées sur les dates réelles (S4 jusqu'au 24/11, S5 jusqu'au 06/12).

### D. Sprint Retrospective — *Responsable :  Stéfan Troch*
- **Vélocité prévue / réalisée :** 41 / **13** (US09, US16, US37). Sans US17, abandonnée suite au changement de moteur, l'engagement réel était de 33 points.
- **Point de contrôle :** 13 < 35, les bonus du sprint 6 (US44, US48) sont mis en attente.
- **Positif :**
  - La partie la plus risquée avance bien : le modèle IA est entraîné, évalué et servi par une API.
  - La CI est en place sur les pull requests.
  - L'infra a pris de l'avance (US46 terminée, US19 livrée).
- **À améliorer :**
  - Les grosses PR ont été fusionnées le dernier jour (#134, #135 et #136 le 09/11), ce qui laisse peu de temps pour tester et valider.
  - Les fusions se font vers `dev`, donc les `Closes #…` ne ferment pas les issues automatiquement et le tableau prend du retard.
  - Certaines US n'avaient pas d'assigné (US15, US16) jusqu'à la review.
  - L'estimation du sprint reposait sur l'ancien backlog (moteur OpenCV).
- **Actions :**
  - Chaque US est assignée dès le planning.
  - On fait de petites PR tout au long du sprint.
  - On ferme l'issue à la main lors de la fusion dans `dev`.
  - On fusionne `dev` dans `main` à chaque fin de sprint.
  - Au S4, on traite d'abord le chemin critique (US28 → US11 → US20 → US22).
---

## Sprint 4 — 11 au 24 novembre 2026

**Objectif :** la photo est identifiée de bout en bout (seed, service IA, seuil, `POST /api/captures`), la collection s'affiche, l'infra 2 machines est sécurisée et en HTTPS.

### A. Sprint Planning Meeting — *Responsable : Grégory LY*
- **US prévues :** US28 (3), US14 (2), US11 (5), US20 (5), US22 (3), US45 (3), US04 (5), US49 (5) + reports du S3 : US10 (2), US15 (3) → **36 points** (US19 et US46 terminées au S3)
- **[À COMPLÉTER]**

### B. Daily Scrum — *Responsable : Gildas KOCKEROLS*
**[À COMPLÉTER]**

### C. Sprint Review — *Responsable : Gaspard MUNGUIA COCA*
**[À COMPLÉTER]**

### D. Sprint Retrospective — *Responsable : Lucas DESBEEK*
- **Vélocité prévue / réalisée :** 36 / **[À COMPLÉTER]**
- **[À COMPLÉTER]**

---

## Sprint 5 — 25 novembre au 6 décembre 2026

**Objectif :** MVP complet : nouvel animal, déjà vu, échec, fiche, mes photos, badges ; IA sur la machine Linux, déploiement continu, supervision.

### A. Sprint Planning Meeting — *Responsable : Benjamin JUNION*
- **US prévues :** US12 (5), US42 (3), US13 (3), US34 (5), US26 (3), US23 (3), US47 (3), US38 (5), US39 (3), US50 (2), US51 (3) → **38 points**
- **[À COMPLÉTER]**

### B. Daily Scrum — *Responsable : Stéfan TROCH*
**[À COMPLÉTER]**

### C. Sprint Review — *Responsable : Lucas DESBEEK*
**[À COMPLÉTER]**

### D. Sprint Retrospective — *Responsable : Gaspard MUNGUIA COCA*
- **Vélocité prévue / réalisée :** 38 / **[À COMPLÉTER]**
- **[À COMPLÉTER]**

---

## Sprint 6 — 7 au 13 décembre 2026

**Objectif :** application complète, bonus si le temps le permet, préparation de la présentation. Gel des fonctionnalités le vendredi 11 décembre, répétition le 14, présentation le 15.

### A. Sprint Planning Meeting — *Responsable : Gildas KOCKEROLS*
- **US prévues :** US24 (2), US08 (3), US43 (3), US33 (3), US36 (5), US40 (5) → **21 points**, + bonus si le temps le permet : US44 (5), US48 (5)
- **[À COMPLÉTER]**

### B. Daily Scrum — *Responsable : Grégory LY*
**[À COMPLÉTER]**

### C. Sprint Review — *Responsable : Benjamin JUNION*
**[À COMPLÉTER]**

### D. Sprint Retrospective — *Responsable : Stéfan TROCH*
- **Vélocité prévue / réalisée :** 21 / **[À COMPLÉTER]**
- **[À COMPLÉTER]**
