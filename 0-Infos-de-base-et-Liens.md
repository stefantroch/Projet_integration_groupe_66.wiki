## A. Membres du groupe + nom du projet + idée du projet
Troch Stéfan
Gildas Kockerols
Benjamin Junion
Gregory ly
Lucas Sch
Gaspard le S
Projet de d'une app éducative permettant de prendre en photo des animaux, et d'avoir acces a une fiche descriptive de l'animal. 
## B. lien vers le résumé des activités
## C. lien vers l'application
## D. lien vers le gestionnaire de sources
## E. lien vers le gestionnaire de tâches
## F. lien vers le gestionnaire de temps


# Cahier des charges — Animal Dex

Oct 12, 2026 · @Ben

## 1. Contexte et objectifs

Animal Dex est une application mobile (Android et iOS) de type Pokédex pour les animaux réels : l'utilisateur photographie ou importe une image, un moteur d'analyse d'image développé par l'équipe, sans IA, identifie l'espèce en comparant la photo à une base de photos de référence, puis l'ajoute à sa collection personnelle. Une web app réservée aux administrateurs gère le référentiel. Le projet est réalisé dans le cadre d'un cours par une équipe de 6 étudiants ; le backend est auto-hébergé dans des conteneurs Docker sur une infrastructure Proxmox.

**Objectifs du projet**

1. Permettre à un utilisateur d'identifier un animal à partir d'une photo, en quelques secondes.
2. Transformer chaque identification en découverte collectionnable, pour encourager l'observation de la nature.
3. Apporter une dimension éducative via une fiche par espèce.
4. Démontrer une chaîne complète : développement, conteneurisation, déploiement automatisé, supervision et sauvegarde sur une infrastructure maîtrisée par l'équipe.

## 2. Périmètre

Le MVP couvre la boucle complète photo → identification → collection. Le reste est priorisé en évolutions, livrées si le temps le permet.

| Fonctionnalité | MVP | Évolution | Hors périmètre |
| --- | --- | --- | --- |
| Création de compte, connexion, profil | X |  |  |
| Prise de photo / import d'image dans l'app mobile | X |  |  |
| Identification par le moteur d'analyse maison, avec score de similarité | X |  |  |
| Ajout au Pokédex personnel, historique des observations | X |  |  |
| Fiche éducative par espèce | X |  |  |
| Web app d'administration (fiches, photos de référence, comptes) | X |  |  |
| Analyse externe de secours (Google Cloud Vision) |  | X |  |
| Recherche et filtres dans le Pokédex |  | X |  |
| Badges et paliers de progression |  | X |  |
| Quiz sur les espèces découvertes |  | X |  |
| Carte des observations (géolocalisation) |  | X |  |
| Version web grand public (navigateur) |  |  | X |
| IA dans le moteur d'analyse maison |  |  | X |
| Publication sur le Play Store et l'App Store |  |  | X |
| Fonctions sociales (amis, partage, classement) |  |  | X |

Les utilisateurs passent uniquement par l'**app mobile** (React Native + Expo, Android et iOS), démontrée via Expo sans publication sur les stores. La **web app d'administration** est réservée à l'équipe.

## 3. Acteurs et rôles

| Acteur | Description | Droits principaux |
| --- | --- | --- |
| Visiteur | Personne non connectée | Ouvrir l'app, créer un compte, se connecter |
| Explorateur | Utilisateur inscrit, rôle par défaut | Depuis l'app mobile : identifier des animaux, gérer son Pokédex et son profil |
| Administrateur | Membre de l'équipe | Gérer les fiches espèces, les photos de référence et les comptes, via la web app d'administration |
| Opérateur | Membre de l'équipe (infra) | Déployer, superviser, sauvegarder et restaurer |
| Moteur d'analyse | Conteneur développé par l'équipe | Compare l'image aux photos de référence, renvoie les 3 espèces les plus ressemblantes avec un score |

L'opérateur n'est pas un rôle applicatif : il agit sur l'infrastructure, pas dans l'interface.

## 4. Exigences fonctionnelles

Priorités au format MoSCoW : **M** = indispensable au MVP, **S** = important, **C** = souhaitable si le temps le permet.

