# 19. US personnelles et vidéos

Chaque étudiant réalise **seul** une US (ou deux combinées) spécifique au projet, intéressante, assez prioritaire pour être faite tôt, et présentée dans une vidéo de 10 minutes maximum.

## Attribution

| Étudiant | US perso | Lien backlog | Vidéo (Teams) |
| --- | --- | --- | --- |
| Stéfan TROCH | **CI sur les pull requests (US37)** | | |
| Benjamin JUNION | **[US09] Prendre une photo** | | |
| Grégory LY | **[US19] Service du moteur d'analyse** | | |
| Gildas KOCKEROLS | **[À COMPLÉTER]** | | |
| Gaspard MUNGUIA COCA | **Environnement local Docker Compose (US02)** | | |
| Lucas DESBEEK | **US33 US34 US36** | | |

## US candidates (proposition)

Choisies parce qu'elles sont propres à Animal Dex, mobilisent des compétences variées et sont planifiées tôt. Les US génériques (connexion, profil) sont exclues.

| Candidate | Sprint | Pts | Compétences démontrées |
| --- | --- | --- | --- |
| US09 + US10 — Capture photo et import depuis la galerie | S3 | 3 + 5 | Mobile, permissions, compression d'image, upload, suppression EXIF |
| US16 — Prétraitement des images | S3 | 5 | Traitement d'image (OpenCV), normalisation, réduction du fond, tests unitaires |
| US17 — Signatures des photos de référence | S3 | 8 | Histogrammes, contours, points-clés, stockage en base |
| US18 — Comparaison et classement | S4 | 8 | Algorithme de similarité, pondération, performances |
| US38 — Déploiement continu sur Proxmox | S4 | 8 | CI/CD, Docker, registry, SSH, retour arrière *(tâche technique : à valider)* |
| US11 — Affichage du top 3 | S5 | 5 | Intégration app ↔ API ↔ moteur, appels entre services |
| US21 + US22 — Ajout au Pokédex et affichage | S5 | 3 + 5 | Base de données, API, écran principal de l'app |
| US31 — Photos de référence dans l'admin | S5 | 5 | Web, upload, déclenchement du calcul de signature |

**Attention :** les US à 8 points sont lourdes pour une seule personne. Si elles sont choisies en US perso, prévoyez-le dans la vélocité du sprint.

## Contenu attendu de chaque vidéo

1. Une démo de l'US qui fonctionne dans le projet
2. L'US bien décrite dans le backlog
3. Les tâches de l'US dans le gestionnaire de tâches
4. Les commits liés à l'US
5. Une explication technique détaillée (schémas, code front et back, API, base de données, configuration…)
6. Ce qui a été mis en place pour tester
