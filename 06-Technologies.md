# 6. Technologies

| Brique | Choix | Pourquoi | Alternatives écartées | Doc |
| --- | --- | --- | --- | --- |
| App mobile | **React Native + Expo** (TS) | Une base de code Android + iOS, l'équipe connaît React, test direct via Expo Go | Flutter (Dart inconnu), Kotlin (Android seul) | [Expo](https://docs.expo.dev) · [RN](https://reactnative.dev) |
| Web admin *(bonus)* | **React + Vite** (TS) | Même stack que le mobile | Angular (lourd), admin généré | [React](https://react.dev) · [Vite](https://vite.dev) |
| API | **NestJS** (TS) | Structure imposée utile à 6, TS partagé avec le front | Express (moins structuré), FastAPI (Python) | [NestJS](https://docs.nestjs.com) |
| Reconnaissance | **PyTorch** (ResNet18 affiné) + **FastAPI** | Transfer learning : bons résultats avec peu de photos, tourne sur CPU | OpenCV sans IA (abandonné au S2), API externe (tiers, coût) | [PyTorch](https://pytorch.org/docs) · [FastAPI](https://fastapi.tiangolo.com) |
| Base de données | **PostgreSQL** + **Prisma** | Relationnel, adapté à nos relations | MySQL (équivalent), MongoDB (moins adapté) | [PostgreSQL](https://www.postgresql.org/docs/) |
| Conteneurs | **Docker Compose** | Même environnement local et serveur | Installation directe (non reproductible) | [Docker](https://docs.docker.com) |
| Hébergement | **Proxmox** + **Linux** | Proxmox imposé par le cours ; la 2e machine isole l'IA, la supervision et les sauvegardes | Une seule machine | [Proxmox VE](https://pve.proxmox.com/wiki/Main_Page) |
| Reverse proxy | **Traefik ou Nginx** _(à trancher)_ | HTTPS, routage | Caddy | [Traefik](https://doc.traefik.io/traefik/) · [Nginx](https://nginx.org/en/docs/) |
| CI/CD | **GitHub Actions** | Intégré au dépôt, gratuit | GitLab CI, Jenkins | [Actions](https://docs.github.com/actions) |
| Supervision | **Uptime Kuma** | Un conteneur, alertes Discord ou e-mail | Prometheus + Grafana (lourd) | [Uptime Kuma](https://github.com/louislam/uptime-kuma) |
| Authentification | **Better Auth** | Sessions, hachage, rate limit prêts ; intégration NestJS et Expo | Passport + JWT maison | [Better Auth](https://www.better-auth.com/docs) |
| Gestion de projet | **GitHub Projects** | Issues, sous-issues, sprints à côté du code | Jira, Trello | [Projects](https://docs.github.com/issues/planning-and-tracking-with-projects) |

_À compléter : outils de test retenus._