| ID | Exigence | Priorité |
| --- | --- | --- |
| EF01 | Créer un compte avec e-mail et mot de passe | M |
| EF02 | Se connecter, se déconnecter, réinitialiser son mot de passe | M |
| EF03 | Consulter et modifier son profil, supprimer son compte | S |
| EF04 | Prendre une photo avec la caméra du téléphone ou importer une image de la galerie (JPEG, PNG, HEIC) | M |
| EF05 | Envoyer l'image au moteur d'analyse maison et afficher les 3 espèces les plus ressemblantes avec un score de similarité | M |
| EF06 | Confirmer l'espèce proposée, en choisir une autre, ou relancer avec une nouvelle photo | M |
| EF07 | Signaler clairement un échec : aucun animal détecté, image illisible, service indisponible | M |
| EF08 | Enregistrer l'observation : photo, espèce, date, et lieu si l'utilisateur l'autorise | M |
| EF09 | Afficher le Pokédex : espèces découvertes et emplacements « à découvrir » | M |
| EF10 | Consulter la fiche d'une espèce : nom, nom scientifique, habitat, alimentation, statut de conservation, anecdote | M |
| EF11 | Voir toutes ses observations d'une même espèce et en supprimer une | S |
| EF12 | Rechercher et filtrer son Pokédex (nom, catégorie, date) | S |
| EF13 | Afficher sa progression : nombre d'espèces découvertes sur le total | S |
| EF14 | Débloquer des badges à des paliers (première découverte, 10 espèces, toutes les espèces d'une catégorie…) | C |
| EF15 | Répondre à un quiz généré à partir des espèces découvertes | C |
| EF16 | Administrateur (web app) : créer, modifier et archiver une fiche espèce, son illustration et ses photos de référence | M |
| EF17 | Administrateur : consulter, désactiver ou supprimer un compte utilisateur | S |
| EF18 | Si le moteur maison échoue, proposer une analyse externe de secours (Google Cloud Vision), après consentement de l'utilisateur et sous réserve de l'accord du professeur | C |

## 5. Exigences non fonctionnelles

| ID | Domaine | Exigence mesurable |
| --- | --- | --- |
| ENF01 | Performance | Résultat d'identification affiché en moins de 5 s pour une image de 5 Mo |
| ENF02 | Performance | Images redimensionnées et compressées dans l'app avant envoi |
| ENF03 | Qualité | Moteur maison seul : bonne espèce dans le top 3 pour au moins 50 % d'un jeu de test, objectif réajusté après la première mesure |
| ENF04 | Sécurité | Mots de passe hachés (bcrypt ou Argon2), HTTPS partout, jeton JWT conservé dans le stockage sécurisé du téléphone |
| ENF05 | Sécurité | Upload limité en taille (10 Mo) et en type de fichier ; métadonnées EXIF retirées avant stockage |
| ENF06 | Sécurité | Contrôle d'accès par rôle : un utilisateur ne voit que ses propres observations |
| ENF07 | RGPD | Consentement explicite pour la localisation ; suppression du compte = suppression des photos ; consentement avant tout envoi d'une photo à l'analyse externe |
| ENF08 | Compatibilité | App sur Android 10+ et iOS 16+ ; web app admin sur Chrome et Firefox récents |
| ENF09 | Ergonomie | Une identification faisable en 3 actions maximum depuis l'écran d'accueil |
| ENF10 | Disponibilité | Redémarrage automatique des conteneurs en cas de crash |
| ENF11 | Exploitabilité | Sauvegarde quotidienne de la base et des photos, restauration testée |
| ENF12 | Maintenabilité | Code versionné sur GitHub, revue par pull request, tests automatisés en CI |

## 6. Architecture technique et infrastructure

Chaque composant tourne dans son propre conteneur, orchestré par Docker Compose sur une VM Linux du cluster Proxmox ; une seconde VM gère supervision et sauvegardes.

&#91;embedded content: architecture cible · 2 VM, 6 conteneurs\]

L'app mobile parle uniquement à l'API. Le moteur d'analyse est isolé dans son conteneur ; c'est lui seul qui appelle l'analyse externe de secours (Google Cloud Vision), désactivable par variable d'environnement.

| Couche | Proposition (à valider) |
| --- | --- |
| Frontend | App mobile : React Native + Expo (TypeScript), Android et iOS · web app admin : React + TypeScript |
| Backend | NestJS (TypeScript) — appelle le moteur d'analyse Python en HTTP |
| Reconnaissance | Moteur maison en Python avec OpenCV (fonctions classiques, sans module d'IA), exposé par FastAPI · secours : Google Cloud Vision |
| Base de données | PostgreSQL |
| Reverse proxy | Traefik ou Nginx, certificat Let's Encrypt |
| CI/CD | GitHub Actions : lint, tests, build des images, déploiement |
| Supervision | Uptime Kuma, ou Prometheus + Grafana |

## 7. Données manipulées

Six entités suffisent pour le MVP ; badges et quiz s'ajoutent en évolution.

| Entité | Attributs principaux | Relations |
| --- | --- | --- |
| Utilisateur | id, e-mail, mot de passe haché, pseudo, rôle, date d'inscription | possède des observations |
| Espèce | id, nom commun, nom scientifique, catégorie, habitat, alimentation, statut de conservation, anecdote, illustration, archivée | a des photos de référence et des observations |
| Photo de référence | id, espèce, chemin de la photo, signature précalculée (histogramme de couleurs, contours, points-clés) | appartient à une espèce ; comparée à chaque analyse |
| Observation | id, utilisateur, espèce, chemin de la photo, date, latitude/longitude (optionnel), score de similarité | lie un utilisateur à une espèce |
| Analyse | id, image, top 3 et scores, source (moteur maison ou externe), statut (réussie, échouée, incertaine), durée | précède une observation confirmée |
| Badge *(évolution)* | id, nom, règle d'obtention, icône | obtenu par des utilisateurs |

Les photos sont stockées sur un volume Docker (ou un stockage objet type MinIO), pas dans la base : la base ne garde que leur chemin.

## 8. Contraintes, risques et hypothèses

**Contraintes**

- Hébergement imposé pour le backend : conteneurs Docker sur des VM Linux dans un cluster Proxmox.
- Projet scolaire : budget nul, durée limitée à un semestre ou une année.
- L'application doit rester accessible pour la démonstration finale.

**Risques**

| Risque | Impact | Parade |
| --- | --- | --- |
| Précision insuffisante du moteur maison (angles, fonds, lumière variables) | Élevé | Photos de référence variées ; combinaison de plusieurs critères (couleurs, contours, points-clés) ; analyse externe en secours ; objectif chiffré réaliste |
| Analyse trop lente quand la base de référence grossit | Moyen | Signatures précalculées et stockées ; temps d'analyse mesuré dès les premiers tests |
| Refus du professeur pour l'analyse externe (service d'IA) | Moyen | Fonction isolée et désactivable par variable d'environnement ; l'app fonctionne sans |
| Tests iOS : un Mac et un compte Apple payant sont nécessaires pour publier | Moyen | Tests via Expo Go et builds cloud Expo (EAS) ; aucune publication sur les stores |
| Résultats de l'analyse externe hors de la liste d'espèces | Faible | Mots-clés renvoyés filtrés sur la liste du Pokédex |
| Perte des données en cas de panne de VM | Moyen | Sauvegardes automatiques hors de la VM + test de restauration |

**Hypothèses**

- Le Pokédex couvre une liste fermée d'espèces, par exemple 100 à 150 animaux courants en Belgique et en Europe.
- Le moteur d'analyse est développé par l'équipe, sans IA : il compare la photo à une base de photos de référence par espèce, dont les signatures (couleurs, contours, points-clés) sont précalculées.

## 9. Livrables et critères de réussite

**Livrables**

1. App mobile Android et iOS et web app d'administration, connectées à une API déployée en HTTPS.
2. Dépôt GitHub : code, `docker-compose.yml`, workflows GitHub Actions, README d'installation.
3. Backlog GitHub : epics, user stories et tâches techniques avec critères d'acceptation.
4. Documentation technique : architecture, schéma de base de données, procédure de déploiement et de restauration.
5. Rapport d'évaluation du moteur d'analyse maison (jeu de test, taux de réussite, latence).
6. Démonstration finale.

**Le projet est réussi si :**

- [ ] Un utilisateur inscrit peut photographier un animal et le voir apparaître dans son Pokédex.
- [ ] Le moteur maison seul place la bonne espèce dans le top 3 pour au moins 50 % du jeu de test.
- [ ] Un push sur la branche principale déclenche les tests puis le déploiement sans intervention manuelle.
- [ ] Une restauration complète depuis une sauvegarde a été réalisée avec succès.

## 10. Points à valider avec l'équipe

- [ ] Nom définitif de l'application (« Animal Dex » est provisoire).
- [ ] Répartition des rôles entre les 6 membres (app mobile, web admin, backend, moteur d'analyse, infra).
- [ ] Dates clés imposées par le cours : rapport intermédiaire, livraison, démonstration.
- [ ] Accord du professeur pour l'analyse externe de secours (Google Cloud Vision) et pour OpenCV.
- [ ] Stack backend : NestJS pour l'API, Python (FastAPI + OpenCV) pour le moteur — décidé.
- [ ] Liste des espèces couvertes et nombre de photos de référence par espèce.
- [ ] Badges et quiz : dans le livrable final ou seulement en bonus.
