# 4. Intégration

Animal Dex intègre **cinq briques** développées par l'équipe, qui doivent communiquer entre elles et tourner sur une infrastructure que nous administrons nous-mêmes.

```mermaid
flowchart LR
    M[App mobile<br/>React Native] -->|HTTPS / JSON| API[API NestJS]
    W[Web app admin<br/>React] -->|HTTPS / JSON| API
    API -->|HTTP interne| ME[Moteur d'analyse<br/>Python + OpenCV]
    API --> DB[(PostgreSQL)]
    ME -.->|secours| GV[Google Cloud Vision]
    subgraph Proxmox
      API
      ME
      DB
    end
```

| Aspect d'intégration | Ce qu'il faut faire fonctionner ensemble | Compétences / cours mobilisés |
| --- | --- | --- |
| Mobile ↔ API | Envoi de photos, authentification par jeton, affichage des résultats | Développement mobile, développement web **[préciser le nom des cours]** |
| API ↔ moteur d'analyse | Deux langages (TypeScript et Python), deux conteneurs, un contrat d'API commun | Développement backend, architecture logicielle |
| Moteur d'analyse | Traitement d'image classique : histogrammes, contours, points-clés, mesures de similarité | Algorithmique, mathématiques **[préciser]** |
| Données | Modèle relationnel, photos sur volume, signatures précalculées | Bases de données |
| Infrastructure | VM Proxmox, Docker Compose, reverse proxy, HTTPS, pare-feu | Systèmes et réseaux, virtualisation |
| CI/CD | Tests automatiques, build d'images, déploiement par SSH | DevOps **[préciser]** |
| Sécurité | Authentification, rôles, chiffrement, analyse de vulnérabilités | Sécurité |
| GDPR | Consentements, suppression des données, sous-traitant externe | Droit |
| Organisation | Scrum à 6, backlog, sprints, planning poker | Gestion de projet |
| RSE | Sobriété numérique, éducation à la biodiversité | RSE |

**[À COMPLÉTER : vérifier les intitulés exacts des cours de la formation]**
