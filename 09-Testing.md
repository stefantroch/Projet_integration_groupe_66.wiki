# 9. Testing

## Stratégie

| Niveau | Quoi | Outil prévu | Lancé |
| --- | --- | --- | --- |
| A. Unitaires | Fonctions isolées : validation, services NestJS, prétraitement et calcul de signatures | Jest (API, admin, mobile) · pytest (moteur) | À chaque PR (CI) |
| Couverture | Pourcentage de code testé | `jest --coverage` · `pytest-cov` | À chaque PR |
| B. Intégration | API + base de données réelle ; API ↔ moteur | Jest + Supertest, base PostgreSQL de test dans la CI | À chaque PR |
| C. End-to-end | Parcours complet dans l'app : photo → top 3 → Pokédex | Maestro **[À VALIDER]** | Avant chaque review |
| D. Physiques | Vraies photos prises sur le terrain, sur Android et iPhone | Manuel, checklist | Fin de chaque sprint |
| Moteur | Taux de réussite top 1 / top 3 sur le jeu de test | Script `evaluate.py` (US20) | À chaque nouvelle version du moteur |

**Objectif de couverture :** **[À COMPLÉTER, par exemple 60 % sur l'API et le moteur]**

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

## Évaluation du moteur d'analyse

| Version | Date | Top 1 | Top 3 | Temps moyen | Remarques |
| --- | --- | --- | --- | --- | --- |
| v1 | **[À COMPLÉTER]** | | | | |

Objectif : la bonne espèce dans le top 3 pour au moins 50 % des photos du jeu de test, sans analyse externe.

## E. Bilan
**[À COMPLÉTER en fin de projet : tests réalisés, quand, comment, de quel type, votre point de vue]**
