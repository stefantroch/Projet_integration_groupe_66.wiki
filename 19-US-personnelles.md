# 19. US personnelles et vidéos

Chaque étudiant réalise **seul** une US (ou deux combinées) propre au projet, présentée dans une vidéo de ~5 min (Teams).

## Attribution

| Étudiant | US perso | Backlog | Vidéo |
| --- | --- | --- | --- |
| Stéfan TROCH | US37 — CI sur les pull requests | [#107](https://github.com/stefantroch/Projet_integration_groupe_66/issues/107) · PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134) | [Teams](https://ephec.sharepoint.com/:v:/r/sites/2026T3042Projetdintgration-G6-Animaux/Documents%20partages/US-37-Perso-Stefan-TrochV2.mp4?d=w50fac24095af4afaaf3b32d72acf5dea&csf=1&web=1&e=CckCMU) |
| Benjamin JUNION | US09 — Prendre une photo | [#78](https://github.com/stefantroch/Projet_integration_groupe_66/issues/78) · PR [#118](https://github.com/stefantroch/Projet_integration_groupe_66/pull/118) | [YouTube](https://youtu.be/ASc909gQAn4) |
| Grégory LY | US19 — Service de reconnaissance (FastAPI) | [#88](https://github.com/stefantroch/Projet_integration_groupe_66/issues/88) | [Teams](https://ephec.sharepoint.com/:v:/r/sites/2026T3042Projetdintgration-G6-Animaux/Documents%20partages/Enregistrement%20de%20l%E2%80%99e%CC%81cran%202026-11-08%20a%CC%80%2016.00.01.mov?d=wcfd6ca7b4f644b58b19214afd5596df7&csf=1&web=1&e=SwkE5H) |
| Gildas KOCKEROLS | Non rendu | | Non rendu |
| Gaspard MUNGUIA COCA | US02 — Environnement local Docker Compose | [#71](https://github.com/stefantroch/Projet_integration_groupe_66/issues/71) | [Teams](https://ephec.sharepoint.com/:v:/r/sites/2026T3042Projetdintgration-G6-Animaux/Documents%20partages/2026-11-10%2010-46-00.mp4?d=w9c93726aee1a44fca39a90c2ffe27b53&csf=1&web=1&e=eo78y6) |
| Lucas DESBEEK | US33, US34, US36 — Badges | [#104](https://github.com/stefantroch/Projet_integration_groupe_66/issues/104) · [#106](https://github.com/stefantroch/Projet_integration_groupe_66/issues/106) | [Teams](https://ephec.sharepoint.com/:v:/r/sites/2026T3042Projetdintgration-G6-Animaux/Documents%20partages/Vid%C3%A9os%20US%20personnelles/US_perso_DesbeekLucas.mp4?d=wc1b52151ad8f428f9ecc13790e548422&csf=1&web=1&e=mUtF5X) |

## Contenu de la vidéo (dans l'ordre)

1. Démo de l'US qui fonctionne
2. L'US dans le backlog
3. Ses tâches dans le gestionnaire
4. Ses commits
5. Explication technique (schémas, code, API, base, config)
6. Ce qui a été mis en place pour tester

US trop petite : en combiner deux. Tâche technique possible à la place d'une US, avec l'accord du professeur.

---

## Stéfan TROCH — US37 : CI sur les pull requests

> *En tant que développeur, je veux que chaque PR soit vérifiée automatiquement afin de ne pas casser `main`.*
> E9 · prio M · 5 pts · S3 · tâche technique

| Étape | Montré |
| --- | --- |
| 1. Démo | PR vers `dev` avec une erreur de lint : check rouge, *Merge* bloqué. Après correction, 3 jobs verts, fusion autorisée. |
| 2. Backlog | Issue [#107](https://github.com/stefantroch/Projet_integration_groupe_66/issues/107) : description, critères, prérequis (US01, US02) |
| 3. Tâches | Tâches de l'issue, carte *Done* dans le Project |
| 4. Commits | Branche `feature/us37-ci`, PR [#134](https://github.com/stefantroch/Projet_integration_groupe_66/pull/134) |
| 5. Technique | `ci.yml` : déclencheurs, 3 jobs parallèles, PostgreSQL, cache, ruleset ([12. DevOps](12-DevOps-CICD)) |
| 6. Tests | Lint, unitaires, intégration sur vraie base, types ([9. Testing](09-Testing)) |

---

## Benjamin JUNION — US09 : Prendre une photo

> *En tant qu'explorateur, je veux prendre une photo d'un animal depuis l'app afin de la faire reconnaître.*
> E3 · prio M · 3 pts · S3 · couche front · fermée le 03/11/2026

| Étape | Montré |
| --- | --- |
| 1. Démo | Accueil → tuile Capturer → autorisation caméra → photo → aperçu → « Reconnaître » (sur téléphone avec Expo Go) |
| 2. Backlog | Issue [#78](https://github.com/stefantroch/Projet_integration_groupe_66/issues/78) : description, critères d'acceptation, epic E3 |
| 3. Tâches | Tâches front de l'issue, carte *Done* dans le Project |
| 4. Commits | Branche `feature/capture_photo`, PR [#118](https://github.com/stefantroch/Projet_integration_groupe_66/pull/118) (02/11), suite dans [#150](https://github.com/stefantroch/Projet_integration_groupe_66/pull/150) (bouton « Reconnaître ») |
| 5. Technique | `src/app/capture.tsx` : `expo-image-picker` (permission puis `launchCameraAsync`), aperçu, réduction à 1024 px en JPEG avec `expo-image-manipulator` (moins de données, GPS retiré) avant l'envoi à `POST /api/photos` |
| 6. Tests | Lint et `tsc` en CI ; tests manuels Android, iPhone et web : permission refusée, annulation, photo prise |

**Autres contributions de Benjamin** : refonte graphique thème sombre ([#155](https://github.com/stefantroch/Projet_integration_groupe_66/pull/155)), animation de capture ([#157](https://github.com/stefantroch/Projet_integration_groupe_66/pull/157)), page Habitats, photos sur Cloudinary ([#170](https://github.com/stefantroch/Projet_integration_groupe_66/pull/170)), trophée à la première capture ([#175](https://github.com/stefantroch/Projet_integration_groupe_66/pull/175)), espace administrateur ([#179](https://github.com/stefantroch/Projet_integration_groupe_66/pull/179)), modification du profil ([#180](https://github.com/stefantroch/Projet_integration_groupe_66/pull/180)), quiz accessible (texte Vrai/Faux, couleurs daltoniens, lecture audio — [#187](https://github.com/stefantroch/Projet_integration_groupe_66/pull/187)).

---

## Grégory LY — US19 : Service de reconnaissance (FastAPI)

> *En tant que backend, je veux un service qui reçoit une image et renvoie l'espèce reconnue afin de débloquer l'animal.*
> E4 · 3 pts · S3 · couches ia, infra · issue [#88](https://github.com/stefantroch/Projet_integration_groupe_66/issues/88)

- **Technique :** `ai-recognition/src/api.py` : `POST /predict` charge l'image, la passe au ResNet18 et renvoie le top 3 `{ species, score }` ; `GET /health` indique si le modèle est chargé. Image Docker `capturama-recognition`, modèle monté hors image.
- **Tests :** la CI vérifie que l'API se charge ; évaluation du modèle avec `evaluate.py` ([9. Testing](09-Testing#évaluation-du-modèle)).

---

## Gaspard MUNGUIA COCA — US02 : Environnement local Docker Compose

> *En tant que développeur, je veux lancer tout le projet en une commande afin d'avoir le même environnement que les autres.*
> E1 · 5 pts · S2 · couche infra · issue [#71](https://github.com/stefantroch/Projet_integration_groupe_66/issues/71)

- **Technique :** `compose.dev.yml` lance 4 services : `postgres`, `backend`, `frontend` (Expo) et `recognition` (modèle monté en lecture seule depuis `ai-recognition/checkpoints/`).
- **Utilisation :** [16. Installation](16-Manuel-installation).

---

## Lucas DESBEEK — US33, US34, US36 : Badges

> *En tant qu'explorateur, je veux gagner des badges en complétant ma collection afin de rester motivé.*
> E8 · S4 · couches front, back · issues [#104](https://github.com/stefantroch/Projet_integration_groupe_66/issues/104), [#106](https://github.com/stefantroch/Projet_integration_groupe_66/issues/106)

- **Technique :** badges définis dans `backend/src/badges/trophees.ts` (1, 2, 3 puis 5 animaux), routes `GET /api/badges` et `/api/badges/progression`, écran `succes.tsx`.
- **Non fait :** la progression par famille (US33) ; seule la progression globale est affichée.

---

## Gildas KOCKEROLS

Non rendu.
