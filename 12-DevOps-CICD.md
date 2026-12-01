# 12. DevOps, CI/CD et outils

## Pull requests

Aucun push direct sur `main` ni `dev` : branche `feature/…` puis PR.

| Branche | Règles |
| --- | --- |
| `dev` | PR, **1 relecture**, **3 checks CI obligatoires**, branche à jour, pas de force-push ni de suppression |
| `main` | PR, **2 relectures**, règles aussi pour les admins, pas de force-push ni de suppression |

- [PR fusionnées](https://github.com/stefantroch/Projet_integration_groupe_66/pulls?q=is%3Apr+is%3Amerged) · exemple : [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134)
- _À compléter : 1 ou 2 captures d'une PR avec relecture._

## CI — US37

[`.github/workflows/ci.yml`](https://github.com/stefantroch/Projet_integration_groupe_66/blob/dev/.github/workflows/ci.yml) : à chaque PR vers `dev` ou `main`, et à chaque push sur `dev`.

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
| `test-backend` | `backend/` | Node 24 + PostgreSQL 18 | `npm ci` · oxlint · Vitest · intégration auth (`npm run test:auth`) |
| `test-frontend` | `frontend/my-app/` | Node 24 | `npm ci` · Expo ESLint · `tsc --noEmit` |
| `test-ai-recgonition` | `ai-recognition/` | Python 3.12 | PyTorch CPU + dépendances · `import src.api` |

**Choix**
- 3 jobs en parallèle : ~1 min 30 (objectif < 10 min).
- PostgreSQL en service GitHub avec health check `pg_isready`.
- Cache npm (hash du `package-lock.json`) et pip.
- PyTorch CPU : bien plus léger, pas de GPU sur le runner.
- `permissions: contents: read` : lecture seule.
- Pas de filtre par dossier : un check obligatoire non lancé bloquerait la PR.
- Ruleset sur `dev` : les 3 checks verts + branche à jour, sinon *Merge* bloqué.

_À compléter : capture d'un pipeline vert et d'une PR bloquée._

## Automatisations

| Quoi | Outil | US |
| --- | --- | --- |
| Lint et tests à chaque PR | GitHub Actions | US37 |
| Déploiement du serveur de dev | `deploy/deploy-dev.sh` | — |
| Build et déploiement à chaque merge sur `main` | GitHub Actions + GHCR + SSH | US38 |
| Mises à jour de dépendances | Dependabot | — |
| Supervision et alertes | Uptime Kuma | US39 |
| Sauvegarde quotidienne | cron + `pg_dump` | US40 |
| Création du backlog | PowerShell + GitHub CLI | — |

## Gestion de projet

| Outil | Usage |
| --- | --- |
| GitHub Projects | Backlog, sprints (Iteration), priorité, points, vues par sprint et par epic |
| GitHub Issues | US, epics avec sous-issues, relations « bloqué par » |
| Wiki GitHub | Documentation |
| _À compléter_ | Communication, suivi du temps |
