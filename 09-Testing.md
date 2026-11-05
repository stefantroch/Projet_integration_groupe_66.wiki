# 9. Testing

## Stratégie

| Niveau | Quoi | Outil prévu | Lancé |
| --- | --- | --- | --- |
| A. Unitaires | Fonctions isolées : validation, services NestJS (captures, badges), règles des badges | Vitest (API) · Jest (mobile) · pytest (service IA) | À chaque PR (CI) |
| Couverture | Pourcentage de code testé | `jest --coverage` · `pytest-cov` | À chaque PR |
| B. Intégration | API + base de données réelle ; API ↔ service IA (simulé, puis réel) | Vitest + Supertest, base PostgreSQL de test dans la CI | À chaque PR |
| C. End-to-end | Parcours complet dans l'app : photo → nouvel animal → collection → fiche | Maestro **[À VALIDER]** | Avant chaque review |
| D. Physiques | Vraies photos prises sur le terrain, sur Android et iPhone | Manuel, checklist | Fin de chaque sprint |
| Modèle IA | Précision top 1 / top 3 sur le jeu de test ; fausses acceptations sur un jeu hors catalogue | Script `evaluate.py` (US20) | À chaque nouvelle version du modèle |

**Objectif de couverture :** **[À COMPLÉTER, par exemple 60 % sur l'API et le service IA]**

## A. Tests unitaires et couverture
**[À COMPLÉTER : résultats, capture du rapport de couverture]**

## B. Tests d'intégration
**[À COMPLÉTER]**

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
