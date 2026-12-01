# 7. Méthodologie

## A. Bonnes pratiques et outils

**Méthode :** Scrum, sprints de 2 semaines.

| Besoin | Outil |
| --- | --- |
| Code et revue | GitHub (pull requests) |
| Backlog et sprints | GitHub Projects |
| Communication | _À compléter_ |
| Réunions | _À compléter_ |
| Documentation | Wiki GitHub |
| Suivi du temps | _À compléter (Excel)_ |

**Règles**
- Tout passe par une branche et une PR relue par au moins une personne.
- Personne ne fusionne sa propre PR.
- Aucun secret dans le dépôt : uniquement dans des `.env` non versionnés.
- Une US est finie quand elle respecte la [Definition of Done](03-Backlog#definition-of-done-commune-à-toutes-les-us).

**Sécurité et matériel :** _À compléter (accès Proxmox, clés SSH, téléphones de test)._

## B. Organisation du code

```
/
├── frontend/my-app/   App React Native + Expo
├── backend/           API NestJS + Prisma + Better Auth
├── ai-recognition/    Service IA : dataset, entraînement, FastAPI
├── deploy/            Script de déploiement du serveur de dev
├── compose.dev.yml    Lancement local (PostgreSQL, API, app, IA)
└── .github/           Workflow CI
```

| Langage | Linter | Conventions |
| --- | --- | --- |
| TypeScript (API) | oxlint | _À compléter_ |
| TypeScript (app) | Expo ESLint | _À compléter_ |
| Python (IA) | Ruff | PEP 8 |

## C. Git

- **Branches :** `main` et `dev` protégées, une branche par US (`feature/US11-captures`, `fix/US13-timeout`).
- **Commits :** Conventional Commits avec le code US : `feat(US11): appel du service IA`.
- **PR :** titre `[US11] …`, `Closes #NN`, 1 relecture, CI verte. Règles détaillées : [12. DevOps](12-DevOps-CICD).

## D. Rythme des échanges

| Rendez-vous | Quand | Durée | Qui |
| --- | --- | --- | --- |
| Planning (planning poker) | 1er jour du sprint | ~1 h | Équipe |
| Daily | _À compléter_ | 10–15 min | Équipe |
| Review | Dernier jour du sprint | ~30 min | Équipe + client |
| Rétrospective | Après la review | ~30 min | Équipe |
