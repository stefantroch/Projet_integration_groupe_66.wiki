# 12. DevOps, CI/CD et outils

## Pull requests

Toutes les modifications passent par une pull request relue par au moins un autre membre ; `main` est protégée.
**[À COMPLÉTER : lien vers la liste des PR fusionnées + 1 ou 2 captures d'une PR avec relecture]**

## Pipeline de tests automatiques (CI)

Fichier : `.github/workflows/ci.yml` — déclenché à chaque pull request.

| Job | Déclenché si changement dans | Étapes |
| --- | --- | --- |
| mobile | `mobile/` | Installation, ESLint, Jest |
| admin | `admin/` | Installation, ESLint, Jest, build |
| api | `api/` | Installation, ESLint, Jest (unitaires + intégration avec PostgreSQL), `npm audit` |
| service IA | `ai-recognition/` | Installation, Ruff, pytest, `pip-audit` |

La fusion est bloquée tant qu'un job échoue.
**[À COMPLÉTER : capture d'un pipeline vert]**

## Automatisations

| Automatisation | Outil | US |
| --- | --- | --- |
| Tests et lint à chaque PR | GitHub Actions | US37 |
| Build et déploiement à chaque merge sur `main` | GitHub Actions + GHCR + SSH | US38 |
| Mises à jour de dépendances | Dependabot | — |
| Supervision et alertes | Uptime Kuma | US39 |
| Sauvegarde quotidienne | Cron + `pg_dump` | US40 |
| Création du backlog | Script PowerShell + GitHub CLI | — |

## Outils de gestion de projet

| Outil | Usage |
| --- | --- |
| GitHub Projects | Backlog, sprints (champ Iteration), priorité, points, vues par sprint et par epic |
| GitHub Issues | US au format de l'équipe, epics avec sous-issues, relations « bloqué par » |
| Wiki GitHub | Documentation du projet |
| **[À COMPLÉTER]** | Communication, suivi du temps |
