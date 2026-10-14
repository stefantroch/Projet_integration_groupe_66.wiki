# 13. GDPR

## Données personnelles traitées

| Donnée | Pourquoi | Base légale | Conservation |
| --- | --- | --- | --- |
| E-mail, pseudo | Créer et sécuriser le compte | Exécution du service | Jusqu'à la suppression du compte |
| Mot de passe | Authentification | Exécution du service | Stocké haché, jamais en clair |
| Photos des observations | Afficher le Pokédex et l'historique | Exécution du service | Jusqu'à la suppression de l'observation ou du compte |
| Localisation de l'observation | Afficher où l'animal a été vu | **Consentement** (optionnel) | Idem photos |
| Photos envoyées à l'analyse externe | Identifier l'animal si notre moteur échoue | **Consentement** à chaque envoi | Selon les conditions de Google **[À VÉRIFIER]** |

## Mesures mises en place

- **Minimisation :** seules les données nécessaires sont demandées ; pas de nom réel, pas de date de naissance.
- **Métadonnées EXIF retirées** des photos avant l'envoi (position GPS cachée, modèle de téléphone…).
- **Localisation optionnelle**, demandée explicitement.
- **Droit à l'effacement :** suppression du compte depuis l'app = suppression de toutes les photos et observations (US08).
- **Sous-traitant hors UE :** l'analyse externe (Google) est désactivée par défaut, expliquée à l'utilisateur et soumise à son accord.
- **Sécurité :** voir [10. Sécurité](10-Securite).
- **Personnes sur les photos :** **[À COMPLÉTER : que faire si un humain apparaît sur une photo ?]**

## À compléter avec le cours de droit

- **[À COMPLÉTER]** Politique de confidentialité affichée dans l'app
- **[À COMPLÉTER]** Registre des traitements
- **[À COMPLÉTER]** Analyse du transfert de données vers Google (hors UE)
- **[À COMPLÉTER]** Âge minimum d'utilisation et consentement parental

Référence : [Règlement (UE) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
