# 5. Sprints

Sprints de 2 semaines (3 pour le S3). Vélocité visée : ~40 points par sprint dès le S3. Pas de client réel ([1. Client](01-Client)) : les reviews se font en équipe.

## Responsables des rapports

Répartition prévue (chaque étudiant rédige au moins 3 rapports, sur 3 aspects différents). Au S2, la rétro a été rédigée par Stéfan TROCH ; au S3, il a rédigé les quatre rapports. Les rapports de Gildas KOCKEROLS n'ont pas été rendus.

| Sprint | A. Planning | B. Daily | C. Review | D. Rétro |
| --- | --- | --- | --- | --- |
| S2 | Stéfan TROCH | Benjamin JUNION | Grégory LY | Gildas KOCKEROLS |
| S3 | Gaspard MUNGUIA COCA | Lucas DESBEEK | Stéfan TROCH | Benjamin JUNION |
| S4 | Grégory LY | Gildas KOCKEROLS | Gaspard MUNGUIA COCA | Lucas DESBEEK |
| S5 | Benjamin JUNION | Stéfan TROCH | Lucas DESBEEK | Gaspard MUNGUIA COCA |
| S6 | Gildas KOCKEROLS | Grégory LY | Benjamin JUNION | Stéfan TROCH |

## Rôles Scrum

| Rôle | S2 | S3 | S4 | S5 | S6 |
| --- | --- | --- | --- | --- | --- |
| Product Owner | Stéfan TROCH | Stéfan TROCH | Stéfan TROCH | Stéfan TROCH | Stéfan TROCH |
| Scrum Master | Stéfan TROCH | Stéfan TROCH | Stéfan TROCH | Stéfan TROCH | Stéfan TROCH |
| Développement | Les autres membres | Les autres membres | Les autres membres | Les autres membres | Les autres membres |

---

## Sprint 1 — 22 septembre au 6 octobre 2026

Brainstorming. Trois idées étudiées :
1. Gestion et réservation de locaux
2. Identification d'animaux par leurs sons
3. **Retenue :** identification d'un animal sur photo, avec fiche et badges. App éducative et ludique.

---

## Sprint 2 — 7 au 20 octobre 2026

**Objectif :** que tout le monde puisse travailler (dépôt, Docker local, serveur, espèces, inscription).

### A. Planning — *Stéfan TROCH*
- **Quand :** 13/10/2026, 14h00
- **US :** US01 (2), US02 (5), US14 (2), US05 (3), US03 (5) → **17 pts**
- **Déroulement :** backlog entièrement repris avant le sprint (9 epics, 41 US, priorisées et estimées). Planning poker, étalon US05 = 3. US de fondation choisies pour paralléliser ensuite.
- **Désaccord :** l'estimation du moteur d'image sans IA. Le doute sur sa faisabilité s'est confirmé pendant le sprint.

### B. Daily — *Benjamin JUNION*
- **Outils :** Discord (messages, alertes de supervision), Teams (fichiers, vidéos), GitHub Project, branches et PR.
- **Rythme :** daily court les jours de cours communs (fait, à faire, blocages) ; message écrit les autres jours.
- **Blocages :** sessions de travail à plusieurs (surtout le déploiement) plutôt que d'attendre le daily.

### C. Review — *Grégory LY*
- **Démo :** dépôt structuré, Docker qui lance tout en une commande, création de compte, liste des espèces, premiers essais de reconnaissance (en avance).
- **Impact :** reconnaissance par un modèle d'IA existant entraîné sur nos données, au lieu d'un moteur maison. EPIC 4 à adapter.

### D. Rétrospective — *Stéfan TROCH*
- **Quand :** 15h45, tous présents
- **Vélocité :** 17 / 17 (le travail en avance sur l'IA n'est pas compté : US non terminées)
- **Positif :** toute l'équipe impliquée, fondations en place ; backlog, Project et wiki structurés ; avance sur l'IA, la partie la plus risquée.
- **Problèmes :**
  - Hébergement Proxmox plus long que prévu (accès aux VM, réseau, Docker).
  - Moteur de reconnaissance from scratch irréaliste (délais, compétences). Décision : modèle existant entraîné sur nos photos. Dataset et entraînement déjà faits, reste la doc et l'architecture.
  - Départ possible de Gildas KOCKEROLS ; il n'a finalement pas contribué au projet.
