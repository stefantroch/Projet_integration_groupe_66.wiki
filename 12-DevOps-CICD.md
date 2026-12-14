# 12. DevOps, CI/CD et outils

## Pull requests

Aucun push direct sur `main` ni `dev` : branche `feature/…` puis PR.

| Branche | Règles |
| --- | --- |
| `dev` | PR, **1 relecture**, **3 checks CI obligatoires**, branche à jour, pas de force-push ni de suppression |
| `main` | PR, **2 relectures**, règles aussi pour les admins, pas de force-push ni de suppression |

- [PR fusionnées](https://github.com/stefantroch/Projet_integration_groupe_66/pulls?q=is%3Apr+is%3Amerged) · exemple : [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134)
- Relecture visible sur chaque PR (onglet *Files changed* et *Conversation*).

## CI — US37

[`.github/workflows/ci.yml`](https://github.com/stefantroch/Projet_integration_groupe_66/blob/dev/.github/workflows/ci.yml) : à chaque PR vers `dev` ou `main`, et à chaque push sur `dev` ou `main`.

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

Historique des pipelines : [Actions → Tests CI](https://github.com/stefantroch/Projet_integration_groupe_66/actions/workflows/ci.yml).

## Build des images — US38

[`.github/workflows/build.yml`](https://github.com/stefantroch/Projet_integration_groupe_66/blob/main/.github/workflows/build.yml) : après « Tests CI » réussi sur un push `main`.

| Image GHCR | Dockerfile |
| --- | --- |
| `capturama-backend` | `backend/Dockerfile.prod` |
| `capturama-frontend` | `frontend/my-app/Dockerfile.prod` (`expo export` web + nginx) |
| `capturama-recognition` | `ai-recognition/Dockerfile` (le modèle reste hors image) |

- Tag = SHA du commit. Images publiques, aucun secret dedans (`.dockerignore`).
- Attestation de provenance signée. Vérification avant déploiement : [#167](https://github.com/stefantroch/Projet_integration_groupe_66/issues/167).
- Ne tourne jamais sur une PR.
- Déploiement : [11. Hébergement](11-Hebergement-Deploiement#déploiement-us38).

## Scan de sécurité

`owasp_zap.yml` : scan OWASP ZAP baseline de `https://capturama.gregly.ovh`, chaque jour et après chaque Build. Résultats : [#165](https://github.com/stefantroch/Projet_integration_groupe_66/issues/165).

## Automatisations

| Quoi | Outil | US |
| --- | --- | --- |
| Lint et tests à chaque PR | GitHub Actions (`ci.yml`) | US37 |
| Déploiement du serveur de dev | `deploy/deploy-dev.sh` | — |
| Build des images à chaque merge sur `main` | GitHub Actions (`build.yml`) + GHCR | US38 |
| Déploiement en prod | VM Management (`deploy-prod.sh`, toutes les 5 min) | US38 |
| Scan de sécurité | OWASP ZAP (`owasp_zap.yml`) | — |
| Supervision et alertes | Uptime Kuma + Discord | US39 |
| Sauvegarde quotidienne | cron + `pg_dump` (VM DB) | US40 (partielle) |
| Création du backlog | PowerShell + GitHub CLI | — |

## Gestion de projet

| Outil | Usage |
| --- | --- |
| GitHub Projects | Backlog, sprints (Iteration), priorité, points, vues par sprint et par epic |
| GitHub Issues | US, epics avec sous-issues, relations « bloqué par » |
| Wiki GitHub | Documentation |
| Discord · Teams | Communication, alertes, fichiers et vidéos |
| Excel (SharePoint) | Suivi des tâches et du temps |
