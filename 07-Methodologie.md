# 7. Méthodologie

## A. Bonnes pratiques et outils

**Méthode :** Scrum, sprints de 2 semaines.

| Besoin | Outil |
| --- | --- |
| Code et revue | GitHub (dépôt, pull requests) |
| Backlog et sprints | GitHub Projects |
| Communication quotidienne | **[À COMPLÉTER : Discord, Teams, WhatsApp…]** |
| Réunions | **[À COMPLÉTER]** |
| Documentation | Wiki GitHub |
| Suivi du temps | **[À COMPLÉTER : fichier Excel]** |

**Règles décidées ensemble :**
- Toute modification passe par une branche et une pull request relue par au moins une personne.
- Personne ne fusionne sa propre pull request.
- Aucun secret (mots de passe, clés API) dans le dépôt : uniquement dans les fichiers `.env`, non versionnés.
- Une US n'est terminée que si elle respecte la [Definition of Done](03-Backlog#definition-of-done-commune-à-toutes-les-us).

**Consignes de sécurité et matériel :** **[À COMPLÉTER : accès Proxmox, gestion des clés SSH, téléphones de test]**

## B. Organisation du code

```
/
├── frontend/my-app/  App React Native + Expo
├── backend/         API NestJS + Prisma + Better Auth
├── ai-recognition/  Service IA : dataset, entraînement, FastAPI
├── compose.dev.yml  Lancement local (PostgreSQL, API, app, service IA)
├── infra/       Docker Compose, configuration du reverse proxy, scripts
└── .github/     Workflows CI/CD, modèles d'issues et de PR
```

| Langage | Linter / formateur | Conventions |
| --- | --- | --- |
| TypeScript (mobile, admin, API) | ESLint + Prettier | **[À COMPLÉTER : config partagée]** |
| Python (service IA) | Ruff | PEP 8 |

## C. Utilisation de Git

- **Branches :** `main` protégée · une branche par US : `feature/US11-captures`, `fix/US13-timeout`.
- **Commits :** format Conventional Commits, avec le code de l'US : `feat(US11): appel du service IA`.
- **Pull requests :** titre `[US11] …`, lien vers l'issue (`Closes #NN`), 1 relecture obligatoire, CI verte avant fusion.

## D. Rythme des échanges

| Rendez-vous | Quand | Durée | Qui |
| --- | --- | --- | --- |
| Sprint planning (avec planning poker) | Premier jour du sprint | ~1 h | Toute l'équipe |
| Daily scrum | **[À COMPLÉTER : jours et heure]** | 10–15 min | Toute l'équipe |
| Sprint review | Dernier jour du sprint | ~30 min | Équipe + client |
| Rétrospective | Après la review | ~30 min | Toute l'équipe |
