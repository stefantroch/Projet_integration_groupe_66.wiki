# 10. Sécurité

Défense réseau en couches : [11. Hébergement](11-Hebergement-Deploiement#défense-en-couches). Réseau et flux autorisés : [8. Architecture](08-Architecture#a-fonctionnement-et-réseau).

## Risques et contre-mesures

| Élément | Risque | Contre-mesure |
| --- | --- | --- |
| Comptes | Vol de mot de passe, force brute | Hachage (Better Auth), 8 caractères min, limitation de débit (Better Auth et Traefik) |
| Sessions | Vol ou réutilisation | Sessions Better Auth de 24 h, jeton dans `expo-secure-store`, origines autorisées (`FRONTEND_ORIGINS`) |
| Droits | Données d'un autre utilisateur, admin non autorisé | Session vérifiée sur chaque route, e-mail dans `ADMIN_EMAILS` vérifié côté API (403 sinon) |
| Upload | Fichier malveillant ou énorme | Type vérifié, 10 Mo max, réencodage JPEG dans l'app, nom de fichier généré par le serveur |
| Vie privée | GPS dans l'EXIF | Métadonnées retirées dans l'app avant l'envoi |
| Base | Injection SQL, accès direct | ORM paramétré, VM DB dans son VLAN, seul le backend autorisé (`pg_hba`) |
| Transport | Interception | HTTPS partout, HTTP redirigé |
| Serveurs | Intrusion SSH | Clé uniquement, port 1234, depuis la VM Management seulement (FW2 + `AllowUsers`) |
| Secrets | Fuite dans le dépôt | `.env` non versionnés, aucun secret de l'infra chez GitHub (la Management tire les images) |
| Dépendances | Bibliothèque vulnérable | Versions figées (`package-lock.json`, PyTorch épinglé) ; pas d'audit automatique |
| Images Docker | Vulnérabilités | Images officielles légères, aucun secret dedans (`.dockerignore`), provenance signée |
| Tiers | Fuite de photos | Aucun service externe pour les photos : l'IA tourne sur nos machines (Cloudinary n'héberge que nos illustrations) |

## Flux de données

```mermaid
flowchart LR
    U((Explorateur)) -->|photo, identifiants| APP[App mobile]
    subgraph TB1[Frontière : Internet]
      APP -->|HTTPS + session| RP[Reverse proxy]
    end
    subgraph TB2[Frontière : réseau interne]
      RP --> API[API NestJS]
      API -->|image| MOT[Service IA - VM dédiée]
      API <-->|comptes, captures| DB[(PostgreSQL)]
      API <-->|photos| VOL[(Volume photos)]
    end
    A((Administrateur)) -->|HTTPS + session admin| RP
```

## Analyses avec outils

| Outil | Cible | Quand | Résultat |
| --- | --- | --- | --- |
| OWASP ZAP (baseline) | Site en ligne | Chaque jour et après chaque Build | Alertes suivies dans [#165](https://github.com/stefantroch/Projet_integration_groupe_66/issues/165) |
| oxlint, ESLint, `tsc` | Code TypeScript | Chaque PR | Fusion bloquée en cas d'erreur |

Pas mis en place faute de temps : audit automatique des dépendances (Dependabot, `pip-audit`), scan des images (Trivy), analyse du code Python (Bandit).