- **Actions :** baisser la vélocité (~5/6) ; adapter l'EPIC 4 et le cahier des charges ; documenter le déploiement dès qu'il marche.
- **Équipe :** bonne entraide, surtout sur le déploiement.
- **Méthodes et outils :** Scrum, planning poker, GitHub (code, issues, Project), wiki, Excel des heures.
- **Productivité :** créneaux de travail communs, signaler les blocages tôt, petites PR plus souvent.

---

## Sprint 3 — 19 octobre au 10 novembre 2026

**Objectif :** capture photo dans l'app et premières étapes du moteur d'analyse.

### A. Planning — *Stéfan TROCH*
- **Quand :** 19/10/2026, 14h00, 1h30. Présents : Grégory, Gaspard, Benjamin, Lucas, Stéfan.
- **US :** US09 (3), US10 (5), US15 (5), US16 (5), US17 (8), US06 (5), US28 (5), US37 (5) → **41 pts** (sprint de 3 semaines)
- **Désaccord :** US17 estimée de 3 à 13 au premier tour, accord sur 8. US37 en dernière priorité.

### B. Daily — *Stéfan TROCH*
- ~3 dailies de 15 min par semaine.
- Semaine 1 : permissions caméra, résolu vite.
- Semaine 3 : retard sur US17, deux membres en renfort, US37 décalée en fin de sprint.

