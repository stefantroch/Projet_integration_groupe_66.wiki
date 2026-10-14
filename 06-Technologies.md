# 6. Technologies

Pour chaque brique : le choix retenu, pourquoi, et les alternatives envisagées.

| Brique | Choix | Pourquoi | Alternatives envisagées | Source |
| --- | --- | --- | --- | --- |
| App mobile | **React Native + Expo** (TypeScript) | Une seule base de code pour Android et iOS ; l'équipe connaît React ; test immédiat sur téléphone via Expo Go | Flutter (Dart, inconnu de l'équipe) · Kotlin (Android seulement) | [Expo](https://docs.expo.dev) · [React Native](https://reactnative.dev) |
| Web app admin | **React + Vite** (TypeScript) | Même langage et mêmes habitudes que l'app mobile ; quelques écrans suffisent | Angular (plus lourd) · admin généré automatiquement (moins formateur) | [React](https://react.dev) · [Vite](https://vite.dev) |
| API | **NestJS** (TypeScript) | Structure imposée (modules, contrôleurs, services) qui aide une équipe de 6 ; TypeScript partagé avec le front | Express (plus libre, moins structuré) · FastAPI (aurait unifié avec le moteur, mais en Python) | [NestJS](https://docs.nestjs.com) |
| Moteur d'analyse | **Python + OpenCV** (fonctions classiques), exposé par **FastAPI** | OpenCV est la référence en traitement d'image ; fonctions classiques sans IA disponibles (histogrammes, ORB, HOG) | scikit-image (moins complet) · OpenCV en Node (installation difficile sous Windows) | [OpenCV](https://docs.opencv.org) · [FastAPI](https://fastapi.tiangolo.com) |
| Base de données | **PostgreSQL** | Relationnelle, robuste, gère bien les données binaires (signatures) | MySQL (équivalent) · MongoDB (modèle moins adapté à nos relations) | [PostgreSQL](https://www.postgresql.org/docs/) |
| Conteneurs | **Docker + Docker Compose** | Même environnement en local et sur le serveur ; un conteneur par service | Installation directe sur la VM (non reproductible) | [Docker](https://docs.docker.com) |
| Hébergement | **Proxmox** (VM Linux) | Imposé par le cours ; infrastructure de l'école | — | [Proxmox VE](https://pve.proxmox.com/wiki/Main_Page) |
| Reverse proxy | **Traefik** ou **Nginx** **[À TRANCHER]** | HTTPS et routage vers l'API et l'admin | Caddy | [Traefik](https://doc.traefik.io/traefik/) · [Nginx](https://nginx.org/en/docs/) |
| CI/CD | **GitHub Actions** | Intégré au dépôt, gratuit pour notre usage | GitLab CI · Jenkins (à héberger soi-même) | [GitHub Actions](https://docs.github.com/actions) |
| Supervision | **Uptime Kuma** | Un seul conteneur, très simple, alertes Discord ou e-mail | Prometheus + Grafana (plus complet mais plus lourd) | [Uptime Kuma](https://github.com/louislam/uptime-kuma) |
| Analyse externe (secours) | **Google Cloud Vision** (Web Detection) | 1 000 analyses gratuites par mois ; utilisée seulement si le moteur maison échoue, avec consentement | Aucune (fonction désactivable) | [Cloud Vision](https://cloud.google.com/vision/docs) |
| Gestion de projet | **GitHub Projects** | Issues, sous-issues, sprints et champs personnalisés au même endroit que le code | Jira · Trello | [GitHub Projects](https://docs.github.com/issues/planning-and-tracking-with-projects) |

**[À COMPLÉTER : comparer plus en détail les alternatives principales (mobile, API) et ajouter les outils de test une fois choisis]**
