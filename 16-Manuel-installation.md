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
Renseigner au minimum `DATABASE_URL` et `FRONTEND_ORIGINS` (voir `backend/.env.example`). Placer le modèle `best_model.pth` dans `ai-recognition/checkpoints/`.

## 3. Lancer le backend

```bash
EXPO_HOST_IP=<ip-du-pc> docker compose -f compose.dev.yml up -d --build
```
Démarre : PostgreSQL, API, app Expo et service IA.

## 4. Initialiser les données

```bash
docker compose -f compose.dev.yml exec backend npm run seed   # animaux, fiches et badges (US28)
docker compose -f compose.dev.yml exec backend npm run create-admin   # premier administrateur (US36)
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
| Service IA (santé) | http://localhost:8000/health |
