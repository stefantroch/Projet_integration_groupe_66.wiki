# 4. Intégration

Capturama assemble **4 briques développées par l'équipe** (app, API, service IA, base) sur une **infra que nous administrons** (Proxmox, une VM par service), reliées par une chaîne CI/CD. Cette page montre comment elles s'emboîtent et quels cours elles mobilisent.

## A. Vue d'ensemble

```mermaid
flowchart LR
    U[App Expo<br/>Android · iOS · web] -->|HTTPS / JSON| TR[Traefik<br/>reverse proxy]
    TR --> FR[Front web<br/>nginx]
    TR -->|/api| API[API NestJS<br/>Better Auth + Prisma]
    API -->|HTTP interne<br/>POST /predict| IA[Service IA<br/>FastAPI + PyTorch]
    API --> DB[(PostgreSQL 18)]
    U -.->|images statiques| CL[Cloudinary]
    GH[GitHub Actions<br/>CI + images GHCR] -.->|déploiement| TR & API & IA & FR
    MG[VM Management<br/>Uptime Kuma] -.->|supervision| API & IA & DB & FR
```

Détail réseau (pare-feu, VLAN, ports) : [8. Architecture](08-Architecture).

| Brique | Techno | Ce qu'elle fait | Dossier |
| --- | --- | --- | --- |
| App | React Native, Expo Router, TypeScript | Écrans, caméra, galerie, quiz, accessibilité | `frontend/my-app/` |
| API | NestJS, Better Auth, Prisma | Comptes, captures, collection, badges, admin | `backend/` |
| Service IA | FastAPI, PyTorch (ResNet18) | Renvoie le top 3 des espèces pour une image | `ai-recognition/` |
| Base | PostgreSQL 18 | Utilisateurs, animaux, déblocages, captures, trophées, images | `backend/src/prisma/`, `backend/migrations/` |
| Infra | Proxmox, pfSense, Traefik, Docker | Héberge, isole et expose les services en HTTPS | `deploy/` |

## B. Un parcours de bout en bout : la capture

C'est l'endroit où **toutes les briques travaillent ensemble**.

1. **App** : l'utilisateur prend ou importe une photo. Elle est réduite à 1024 px et réencodée en JPEG (le GPS disparaît).
2. **App → API** : `POST /api/photos` avec le cookie de session (Better Auth).
3. **API** : vérifie la session, le type et la taille du fichier.
4. **API → IA** : appel HTTP interne `POST /predict` (VLAN API, jamais exposé sur Internet). Réponse : `[{ species, score }]` ×3.
5. **API** : applique le seuil (`RECOGNITION_MIN_SCORE`, 0,6) puis cherche l'espèce dans la table `Animal` via `cleModele`.
6. **API → DB** : dans **une seule transaction** : déblocage (ignoré s'il existe déjà), trophée de première capture, nouvelle `Capture`. Limite de 5 photos par animal.
7. **App** : affiche « Nouvel animal ! », « Déjà dans ta collection », « limite atteinte » ou l'écran d'échec.

Le **contrat** entre l'API (TypeScript) et l'IA (Python) est un simple JSON : le nom de classe du modèle (`cleModele`) est la clé partagée, définie une fois pour toutes dans US14 et reprise par le seed (US28).

## C. Environnements

| Environnement | Adresse | Branche | Mise à jour |
| --- | --- | --- | --- |
| Local | `localhost` + Expo Go | n'importe | `docker compose -f compose.dev.yml up` ([16. Installation](16-Manuel-installation)) |
| Dev | `dev.gregly.ovh` | `dev` | Automatique après une CI verte (`deploy-dev.sh`, sauvegarde SQL avant migration) |
| Prod | [capturama.gregly.ovh](https://capturama.gregly.ovh/home) | `main` | `deploy-prod.sh` sur la VM Management : récupère les images GHCR et redémarre chaque VM |

Dev et prod ont **chacune leur base** : un compte créé sur l'une n'existe pas sur l'autre.

## D. Ce qui rend l'intégration fiable

| Risque | Ce qu'on a mis en place |
| --- | --- |
| Une PR casse une autre brique | CI à 3 jobs (back, front, IA) obligatoire avant fusion ([12. DevOps](12-DevOps-CICD)) |
| L'IA plante ou est lente | Erreurs `503` / `504` côté API, rien n'est enregistré, l'app propose de réessayer |
| Double déblocage (2 requêtes en même temps) | `ON CONFLICT` sur `AnimalDebloque` et `TropheeUtilisateur` |
| Migration ratée en déploiement | `pg_dump` automatique juste avant (gardé 14 jours en prod, 7 en dev) |
| Service tombé sans qu'on le sache | Uptime Kuma sur la VM Management, route de santé `/` sans session |
| Faille web | Scan OWASP ZAP en CI ([10. Sécurité](10-Securite)) |
| Base déjà déployée qu'on ne veut pas migrer | Admin par liste d'e-mails (`ADMIN_EMAILS`) et habitats définis dans le code : aucune migration nécessaire |

## E. Cours mobilisés

| Aspect | Ce qui doit fonctionner ensemble | Cours |
| --- | --- | --- |
| App ↔ API | Photos, session, résultats, mobile et web | Développement web |
| API ↔ IA | TypeScript et Python sur 2 VM, contrat JSON | Développement web, Administration système et réseaux |
| Reconnaissance d'images | Traitement de l'image, transfer learning, seuil de confiance | Signaux III |
| Données | Modèle relationnel (Prisma), transactions, règles des badges | Développement web |
| Infrastructure | Proxmox, pfSense, VLAN, Traefik, HTTPS, DNS, SSH | Administration système et réseaux |
| CI/CD | Tests automatiques, images Docker, déploiement | Administration système et réseaux |
| Sécurité | Authentification, rôles, cloisonnement, pare-feu, scans | Sécurité des réseaux |
| GDPR | Données minimales, rien envoyé à un tiers, suppression | Déontologie et RSE |
| Accessibilité, sobriété | Mode daltonien, lecture audio, animations réduites | Déontologie et RSE |
| Organisation | Scrum à 6, backlog, planning poker, sprints | Gestion de projet avancée |
| Présentation | Vidéos, wiki, démo finale | Communication |
