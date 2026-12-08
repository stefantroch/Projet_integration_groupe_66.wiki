# 10. Sécurité

Document de sécurité complet : _à compléter (lien PDF)_. Défense réseau en couches : [11. Hébergement](11-Hebergement-Deploiement#défense-en-couches).

## Risques et contre-mesures

| Élément | Risque | Contre-mesure |
| --- | --- | --- |
| Comptes | Vol de mot de passe, force brute | Hachage, 8 caractères min, blocage après 5 échecs |
| Sessions | Vol ou réutilisation | Sessions Better Auth à durée limitée, jeton dans `expo-secure-store`, rate limit |
| Droits | Données d'un autre utilisateur, admin non autorisé | Propriétaire vérifié sur chaque route, rôle `admin` vérifié côté API (403) |
| Upload | Fichier malveillant ou énorme | Type MIME réel vérifié, 10 Mo max, réencodage |
| Vie privée | GPS dans l'EXIF | Métadonnées retirées dans l'app avant l'envoi |
| Base | Injection SQL, accès direct | ORM paramétré, VM DB dans son VLAN, seul le backend autorisé (`pg_hba`) |
| Transport | Interception | HTTPS partout, HTTP redirigé |
| Serveurs | Intrusion SSH | Clé uniquement, port 1234, depuis la VM Management seulement (FW2 + `AllowUsers`) |
| Secrets | Fuite dans le dépôt | `.env` non versionnés, aucun secret de l'infra chez GitHub (la Management tire les images) |
| Dépendances | Bibliothèque vulnérable | Dependabot, `npm audit`, `pip-audit` |
| Images Docker | Vulnérabilités | Images officielles légères, Trivy |
| Tiers | Fuite de photos | Aucun service externe : l'IA tourne sur nos machines |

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

| Outil | Cible | Date | Résultat | Actions |
| --- | --- | --- | --- | --- |
| `npm audit` / Dependabot | Dépendances JS | _À compléter_ | | |
| `pip-audit` | Dépendances Python | | | |
| Trivy | Images Docker | | | |
| OWASP ZAP | Site en ligne | Chaque jour (auto) | [#165](https://github.com/stefantroch/Projet_integration_groupe_66/issues/165) | _À compléter_ |
| Bandit | Code Python | | | |
