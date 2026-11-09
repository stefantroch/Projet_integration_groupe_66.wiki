# 9. Testing

## Stratégie

| Niveau | Quoi | Outil | Lancé | État |
| --- | --- | --- | --- | --- |
| Analyse statique | Lint et cohérence des types | oxlint (API) · Expo/ESLint + `tsc --noEmit` (app) | À chaque PR (CI) | ✅ En place |
| A. Unitaires | Modules et services NestJS (animaux, badges…), puis règles des badges | Vitest (API) · pytest (service IA) | À chaque PR (CI) | ✅ API · 🔄 à étendre |
| Couverture | Pourcentage de code testé | `vitest --coverage` · `pytest-cov` | À chaque PR | 🔄 Prévu |
| B. Intégration | API + base PostgreSQL réelle ; API ↔ service IA (simulé, puis réel) | `node:test` + PostgreSQL dans la CI · vérification du chargement de l'API IA | À chaque PR (CI) | ✅ Authentification · 🔄 captures |
| C. End-to-end | Parcours complet dans l'app : photo → nouvel animal → collection → fiche | Maestro **[À VALIDER]** | Avant chaque review | 🔄 Prévu |
| D. Physiques | Vraies photos prises sur le terrain, sur Android et iPhone | Manuel, checklist | Fin de chaque sprint | 🔄 Prévu |
| Modèle IA | Précision top 1 / top 3 sur le jeu de test ; fausses acceptations sur un jeu hors catalogue | Script `evaluate.py` (US20) | À chaque nouvelle version du modèle | 🔄 Prévu |

**Objectif de couverture :** 60 % sur l'API et le service IA d'ici la fin du projet.

## Tests automatiques dans la CI (US37)

À chaque pull request vers `dev` ou `main`, GitHub Actions lance 3 jobs en parallèle ; la fusion vers `dev` est bloquée si l'un d'eux échoue. Détail du pipeline : page [12. DevOps, CI/CD](12-DevOps-CICD).

| Partie | Ce qui est vérifié |
| --- | --- |
| API (`backend/`) | Lint oxlint, tests unitaires Vitest, test d'intégration de l'authentification sur PostgreSQL |
| App (`frontend/my-app/`) | Lint Expo/ESLint, vérification des types TypeScript |
| Service IA (`ai-recognition/`) | Installation des dépendances (PyTorch CPU), chargement de l'API FastAPI |

**[À COMPLÉTER : capture d'un pipeline vert]**

## A. Tests unitaires et couverture

Fichiers `*.spec.ts` dans `backend/src/`, lancés par `npm run test` (Vitest) :

| Fichier | Vérifie |
| --- | --- |
| `app/app.controller.spec.ts` | Le contrôleur principal répond |
| `animaux/animaux.controller.spec.ts` · `animaux.service.spec.ts` | Le module animaux s'instancie avec ses dépendances |
| `badges/badges.controller.spec.ts` · `badges.service.spec.ts` | Le module badges s'instancie avec ses dépendances |

Ces tests seront complétés avec la logique métier (attribution des badges, limite de 5 photos par animal…) au fil des sprints.
**[À COMPLÉTER : capture du rapport de couverture (`npm run test:cov`)]**

## B. Tests d'intégration

**Authentification** — `backend/test/auth.integration.mjs`, lancé par `npm run test:auth` (en local et dans la CI) :

1. crée une base PostgreSQL temporaire (jamais la base de l'application) ;
2. applique les migrations Prisma et Better Auth ;
3. inscrit un utilisateur et vérifie qu'il est bien créé dans la table `utilisateur`, sans mot de passe en clair ;
4. vérifie la connexion par mot de passe et la session ;
5. vérifie qu'une requête venant d'une origine non autorisée est refusée (403) ;
6. supprime la base temporaire.

**API ↔ service IA :** **[À COMPLÉTER avec US11/US19]**

## C. Tests end-to-end
**[À COMPLÉTER]**

## D. Tests physiques

| Date | Téléphone | Scénario | Résultat |
| --- | --- | --- | --- |
| **[À COMPLÉTER]** | | Photo d'un pigeon en extérieur, lumière naturelle | |

## Évaluation du modèle de reconnaissance

| Version | Date | Top 1 | Top 3 | Temps moyen | Remarques |
| --- | --- | --- | --- | --- | --- |
| v1 | **[À COMPLÉTER]** | | | | |

Objectif **[À COMPLÉTER avec US20]** : précision top 1 sur le jeu de test, et taux de fausses acceptations au seuil de confiance choisi.

## E. Bilan
**[À COMPLÉTER en fin de projet : tests réalisés, quand, comment, de quel type, votre point de vue]**
