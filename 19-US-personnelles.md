# 19. US personnelles et vidéos

Chaque étudiant réalise **seul** une US (ou deux combinées) spécifique au projet, intéressante, assez prioritaire pour être faite tôt, et présentée dans une vidéo de 10 minutes maximum.

## Attribution

| Étudiant | US perso | Lien backlog | Vidéo (Teams) |
| --- | --- | --- | --- |
| Stéfan TROCH | **CI sur les pull requests (US37)** | | |
| Benjamin JUNION | **[US09] Prendre une photo** | | |
| Grégory LY | **[US19] Service de reconnaissance (FastAPI)** | | |
| Gildas KOCKEROLS | **[À COMPLÉTER]** | | |
| Gaspard MUNGUIA COCA | **Environnement local Docker Compose (US02)** | | |
| Lucas DESBEEK | **US33 US34 US36** | | |

## US candidates (proposition)

Choisies parce qu'elles sont propres à Capturama, mobilisent des compétences variées et sont planifiées tôt. Les US génériques (connexion, profil) sont exclues.

| Candidate | Sprint | Pts | Compétences démontrées |
| --- | --- | --- | --- |
| US09 + US10 — Capture photo et import depuis la galerie | S3 | 3 + 5 | Mobile, permissions, compression d'image, upload, suppression EXIF |
| US16 + US20 — Entraîner et évaluer le modèle | S3–S4 | 5 + 5 | Transfer learning, métriques, seuil de confiance |
| US11 + US12 — Identifier et débloquer un animal | S4–S5 | 5 + 5 | Intégration app ↔ API ↔ service IA, transaction, stockage des photos |
| US34 — Badges automatiques | S5 | 5 | Moteur de règles, tests unitaires |
| US38 — Déploiement continu sur Proxmox | S4 | 8 | CI/CD, Docker, registry, SSH, retour arrière *(tâche technique : à valider)* |
| US45 + US47 — Architecture 2 machines et IA déportée | S4–S5 | 3 + 3 | Réseau, pare-feu, répartition de charge |
| US22 + US26 — Collection et fiche | S4–S5 | 3 + 3 | Écran principal de l'app, API, base de données |
| US40 — Sauvegardes et restauration | S6 | 5 | Scripts, cron, vzdump, test de restauration |

**Attention :** les US à 8 points sont lourdes pour une seule personne. Si elles sont choisies en US perso, prévoyez-le dans la vélocité du sprint.

## Contenu attendu de chaque vidéo

1. Une démo de l'US qui fonctionne dans le projet
2. L'US bien décrite dans le backlog
3. Les tâches de l'US dans le gestionnaire de tâches
4. Les commits liés à l'US
5. Une explication technique détaillée (schémas, code front et back, API, base de données, configuration…)
6. Ce qui a été mis en place pour tester
