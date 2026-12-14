# 9. Testing

## Stratégie

| Niveau | Quoi | Outil | Quand | État |
| --- | --- | --- | --- | --- |
| Statique | Lint, types | oxlint (API) · Expo ESLint + `tsc --noEmit` (app) | Chaque PR | ✅ |
| A. Unitaires | Modules NestJS | Vitest | Chaque PR | ✅ structure · ✖ règles métier |
| B. Intégration | API + vraie PostgreSQL (auth) ; API ↔ IA | `node:test` + PostgreSQL en CI ; manuel | Chaque PR | ✅ auth · manuel pour l'IA |
| C. End-to-end | Photo → nouvel animal → collection → fiche | Manuel (Maestro non mis en place) | Avant chaque review | ✅ manuel |
| D. Physiques | Vraies photos sur Android, iPhone et web | Manuel | Fin de sprint | ✅ |
| Modèle IA | Accuracy, précision, rappel, matrice de confusion | `evaluate.py` | Chaque version du modèle | ✅ v1 |

**CI :** 3 jobs à chaque PR, fusion bloquée si un échoue ([historique des runs](https://github.com/stefantroch/Projet_integration_groupe_66/actions/workflows/ci.yml)). Détail : [12. DevOps](12-DevOps-CICD).

## A. Unitaires

`backend/src/**/*.spec.ts`, lancés par `npm run test` (Vitest) :

| Fichier | Vérifie |
| --- | --- |
| `app/app.controller.spec.ts` | Le contrôleur principal répond |
| `animaux/*.spec.ts` | Le module animaux s'instancie |
| `badges/*.spec.ts` | Le module badges s'instancie |
| `photos/*.spec.ts` | Le module photos s'instancie |

Les règles métier (badges, limite de 5 photos, seuil) ne sont pas couvertes par des tests unitaires : elles sont vérifiées par les tests manuels (C et D). La couverture (`npm run test:cov`) n'est pas exigée en CI ; l'objectif de 60 % n'est pas atteint.

## B. Intégration

**Authentification** (`backend/test/auth.integration.mjs`, `npm run test:auth`, en CI) : base temporaire → migrations → inscription (mot de passe jamais en clair) → connexion et session → origine non autorisée refusée (403) → suppression de la base.

**API ↔ IA :** la CI vérifie que le service IA se charge (`import src.api`). L'appel réel `POST /predict` est testé à la main (Swagger et app) avec des photos de chaque espèce et des photos hors catalogue, qui doivent finir en « incertain ».

## C. End-to-end

Parcours rejoué à la main avant chaque review, sur le serveur de dev puis en prod : inscription → photo → « Nouvel animal ! » et trophée → collection → fiche → habitats → succès → quiz → profil.

## D. Physiques

| Sprint | Appareil | Scénario | Résultat |
| --- | --- | --- | --- |
| S3 | Android et iPhone (Expo Go) | Permission caméra refusée, annulation, photo prise | ✅ |
| S4 | iPhone | Envoi d'une photo à l'API | ✖ puis ✅ après correctif ([#153](https://github.com/stefantroch/Projet_integration_groupe_66/pull/153)) |
| S5 | Android, iPhone, web | Parcours complet : nouvel animal, déjà vu, échec | ✅ |
| S6 | Android, iPhone, web | Quiz (lecture audio, mode daltonien), admin, profil | ✅ |

## Évaluation du modèle

| Version | Date | Accuracy test | Validation | Remarques |
| --- | --- | --- | --- | --- |
| v1 (ResNet18) | 22/10/2026 | **89,05 %** (122/137) | 86,86 % | 5 espèces, sur CPU |

| Espèce | Précision | Rappel | F1 |
| --- | --- | --- | --- |
| Zèbre | 0,85 | 0,97 | 0,91 |
| Girafe | 1,00 | 0,82 | 0,90 |
| Éléphant d'Afrique | 1,00 | 0,93 | 0,97 |
| Lion | 0,88 | 0,93 | 0,90 |
| Tigre | 0,79 | 0,77 | 0,78 |

Le tigre est l'espèce la plus confondue (4 fois avec le lion, 3 fois avec le zèbre). Détail et matrice de confusion : `ai-recognition/README.md`.

**Seuil (US20, partielle) :** fixé à 0,6 (`RECOGNITION_MIN_SCORE`, configurable). Le taux de fausses acceptations sur des photos hors catalogue n'a pas été mesuré formellement.

## E. Bilan

- Ce qui protège vraiment le code : lint, types et intégration auth à chaque PR, fusion bloquée si un job échoue.
- Le reste repose sur des tests manuels réguliers sur de vrais téléphones.
- À faire en priorité si le projet continuait : tests unitaires des règles métier et un test d'intégration API ↔ IA en CI.
