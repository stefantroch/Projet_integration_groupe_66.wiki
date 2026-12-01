# 16. Manuel d'installation

## Prérequis

- Git
- Docker Desktop (Windows, macOS) ou Docker Engine (Linux), avec Compose
- Expo Go sur un téléphone Android ou iOS

## 1. Récupérer le projet

```bash
git clone https://github.com/stefantroch/Projet_integration_groupe_66.git
cd Projet_integration_groupe_66
```

## 2. Configurer

```bash
cp backend/.env.example backend/.env
```

Renseigner au minimum `FRONTEND_ORIGINS` (voir `backend/.env.example`). Placer `best_model.pth` dans `ai-recognition/checkpoints/`.

## 3. Lancer

```bash
EXPO_HOST_IP=<ip-du-pc> docker compose -f compose.dev.yml up -d --build
```

Démarre PostgreSQL, l'API, l'app Expo et le service IA. `EXPO_HOST_IP` = IP du PC sur le réseau local (pas `localhost`), pour que le téléphone joigne l'API et Metro.

## 4. Remplir la base

```bash
docker compose -f compose.dev.yml exec backend npm run db:seed
```

## 5. Ouvrir l'app

Scanner avec Expo Go le QR code affiché par `docker compose -f compose.dev.yml logs -f frontend`.

## 6. Vérifier

| Service | URL |
| --- | --- |
| API | http://localhost:3000 |
| Swagger | http://localhost:3000/api/docs |
| Service IA | http://localhost:8000/health |
