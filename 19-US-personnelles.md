# 19. US personnelles et vidéos

Chaque étudiant réalise **seul** une US (ou deux combinées) propre au projet, présentée dans une vidéo de ~5 min (Teams).

## Attribution

| Étudiant | US perso | Backlog | Vidéo |
| --- | --- | --- | --- |
| Stéfan TROCH | US37 — CI sur les pull requests | [#107](https://github.com/stefantroch/Projet_integration_groupe_66/issues/107) · PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134) | [Teams](https://ephec.sharepoint.com/:v:/r/sites/2026T3042Projetdintgration-G6-Animaux/Documents%20partages/US-37-Perso-Stefan-TrochV2.mp4?d=w50fac24095af4afaaf3b32d72acf5dea&csf=1&web=1&e=CckCMU) |
| Benjamin JUNION | US09 — Prendre une photo | | [YouTube](https://youtu.be/ASc909gQAn4) |
| Grégory LY | US19 — Service de reconnaissance (FastAPI) | | [Teams](https://ephec.sharepoint.com/:v:/r/sites/2026T3042Projetdintgration-G6-Animaux/Documents%20partages/Enregistrement%20de%20l%E2%80%99e%CC%81cran%202026-11-08%20a%CC%80%2016.00.01.mov?d=wcfd6ca7b4f644b58b19214afd5596df7&csf=1&web=1&e=SwkE5H) |
| Gildas KOCKEROLS | _À compléter_ | | |
| Gaspard MUNGUIA COCA | US02 — Environnement local Docker Compose | | |
| Lucas DESBEEK | US33, US34, US36 — Badges | | |

**Encore libres :** US16 + US20 (modèle), US11 + US12 (identifier et débloquer), US38 (déploiement continu), US45 + US47 (2 machines), US22 + US26 (collection et fiche), US40 (sauvegardes).

## Contenu de la vidéo (dans l'ordre)

1. Démo de l'US qui fonctionne
2. L'US dans le backlog
3. Ses tâches dans le gestionnaire
4. Ses commits
5. Explication technique (schémas, code, API, base, config)
6. Ce qui a été mis en place pour tester

US trop petite : en combiner deux. Tâche technique possible à la place d'une US, avec l'accord du professeur.

---

## Stéfan TROCH — US37 : CI sur les pull requests

> *En tant que développeur, je veux que chaque PR soit vérifiée automatiquement afin de ne pas casser `main`.*
> E9 · prio M · 5 pts · S3 · tâche technique

| Étape | Montré |
| --- | --- |
| 1. Démo | PR vers `dev` avec une erreur de lint : check rouge, *Merge* bloqué. Après correction, 3 jobs verts, fusion autorisée. |
| 2. Backlog | Issue [#107](https://github.com/stefantroch/Projet_integration_groupe_66/issues/107) : description, critères, prérequis (US01, US02) |
| 3. Tâches | Tâches de l'issue, carte *Done* dans le Project |
| 4. Commits | Branche `feature/us37-ci`, PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134) |
| 5. Technique | `ci.yml` : déclencheurs, 3 jobs parallèles, PostgreSQL, cache, ruleset ([12. DevOps](12-DevOps-CICD)) |
| 6. Tests | Lint, unitaires, intégration sur vraie base, types ([9. Testing](09-Testing)) |
