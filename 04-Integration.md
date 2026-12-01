# 4. Intégration

4 briques développées par l'équipe, sur 2 machines que nous administrons.

```mermaid
flowchart LR
    M[App mobile<br/>React Native] -->|HTTPS / JSON| API[API NestJS]
    API -->|HTTP interne| IA[Service IA<br/>FastAPI + PyTorch]
    API --> DB[(PostgreSQL)]
    subgraph Machine 1 - Proxmox
      API
      DB
    end
    subgraph Machine 2 - Linux
      IA
    end
```

| Aspect | Ce qui doit fonctionner ensemble | Cours mobilisés |
| --- | --- | --- |
| Mobile ↔ API | Envoi de photos, session, affichage des résultats | Développement mobile et web _(à préciser)_ |
| API ↔ service IA | TypeScript et Python, 2 machines, contrat JSON | Backend, architecture logicielle |
| Reconnaissance d'images | Dataset sous licence, transfer learning, top 1 / top 3, seuil | IA, mathématiques _(à préciser)_ |
| Données | Modèle relationnel (Prisma), photos sur volume, règles des badges | Bases de données |
| Infrastructure | Proxmox + Linux, Docker Compose, reverse proxy, HTTPS, pare-feu, DNS | Systèmes et réseaux, virtualisation |
| CI/CD | Tests automatiques, build, déploiement | DevOps _(à préciser)_ |
| Sécurité | Authentification, rôles, chiffrement, scans | Sécurité |
| GDPR | Suppression des données, rien envoyé à un tiers | Droit |
| Organisation | Scrum à 6, backlog, planning poker | Gestion de projet |
| RSE | Sobriété numérique, biodiversité | RSE |

_À compléter : intitulés exacts des cours._
