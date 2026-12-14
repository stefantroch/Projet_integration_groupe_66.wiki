# 7. Méthodologie

## A. Bonnes pratiques et outils

**Méthode :** Scrum, sprints de 2 semaines.

| Besoin | Outil |
| --- | --- |
| Code et revue | GitHub (pull requests) |
| Backlog et sprints | GitHub Projects |
| Communication | Discord (messages, alertes de supervision), Teams (fichiers, vidéos) |
| Réunions | En présentiel les jours de cours communs, sinon Discord |
| Documentation | Wiki GitHub |
| Suivi du temps | [Excel « Rapport d'activités »](https://ephec.sharepoint.com/:x:/r/sites/2026T3042Projetdintgration-G6-Animaux/_layouts/15/Doc.aspx?action=edit&sourcedoc=%7B20a5bdbf-9722-4165-9d2f-5beae64456cd%7D&wdExp=TEAMS-TREATMENT&web=1) (SharePoint) |

**Règles**
- Tout passe par une branche et une PR relue par au moins une personne.
- Personne ne fusionne sa propre PR.
- Aucun secret dans le dépôt : uniquement dans des `.env` non versionnés.
- Une US est finie quand elle respecte la [Definition of Done](03-Backlog#definition-of-done).

**Sécurité et matériel :** accès Proxmox réservé aux membres qui gèrent l'infra ; accès aux VM par Tailscale puis SSH par clé personnelle via la VM Management ; tests sur nos propres téléphones (Android et iPhone) avec Expo Go.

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
| TypeScript (API) | oxlint, Prettier | Structure NestJS (module, contrôleur, service), noms métier en français |
| TypeScript (app) | Expo ESLint, `tsc` | Un fichier par écran dans `src/app/` (Expo Router), composants fonctionnels |
| Python (IA) | Ruff | PEP 8 |

## C. Git

- **Branches :** `main` et `dev` protégées, une branche par US (`feature/US11-captures`, `fix/US13-timeout`).
- **Commits :** Conventional Commits avec le code US : `feat(US11): appel du service IA`.
- **PR :** titre `[US11] …`, `Closes #NN`, 1 relecture, CI verte. Règles détaillées : [12. DevOps](12-DevOps-CICD).

## D. Rythme des échanges

| Rendez-vous | Quand | Durée | Qui |
| --- | --- | --- | --- |
| Planning (planning poker) | 1er jour du sprint | ~1 h | Équipe |
| Daily | Jours de cours communs, message écrit les autres jours | 10–15 min | Équipe |
| Review | Dernier jour du sprint | ~30 min | Équipe |
| Rétrospective | Après la review | ~30 min | Équipe |
