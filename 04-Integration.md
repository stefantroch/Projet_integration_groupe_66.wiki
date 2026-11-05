# 4. Intégration

Capturama intègre **quatre briques** développées par l'équipe (app mobile, API, service IA, base de données), qui doivent communiquer entre elles et tourner sur une infrastructure de deux machines que nous administrons nous-mêmes.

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

| Aspect d'intégration | Ce qu'il faut faire fonctionner ensemble | Compétences / cours mobilisés |
| --- | --- | --- |
| Mobile ↔ API | Envoi de photos, authentification par jeton, affichage des résultats | Développement mobile, développement web **[préciser le nom des cours]** |
| API ↔ service IA | Deux langages (TypeScript et Python), deux machines, un contrat JSON commun | Développement backend, architecture logicielle |
| Reconnaissance d'images | Dataset sous licence, transfer learning (ResNet18), évaluation top 1 / top 3, seuil de confiance | Intelligence artificielle, mathématiques **[préciser]** |
| Données | Modèle relationnel (Prisma), photos sur volume, règles des badges | Bases de données |
| Infrastructure | 2 machines (Proxmox + Linux), Docker Compose, reverse proxy, HTTPS, pare-feu, DNS | Systèmes et réseaux, virtualisation |
| CI/CD | Tests automatiques, build d'images, déploiement par SSH | DevOps **[préciser]** |
| Sécurité | Authentification, rôles, chiffrement, analyse de vulnérabilités | Sécurité |
| GDPR | Consentements, suppression des données, aucune donnée envoyée à un tiers | Droit |
| Organisation | Scrum à 6, backlog, sprints, planning poker | Gestion de projet |
| RSE | Sobriété numérique, éducation à la biodiversité | RSE |

**[À COMPLÉTER : vérifier les intitulés exacts des cours de la formation]**
