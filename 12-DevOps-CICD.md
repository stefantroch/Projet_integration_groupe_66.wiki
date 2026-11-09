# 12. DevOps, CI/CD et outils

## Pull requests

Personne ne pousse directement sur `main` ni sur `dev` : toute modification passe par une branche `feature/…` puis une pull request.

| Branche | Règles |
| --- | --- |
| `dev` | PR obligatoire, **1 relecture** approuvée, **3 checks CI obligatoires**, branche à jour avec `dev` avant la fusion, pas de force-push ni de suppression |
| `main` | PR obligatoire, **2 relectures** approuvées, règles appliquées aussi aux administrateurs, pas de force-push ni de suppression |

- [Liste des PR fusionnées](https://github.com/stefantroch/Projet_integration_groupe_66/pulls?q=is%3Apr+is%3Amerged)
- Exemple : PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134), avec relecture et checks verts

**[À COMPLÉTER : 1 ou 2 captures d'une PR avec relecture]**

## Pipeline de tests automatiques (CI) — US37

Fichier : [`.github/workflows/ci.yml`](https://github.com/stefantroch/Projet_integration_groupe_66/blob/dev/.github/workflows/ci.yml), déclenché à chaque pull request vers `dev` ou `main`.

```mermaid
flowchart LR
    PR[Pull request<br/>vers dev ou main] --> GA{GitHub Actions}
    GA --> B[test-backend]
    GA --> F[test-frontend]
    GA --> I[test-ai-recgonition]
    B --> R{3 checks verts ?}
    F --> R
    I --> R
    R -- oui --> M[Fusion autorisée]
    R -- non --> X[Fusion bloquée]
```

| Job | Dossier | Environnement | Étapes |
| --- | --- | --- | --- |
| `test-backend` | `backend/` | Node.js 24 + service **PostgreSQL 18** | `npm ci` · lint **oxlint** (type-aware) · tests unitaires **Vitest** · test d'intégration de l'authentification sur une vraie base (`npm run test:auth`) |
| `test-frontend` | `frontend/my-app/` | Node.js 24 | `npm ci` · lint **Expo / ESLint** · vérification des types TypeScript (`tsc --noEmit`) |
| `test-ai-recgonition` | `ai-recognition/` | Python 3.12 | Installation de PyTorch (version CPU) et des dépendances de l'API · vérification que l'API FastAPI se charge (`import src.api`) |

### Choix techniques

- **3 jobs en parallèle** : chaque partie du projet est testée dans sa propre machine virtuelle. Le pipeline complet prend **environ 1 min 30**, bien en dessous de l'objectif de 10 minutes.
- **Base de données de test** : le job backend démarre un conteneur PostgreSQL (service GitHub Actions) avec un *health check* `pg_isready`. Le test d'intégration crée une base temporaire, y applique les migrations, puis teste l'inscription, la connexion, la session et le refus d'une origine non autorisée.
- **Cache** : les paquets npm (clé = hash du `package-lock.json`) et pip sont mis en cache, ce qui accélère les exécutions suivantes.
- **PyTorch CPU** : la version CPU est installée depuis l'index PyTorch ; elle est bien plus légère que la version GPU, inutile sur un runner GitHub.
- **Moindre privilège** : `permissions: contents: read`, le workflow ne peut que lire le dépôt.
- **Tous les jobs à chaque PR** : on ne filtre pas par dossier modifié. Avec des checks obligatoires, un job filtré qui ne se lance pas resterait « en attente » et bloquerait la PR.
- **Checks obligatoires** : un *ruleset* GitHub sur `dev` exige que `test-backend`, `test-frontend` et `test-ai-recgonition` soient verts et que la branche soit à jour. Sans ça, le bouton *Merge* reste bloqué.

**[À COMPLÉTER : capture d'un pipeline vert et d'une PR bloquée par un check rouge]**

## Automatisations

| Automatisation | Outil | US |
| --- | --- | --- |
| Lint et tests à chaque PR | GitHub Actions | US37 |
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
