# 6. Technologies

| Brique | Choix | Pourquoi | Alternatives écartées | Doc |
| --- | --- | --- | --- | --- |
| App mobile | **React Native + Expo** (TS) | Une base de code Android + iOS, l'équipe connaît React, test direct via Expo Go | Flutter (Dart inconnu), Kotlin (Android seul) | [Expo](https://docs.expo.dev) · [RN](https://reactnative.dev) |
| Espace admin *(bonus)* | **Écran de l'app Expo** | Pas de 2e application à maintenir ; accès réservé aux e-mails de `ADMIN_EMAILS` | Web app React + Vite séparée (prévue au départ) | [Expo Router](https://docs.expo.dev/router/introduction/) |
| API | **NestJS** (TS) | Structure imposée utile à 6, TS partagé avec le front | Express (moins structuré), FastAPI (Python) | [NestJS](https://docs.nestjs.com) |
| Reconnaissance | **PyTorch** (ResNet18 affiné) + **FastAPI** | Transfer learning : bons résultats avec peu de photos, tourne sur CPU | OpenCV sans IA (abandonné au S3), API externe (tiers, coût) | [PyTorch](https://pytorch.org/docs) · [FastAPI](https://fastapi.tiangolo.com) |
| Base de données | **PostgreSQL 18** + **Prisma** | Relationnel, adapté à nos relations | MySQL (équivalent), MongoDB (moins adapté) | [PostgreSQL](https://www.postgresql.org/docs/) |
| Conteneurs | **Docker Compose** | Même environnement local et serveur | Installation directe (non reproductible) | [Docker](https://docs.docker.com) |
| Hébergement | **Proxmox**, une VM par service | Proxmox imposé par le cours ; chaque service isolé derrière pfSense | 2 machines (plan initial), une seule VM | [Proxmox VE](https://pve.proxmox.com/wiki/Main_Page) |
| Reverse proxy | **Traefik** | HTTPS Let's Encrypt automatique (challenge DNS OVH), routage `/api` | Nginx, Caddy | [Traefik](https://doc.traefik.io/traefik/) · [Nginx](https://nginx.org/en/docs/) |
| CI/CD | **GitHub Actions** | Intégré au dépôt, gratuit | GitLab CI, Jenkins | [Actions](https://docs.github.com/actions) |
| Supervision | **Uptime Kuma** | Un conteneur, alertes Discord | Prometheus + Grafana (lourd) | [Uptime Kuma](https://github.com/louislam/uptime-kuma) |
| Authentification | **Better Auth** | Sessions, hachage, rate limit prêts ; intégration NestJS et Expo | Passport + JWT maison | [Better Auth](https://www.better-auth.com/docs) |
| Gestion de projet | **GitHub Projects** | Issues, sous-issues, sprints à côté du code | Jira, Trello | [Projects](https://docs.github.com/issues/planning-and-tracking-with-projects) |

| Images | **Cloudinary** + table `Image` | Illustrations servies depuis un CDN ou la base, avec cache | Images dans l'app (plus lourde) | [Cloudinary](https://cloudinary.com/documentation) |
| Tests | **Vitest**, `node:test`, ESLint, oxlint, `tsc` | Déjà intégrés à NestJS et Expo, rapides en CI | Jest | [Vitest](https://vitest.dev) |
