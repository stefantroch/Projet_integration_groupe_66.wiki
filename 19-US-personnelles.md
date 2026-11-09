# 19. US personnelles et vidéos

Chaque étudiant réalise **seul** une US (ou deux combinées) spécifique au projet, intéressante, assez prioritaire pour être faite tôt, et présentée dans une vidéo d'environ 5 minutes (enregistrée avec Teams).

## Attribution

| Étudiant | US perso | Lien backlog | Vidéo (Teams) |
| --- | --- | --- | --- |
| Stéfan TROCH | **CI sur les pull requests (US37)** — tâche technique | [#107](https://github.com/stefantroch/Projet_integration_groupe_66/issues/107) · PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134) · [doc CI](12-DevOps-CICD) | **[lien teams](https://ephec.sharepoint.com/:v:/r/sites/2026T3042Projetdintgration-G6-Animaux/Documents%20partages/[US-37-Perso-Stefan-TrochV2.mp4](https://ephec.sharepoint.com/:v:/r/sites/2026T3042Projetdintgration-G6-Animaux/Documents%20partages/US-37-Perso-Stefan-TrochV2.mp4?d=w50fac24095af4afaaf3b32d72acf5dea&csf=1&web=1&e=CckCMU)?d=w50fac24095af4afaaf3b32d72acf5dea&csf=1&web=1&e=CckCMU)** |
| Benjamin JUNION | **[US09] Prendre une photo** | |  **[lien YT](https://youtu.be/ASc909gQAn4)** |
| Grégory LY | **[US19] Service de reconnaissance (FastAPI)** | |**[lien Teams](https://ephec.sharepoint.com/:v:/r/sites/2026T3042Projetdintgration-G6-Animaux/Documents%20partages/Enregistrement%20de%20l%E2%80%99e%CC%81cran%202026-11-08%20a%CC%80%2016.00.01.mov?d=wcfd6ca7b4f644b58b19214afd5596df7&csf=1&web=1&e=SwkE5H)** |
| Gildas KOCKEROLS | **[À COMPLÉTER]** | | |
| Gaspard MUNGUIA COCA | **Environnement local Docker Compose (US02)** | | |
| Lucas DESBEEK | **US33 US34 US36** | | |

## US candidates (proposition)

Choisies parce qu'elles sont propres à Capturama, mobilisent des compétences variées et sont planifiées tôt. Les US génériques (connexion, profil) sont exclues.

| Candidate | Sprint | Pts | Compétences démontrées |
| --- | --- | --- | --- |
| US09 + US10 — Capture photo et import depuis la galerie | S3 | 3 + 5 | Mobile, permissions, compression d'image, upload, suppression EXIF |
| US16 + US20 — Entraîner et évaluer le modèle | S3–S4 | 5 + 5 | Transfer learning, métriques, seuil de confiance |
| US11 + US12 — Identifier et débloquer un animal | S4–S5 | 5 + 5 | Intégration app ↔ API ↔ service IA, transaction, stockage des photos |
| US34 — Badges automatiques | S5 | 5 | Moteur de règles, tests unitaires |
| US38 — Déploiement continu sur Proxmox | S4 | 8 | CI/CD, Docker, registry, SSH, retour arrière *(tâche technique : à valider)* |
| US45 + US47 — Architecture 2 machines et IA déportée | S4–S5 | 3 + 3 | Réseau, pare-feu, répartition de charge |
| US22 + US26 — Collection et fiche | S4–S5 | 3 + 3 | Écran principal de l'app, API, base de données |
| US40 — Sauvegardes et restauration | S6 | 5 | Scripts, cron, vzdump, test de restauration |

**Attention :** les US à 8 points sont lourdes pour une seule personne. Si elles sont choisies en US perso, prévoyez-le dans la vélocité du sprint.

## Contenu attendu de chaque vidéo

Dans cet ordre :

1. Une démo de l'US qui fonctionne dans le projet
2. L'US bien décrite dans le backlog
3. Les tâches de l'US dans le gestionnaire de tâches
4. Les commits liés à l'US
5. Une explication technique détaillée (schémas, code front et back, API, base de données, configuration…)
6. Ce qui a été mis en place pour tester

**Cas particuliers :** si une US est trop petite, on peut en combiner deux. Si le projet comporte surtout des tâches techniques intéressantes, on peut en prendre une à la place d'une US (à valider avec le professeur), décrite comme une US.

---

## Stéfan TROCH — US37 : CI sur les pull requests

> *En tant que développeur, je veux que chaque pull request soit vérifiée automatiquement afin de ne pas casser `main`.*
> Epic E9 · Priorité M · 5 points · Sprint 3 · tâche technique

| Étape de la vidéo | Ce qui est montré |
| --- | --- |
| 1. Démo | Une PR vers `dev` avec une erreur de lint : le check passe au rouge et le bouton *Merge* est bloqué. Après la correction, les 3 jobs repassent au vert et la fusion est autorisée. |
| 2. Backlog | Issue [#107](https://github.com/stefantroch/Projet_integration_groupe_66/issues/107) : description, critères de validation, prérequis (US01, US02) |
| 3. Tâches | Liste de tâches de l'issue et carte *Done* dans le GitHub Project |
| 4. Commits | Branche `feature/us37-ci`, fusionnée par la PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134) (commits `feature/CI-US37 …`) |
| 5. Technique | `.github/workflows/ci.yml` : déclencheur, 3 jobs en parallèle, service PostgreSQL, cache npm/pip, ruleset GitHub qui rend les checks obligatoires. Détail sur la page [12. DevOps, CI/CD](12-DevOps-CICD). |
| 6. Tests | Ce que la CI exécute à chaque PR : lint, tests unitaires, test d'intégration avec une vraie base, vérification des types. Détail sur la page [9. Testing](09-Testing). |
