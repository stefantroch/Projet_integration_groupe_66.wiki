# 10. Sécurité

> Le document de sécurité complet doit être joint : **[À COMPLÉTER : lien vers le PDF]**

## Analyse des risques

| Élément | Risque | Contre-mesure |
| --- | --- | --- |
| Comptes | Vol de mot de passe, attaque par force brute | Mots de passe hachés (bcrypt ou Argon2) ; blocage après 5 échecs ; 8 caractères minimum |
| Sessions | Vol ou réutilisation de la session | Sessions Better Auth à durée limitée, jeton dans le stockage sécurisé du téléphone (`expo-secure-store`), limitation des tentatives de connexion |
| Droits | Accès aux données d'un autre utilisateur ; accès admin non autorisé | Vérification du propriétaire sur chaque route ; rôle `admin` vérifié côté API (403) |
| Upload de photos | Fichier malveillant, fichier énorme | Type MIME réel vérifié côté serveur ; 10 Mo maximum ; réencodage de l'image |
| Vie privée | Position GPS dans les métadonnées EXIF | Métadonnées retirées dans l'app avant l'envoi |
| Base de données | Injection SQL | ORM avec requêtes paramétrées ; base non exposée hors du réseau Docker |
| Transport | Interception | HTTPS partout ; HTTP redirigé vers HTTPS |
| Serveurs | Intrusion SSH | Connexion par clé uniquement ; pare-feu `ufw` ; seuls les ports 22 (restreint), 80 et 443 ouverts |
| Secrets | Fuite de clés dans le dépôt | `.env` non versionnés ; secrets GitHub pour la CI ; scan des secrets GitHub activé |
| Dépendances | Bibliothèque vulnérable | Dependabot ; `npm audit` et `pip-audit` dans la CI |
| Images Docker | Vulnérabilités dans les images | Images officielles et légères ; scan avec Trivy |
| Service externe | Fuite de photos vers un tiers | Analyse externe désactivée par défaut ; consentement explicite ; clé API uniquement côté serveur |

## Diagramme de flux de données

```mermaid
flowchart LR
    U((Explorateur)) -->|photo, identifiants| APP[App mobile]
    subgraph TB1[Frontière : Internet]
      APP -->|HTTPS + session| RP[Reverse proxy]
    end
    subgraph TB2[Frontière : réseau Docker interne]
      RP --> API[API NestJS]
      API -->|image| MOT[Service IA - machine Linux]
      API <-->|comptes, observations| DB[(PostgreSQL)]
      API <-->|photos| VOL[(Volume photos)]
    end
    A((Administrateur)) -->|HTTPS + session admin| RP
```

## Analyses avec outils

| Outil | Cible | Date | Résultat | Interprétation et actions |
| --- | --- | --- | --- | --- |
| `npm audit` / Dependabot | Dépendances JavaScript | **[À COMPLÉTER]** | | |
| `pip-audit` | Dépendances Python | | | |
| Trivy | Images Docker | | | |
| OWASP ZAP | API en ligne | | | |
| Bandit | Code Python | | | |
