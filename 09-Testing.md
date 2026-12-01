# 9. Testing

## Stratégie

| Niveau | Quoi | Outil | Quand | État |
| --- | --- | --- | --- | --- |
| Statique | Lint, types | oxlint (API) · Expo ESLint + `tsc --noEmit` (app) | Chaque PR | ✅ |
| A. Unitaires | Modules NestJS, puis règles des badges | Vitest (API) · pytest (IA) | Chaque PR | ✅ API · 🔄 à étendre |
| Couverture | % de code testé | `vitest --coverage` · `pytest-cov` | Chaque PR | 🔄 |
| B. Intégration | API + vraie PostgreSQL ; API ↔ IA | `node:test` + PostgreSQL en CI | Chaque PR | ✅ auth · 🔄 captures |
| C. End-to-end | Photo → nouvel animal → collection → fiche | Maestro _(à valider)_ | Avant chaque review | 🔄 |
| D. Physiques | Vraies photos sur Android et iPhone | Manuel, checklist | Fin de sprint | 🔄 |
| Modèle IA | Top 1 / top 3, fausses acceptations hors catalogue | `evaluate.py` (US20) | Chaque version du modèle | 🔄 |

**Objectif de couverture :** 60 % sur l'API et l'IA.

**CI :** 3 jobs à chaque PR, fusion bloquée si un échoue. Détail : [12. DevOps](12-DevOps-CICD).
_À compléter : capture d'un pipeline vert._

## A. Unitaires et couverture

`backend/src/**/*.spec.ts`, lancés par `npm run test` :

| Fichier | Vérifie |
| --- | --- |
| `app/app.controller.spec.ts` | Le contrôleur principal répond |
| `animaux/animaux.controller.spec.ts` · `animaux.service.spec.ts` | Le module animaux s'instancie |
| `badges/badges.controller.spec.ts` · `badges.service.spec.ts` | Le module badges s'instancie |

À compléter avec la logique métier (badges, limite de 5 photos).
_À compléter : rapport de couverture (`npm run test:cov`)._

## B. Intégration

**Authentification** (`backend/test/auth.integration.mjs`, `npm run test:auth`) : base temporaire → migrations → inscription (mot de passe jamais en clair) → connexion et session → origine non autorisée refusée (403) → suppression de la base.

**API ↔ IA :** _à compléter (US11, US19)._

## C. End-to-end

_À compléter_

## D. Physiques

| Date | Téléphone | Scénario | Résultat |
| --- | --- | --- | --- |
| _À compléter_ | | | |

## Évaluation du modèle

| Version | Date | Top 1 | Top 3 | Temps moyen | Remarques |
| --- | --- | --- | --- | --- | --- |
| v1 | Sprint 3 | 89,05 % (test) | | | 5 espèces, 122/137 ; 86,86 % en validation |

Objectif (US20) : _à compléter_ (top 1 et taux de fausses acceptations au seuil choisi).

## E. Bilan

_À compléter en fin de projet._
