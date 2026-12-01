# Infrastructure de développement

## Serveur de dev

VM Linux sur Proxmox ([console](https://pve.gregly.ovh/#v1:0:=qemu%2F102:4:::::8::)), conteneurs Docker : front, back, PostgreSQL (volume persistant), service IA.

`deploy/deploy-dev.sh` déploie le dernier commit de `dev` validé par la CI : sauvegarde `pg_dump`, migrations, recréation des conteneurs, contrôle de santé.

## Sans Docker

| Partie | Stack | Commande |
| --- | --- | --- |
| Front | React Native + Expo ([setup](https://docs.expo.dev/get-started/set-up-your-environment/)) | `npm run web` · `npm run ios` · `npm run android` |
| Back | NestJS + Prisma | `npm run start:dev` |
| Base | PostgreSQL | — |

Avec Docker : [16. Installation](16-Manuel-installation).
