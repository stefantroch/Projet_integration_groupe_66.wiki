# 16. Manuel d'installation

> Commandes prévues, **à vérifier et ajuster** quand le code existe.

## Prérequis

| Outil | Version |
| --- | --- |
| Git | récent |
| Docker Desktop (Windows / macOS) ou Docker Engine (Linux) | récent, avec Docker Compose |
| Node.js | **[À COMPLÉTER : version LTS utilisée]** |
| Application Expo Go | sur un téléphone Android ou iOS |

## 1. Récupérer le projet

```bash
git clone https://github.com/stefantroch/Projet_integration_groupe_66.git
cd REPO
```

## 2. Configurer

```bash
cp .env.example .env
```
Renseigner au minimum `DATABASE_URL` et `JWT_SECRET`. Laisser `EXTERNAL_ANALYSIS_ENABLED=false` si vous n'avez pas de clé Google Cloud Vision.

## 3. Lancer le backend

```bash
docker compose up -d --build
```
Démarre : API, moteur d'analyse, PostgreSQL et web app admin.

## 4. Initialiser les données

```bash
docker compose exec api npm run seed:species          # fiches des espèces (US28)
docker compose exec moteur python compute_signatures.py   # signatures des photos de référence (US17)
docker compose exec api npm run create-admin          # premier compte administrateur (US29)
```
**[À COMPLÉTER : noms exacts des scripts]**

## 5. Lancer l'app mobile

```bash
cd mobile
npm install
npx expo start
```
Scanner le QR code avec Expo Go. Sur un téléphone réel, `EXPO_PUBLIC_API_URL` doit pointer vers l'adresse IP du PC sur le réseau local, pas vers `localhost`.

## 6. Vérifier

| Service | URL |
| --- | --- |
| API | http://localhost:3000/api **[À VÉRIFIER : port]** |
| Documentation API | http://localhost:3000/api/docs |
| Web app admin | http://localhost:5173 **[À VÉRIFIER]** |
| Moteur (santé) | http://localhost:8000/health |
