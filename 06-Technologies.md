# 6. Technologies

Pour chaque brique : le choix retenu, pourquoi, et les alternatives envisagées.

| Brique | Choix | Pourquoi | Alternatives envisagées | Source |
| --- | --- | --- | --- | --- |
| App mobile | **React Native + Expo** (TypeScript) | Une seule base de code pour Android et iOS ; l'équipe connaît React ; test immédiat sur téléphone via Expo Go | Flutter (Dart, inconnu de l'équipe) · Kotlin (Android seulement) | [Expo](https://docs.expo.dev) · [React Native](https://reactnative.dev) |
| Web app admin *(bonus)* | **React + Vite** (TypeScript) | Même langage et mêmes habitudes que l'app mobile ; quelques écrans suffisent | Angular (plus lourd) · admin généré automatiquement (moins formateur) | [React](https://react.dev) · [Vite](https://vite.dev) |
| API | **NestJS** (TypeScript) | Structure imposée (modules, contrôleurs, services) qui aide une équipe de 6 ; TypeScript partagé avec le front | Express (plus libre, moins structuré) · FastAPI (aurait unifié avec le moteur, mais en Python) | [NestJS](https://docs.nestjs.com) |
| Reconnaissance d'images | **PyTorch + torchvision** (ResNet18 affiné), exposé par **FastAPI** | Transfer learning : bons résultats avec peu de photos et un entraînement court ; un petit modèle tourne sur CPU | Moteur maison OpenCV sans IA (abandonné au sprint 2 : irréaliste dans les délais) · API d'IA externe (données envoyées à un tiers, coût) | [PyTorch](https://pytorch.org/docs) · [FastAPI](https://fastapi.tiangolo.com) |
| Base de données | **PostgreSQL** (ORM **Prisma**) | Relationnelle, robuste, adaptée à nos relations (utilisateurs, animaux, captures, badges) | MySQL (équivalent) · MongoDB (modèle moins adapté à nos relations) | [PostgreSQL](https://www.postgresql.org/docs/) |
| Conteneurs | **Docker + Docker Compose** | Même environnement en local et sur le serveur ; un conteneur par service | Installation directe sur la VM (non reproductible) | [Docker](https://docs.docker.com) |
| Hébergement | **Proxmox** (machine 1) + **Linux** (machine 2) | Proxmox imposé par le cours ; la 2e machine répartit la charge (IA) et héberge supervision et sauvegardes | Tout sur une seule machine (pas de répartition, sauvegardes au même endroit que les données) | [Proxmox VE](https://pve.proxmox.com/wiki/Main_Page) |
| Reverse proxy | **Traefik** ou **Nginx** **[À TRANCHER]** | HTTPS et routage vers l'API et l'admin | Caddy | [Traefik](https://doc.traefik.io/traefik/) · [Nginx](https://nginx.org/en/docs/) |
| CI/CD | **GitHub Actions** | Intégré au dépôt, gratuit pour notre usage | GitLab CI · Jenkins (à héberger soi-même) | [GitHub Actions](https://docs.github.com/actions) |
| Supervision | **Uptime Kuma** | Un seul conteneur, très simple, alertes Discord ou e-mail | Prometheus + Grafana (plus complet mais plus lourd) | [Uptime Kuma](https://github.com/louislam/uptime-kuma) |
| Authentification | **Better Auth** | Sessions, hachage, limitation des tentatives et routes prêtes à l'emploi ; intégration NestJS et Expo | Passport + JWT maison (plus de code sensible à écrire soi-même) | [Better Auth](https://www.better-auth.com/docs) |
| Gestion de projet | **GitHub Projects** | Issues, sous-issues, sprints et champs personnalisés au même endroit que le code | Jira · Trello | [GitHub Projects](https://docs.github.com/issues/planning-and-tracking-with-projects) |

**[À COMPLÉTER : comparer plus en détail les alternatives principales (mobile, API) et ajouter les outils de test une fois choisis]**