### C. Review — *Stéfan TROCH*
- **Date :** 10/11/2026
- **Démo :**
  - Inscription, connexion, déconnexion depuis Expo Go (US05, US06)
  - Prise de photo (US09)
  - FastAPI `/predict` : espèce + score (US19)
  - ResNet18 sur 5 espèces (lion, tigre, girafe, zèbre, éléphant d'Afrique) : **89,05 %** en test (122/137), 86,86 % en validation (US16)
  - CI sur les PR vers `dev` et `main` (US37)

| US | Titre | Pts | Résultat |
| --- | --- | --- | --- |
| US09 | Prendre une photo | 3 | ✅ |
| US16 | Entraîner le modèle | 5 | ✅ |
| US37 | CI sur les pull requests | 5 | ✅ PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134) |
| US06 | Connexion et déconnexion | 5 | ⏳ PR [#135](https://github.com/stefantroch/Projet_integration_groupe_66/pull/135) fusionnée, critères à vérifier |
| US15 | Constituer le dataset | 5 | ↪ S4 (girafe : 113/200 images) |
| US10 | Importer depuis la galerie | 5 | ↪ S4 |
| US28 | Seed du référentiel | 5 | ↪ S4, non démarrée |
| US17 | Signatures des photos de référence | 8 | ✖ Abandonnée (moteur OpenCV remplacé) |

**En avance** (prévu S4, hors vélocité) : US19 FastAPI (3) et US46 sécuriser les machines (3).

**Décisions**
- **US14 :** Grégory et Lucas valident les 5 animaux, alignés sur les classes du modèle et le seed (US28).
- **Badges (US33, US34, US36) :** restent en cours au S4. La PR [#133](https://github.com/stefantroch/Projet_integration_groupe_66/pull/133) apporte la liste, la progression globale et l'écran Succès ; manquent l'attribution auto, la progression par famille et l'admin.
- **Électronique :** borne d'enclos (option B) : ESP32 avec écran, LED et buzzer, réagit quand son animal est capturé. Epic [E10](https://github.com/stefantroch/Projet_integration_groupe_66/issues/140) : [US49](https://github.com/stefantroch/Projet_integration_groupe_66/issues/137) au S4, [US50](https://github.com/stefantroch/Projet_integration_groupe_66/issues/138) et [US51](https://github.com/stefantroch/Projet_integration_groupe_66/issues/139) au S5.
- **Planning :** milestones recalées (S4 → 24/11, S5 → 06/12).

### D. Rétrospective — *Stéfan TROCH*
- **Vélocité :** 41 / **13** (US09, US16, US37). Hors US17 abandonnée, l'engagement réel était 33.
- **Point de contrôle :** 13 < 35 → bonus du S6 (US44, US48) en attente.
- **Positif :** modèle entraîné, évalué et servi par une API ; CI en place ; infra en avance (US46, US19).
- **À améliorer :**
  - Grosses PR fusionnées le dernier jour (#134, #135, #136 le 09/11) : peu de temps pour tester.
  - Fusions vers `dev` : les `Closes #…` ne ferment pas les issues, le tableau prend du retard.
  - US15 et US16 sans assigné jusqu'à la review.
  - Estimation basée sur l'ancien backlog (OpenCV).
- **Actions :**
  - Assigner chaque US dès le planning.
  - Petites PR tout au long du sprint.
  - Fermer l'issue à la main à la fusion dans `dev`.
  - Fusionner `dev` dans `main` en fin de sprint.
  - S4 : chemin critique d'abord (US28 → US11 → US20 → US22).

---

## Sprint 4 — 11 au 24 novembre 2026

**Objectif :** photo identifiée de bout en bout (seed, IA, seuil, `POST /api/captures`), collection affichée, infra 2 machines sécurisée en HTTPS.

### A. Planning — *Grégory LY*
- **US :** US28 (3), US14 (2), US11 (5), US20 (5), US22 (3), US45 (3), US04 (5), US49 (5) + reports S3 : US10 (2), US15 (3) → **36 pts**
- **Priorité :** chemin critique d'abord (US28 → US11 → US20 → US22), comme décidé à la rétro du S3.
- **Organisation :** chaque US assignée dès le planning ; infra (US45, US04) en parallèle du parcours de capture.

### B. Daily — *Gildas KOCKEROLS*
Non rendu.

### C. Review — *Gaspard MUNGUIA COCA*
- **Date :** 24/11/2026
- **Démo / livré :**
  - Import d'une photo depuis la galerie (US10)
  - Page collection : animaux débloqués en couleur, autres en silhouette (US22), fiche d'un animal (US26)
  - Page des habitats ([#146](https://github.com/stefantroch/Projet_integration_groupe_66/pull/146))
  - Badges : attribution automatique, écran Succès, configuration sans redéployer (US34, US43, US36)
  - Parcours complet photo → API → FastAPI → base : l'animal reconnu se débloque, photo et capture enregistrées dans une transaction ([#149](https://github.com/stefantroch/Projet_integration_groupe_66/pull/149), [#152](https://github.com/stefantroch/Projet_integration_groupe_66/pull/152)), bouton « Reconnaître » sur l'écran de capture ([#150](https://github.com/stefantroch/Projet_integration_groupe_66/pull/150))
  - Seuil de confiance configurable, 60 % par défaut (`RECOGNITION_MIN_SCORE`)
  - HTTPS via reverse proxy (US04), architecture des 2 machines (US45)
  - Déploiement automatique du serveur de dev après une CI verte, avec sauvegarde SQL et migrations ([#145](https://github.com/stefantroch/Projet_integration_groupe_66/pull/145))

| US | Titre | Pts | Résultat |
| --- | --- | --- | --- |
| US28 | Seed du référentiel | 3 | ✅ |
| US14 | Liste des espèces partagée | 2 | ✅ |
| US10 | Importer depuis la galerie | 2 | ✅ |
| US22 | Afficher ma collection | 3 | ✅ |
| US45 | Architecture des 2 machines | 3 | ✅ |
| US04 | HTTPS via reverse proxy | 5 | ✅ |
| US11 | Envoyer la photo et identifier l'animal | 5 | ⏳ Code fusionné le 24/11 (#152, [#153](https://github.com/stefantroch/Projet_integration_groupe_66/pull/153) pour l'iPhone), critères à vérifier → S5 |
| US20 | Évaluer le modèle, fixer le seuil | 5 | ↪ S5 : seuil en place, évaluation à faire |
| US15 | Constituer le dataset | 3 | ↪ S5 |
| US49 | Borne : réagir à une capture | 5 | ↪ S5 |

**En avance** (hors vélocité) : US26 (3), US34 (5), US36 (5), US43 (3) → 16 pts. Déblocage automatique (US12) codé dans #152, en revue.

**Décisions**
- US11, US15, US20 et US49 passent au S5 : charge S5 = 30 pts restants + 18 reportés = **48 pts**.
- US11 et US12 en revue : vérifier les critères d'acceptation et tester sur iPhone avant de fermer.
- S6 allégé à 13 pts (US36 et US43 déjà faites).

**Points d'attention**
- 7 PR fusionnées le dernier jour (24/11), comme au S3.
- `dev` toujours pas fusionné dans `main` (PR [#154](https://github.com/stefantroch/Projet_integration_groupe_66/pull/154) fermée sans fusion).

### D. Rétrospective — *Lucas DESBEEK*
- **Vélocité :** 36 / **18** (US28, US14, US10, US22, US45, US04), + 16 pts livrés en avance
- **Positif :** la collection, les fiches et les badges sont arrivés en avance ; HTTPS et architecture des machines en place.
- **À améliorer :** encore 7 PR fusionnées le dernier jour ; US11 et US12 fusionnées sans critères vérifiés ; `dev` toujours pas fusionné dans `main`.
- **Actions :** tester sur iPhone avant de fermer une US ; première fusion `dev` → `main` au S5.

---

## Sprint 5 — 25 novembre au 6 décembre 2026

**Objectif :** MVP complet (nouvel animal, déjà vu, échec, fiche, mes photos, badges), IA sur la machine Linux, déploiement continu, supervision.

### A. Planning — *Benjamin JUNION*
- **US :** US12 (5), US42 (3), US13 (3), US34 (5), US26 (3), US23 (3), US47 (3), US38 (5), US39 (3), US50 (2), US51 (3) → **38 pts**
- **Reports du S4 :** US11, US15, US20, US49 → charge réelle ~48 pts
- **Priorité :** finir le parcours de capture (US11, US12, US42, US13), puis la mise en production (US47, US38, US39) ; la borne (US49–51) passe après.

### B. Daily — *Stéfan TROCH*

**01/12/2026**
- Quelques soucis avec l'outil IA, réglés.
- Nouvelle DA de l'app : thème sombre, police Sora ([#155](https://github.com/stefantroch/Projet_integration_groupe_66/pull/155)), animation de capture ([#157](https://github.com/stefantroch/Projet_integration_groupe_66/pull/157)).
- Badges OK.
- Seed de la base enrichi ([#158](https://github.com/stefantroch/Projet_integration_groupe_66/pull/158)).
- Déploiement en cours.

### C. Review — *Lucas DESBEEK*
- **Livré :**
  - Parcours complet vérifié : photo → IA → déblocage ou « déjà vu » ou échec (US11, US12, US13), dataset finalisé (US15)
  - IA sur sa propre VM (US47), déploiement continu dev et prod (US38, PR [#168](https://github.com/stefantroch/Projet_integration_groupe_66/pull/168)), supervision Uptime Kuma (US39, PR [#162](https://github.com/stefantroch/Projet_integration_groupe_66/pull/162))
  - Nouvelle DA thème sombre ([#155](https://github.com/stefantroch/Projet_integration_groupe_66/pull/155)), animation de capture ([#157](https://github.com/stefantroch/Projet_integration_groupe_66/pull/157)), images réalistes ([#160](https://github.com/stefantroch/Projet_integration_groupe_66/pull/160)), photos Cloudinary ([#170](https://github.com/stefantroch/Projet_integration_groupe_66/pull/170))
  - Première fusion `dev` → `main` ([#173](https://github.com/stefantroch/Projet_integration_groupe_66/pull/173), 08/12)
- **Reporté :** US42, US23 au S6 ; borne E10 non commencée.

### D. Rétrospective — *Gaspard MUNGUIA COCA*
- **Vélocité :** 38 / **27** (US11, US12, US13, US15, US38, US39, US47)
- **Positif :** parcours complet vérifié, IA sur sa propre VM, déploiement continu et supervision en place, nouvelle DA.
- **À améliorer :** US42 et US23 reportées ; borne d'enclos jamais commencée ; première fusion `dev` → `main` seulement le 08/12.
- **Actions S6 :** finir US42, geler le code le 11/12, garder du temps pour la présentation.

---

## Sprint 6 — 7 au 13 décembre 2026

**Objectif :** app complète, bonus si possible, préparation de la présentation. Gel le vendredi 11/12, répétition le 14, présentation le 15.

### A. Planning — *Gildas KOCKEROLS*
Non rendu. US prévues : US24 (2), US08 (3), US43 (3), US33 (3), US36 (5), US40 (5) → **21 pts** + bonus : US44 (5), US48 (5).

### B. Daily — *Grégory LY*
- Sprint court (une semaine avant le gel du 11/12) : quiz, espace admin, profil et accessibilité menés en parallèle.
- Blocages : images des badges absentes en prod ([#181](https://github.com/stefantroch/Projet_integration_groupe_66/pull/181), [#183](https://github.com/stefantroch/Projet_integration_groupe_66/pull/183)) et page web vide ([#188](https://github.com/stefantroch/Projet_integration_groupe_66/pull/188)), corrigés avant le gel.

### C. Review — *Benjamin JUNION*
- **Date :** 11/12/2026 (gel du code)
- **Livré :**
  - Limite de 5 photos par animal (US42)
  - Trophée « Explorateur débutant » à la première capture ([#175](https://github.com/stefantroch/Projet_integration_groupe_66/pull/175)), bouton retour sur la capture ([#176](https://github.com/stefantroch/Projet_integration_groupe_66/pull/176))
  - **Quiz** facile et difficile ([#178](https://github.com/stefantroch/Projet_integration_groupe_66/pull/178), [#182](https://github.com/stefantroch/Projet_integration_groupe_66/pull/182)), rendu accessible : « Vrai » / « Faux » écrit, couleurs pour daltoniens, lecture audio ([#187](https://github.com/stefantroch/Projet_integration_groupe_66/pull/187))
  - **Espace administrateur** : liste et suppression des profils, tout débloquer pour la démo ([#179](https://github.com/stefantroch/Projet_integration_groupe_66/pull/179))
  - **Profil** : changer de pseudo et de mot de passe ([#180](https://github.com/stefantroch/Projet_integration_groupe_66/pull/180))
  - Accessibilité (mode daltonien, animations réduites, WCAG) et sobriété numérique ([#185](https://github.com/stefantroch/Projet_integration_groupe_66/pull/185))
  - Correctifs : images des badges ([#181](https://github.com/stefantroch/Projet_integration_groupe_66/pull/181), [#183](https://github.com/stefantroch/Projet_integration_groupe_66/pull/183)), page web vide ([#188](https://github.com/stefantroch/Projet_integration_groupe_66/pull/188))
- **Pas fait :** US23, US24 (galerie de mes photos), US33 (progression par famille), suppression de son propre compte (US08), borne E10.
- **Choix :** aucune migration de base après le déploiement : l'admin passe par une liste d'e-mails et les habitats sont définis dans le code.

### D. Rétrospective — *Stéfan TROCH*
- **Vélocité :** 21 / ~19 (US42 + bonus US35, US29/US32)
- **Bilan du projet :** MVP livré (photo → IA → déblocage → collection → fiche → badges) avec quiz, admin et accessibilité en plus ; la borne et la galerie de mes photos ne sont pas faites.
- **Ce qu'on referait :** fusionner plus souvent dans `main`, des PR plus petites et réparties sur le sprint, des tests métier automatisés.
