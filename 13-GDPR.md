# 13. GDPR

## Données traitées

| Donnée | Pourquoi | Base légale | Conservation |
| --- | --- | --- | --- |
| E-mail, pseudo | Compte | Exécution du service | Jusqu'à suppression du compte |
| Mot de passe | Authentification | Exécution du service | Haché, jamais en clair |
| Photos (5 max par animal) | Collection | Exécution du service | Jusqu'à suppression du compte |
| Session (IP, navigateur) | Sécurité de la connexion | Intérêt légitime | 24 h |

## Mesures

- **Minimisation :** ni nom réel, ni date de naissance, ni localisation.
- **EXIF retiré** avant l'envoi : la photo est réencodée en JPEG (GPS, modèle du téléphone supprimés).
- **Aucun tiers :** photos analysées uniquement sur nos machines.
- **Photo gardée seulement si utile :** une photo non reconnue n'est jamais enregistrée.
- **Effacement :** la suppression d'un compte efface en une transaction ses photos (fichiers compris), déblocages, trophées et sessions.
- **Humain sur une photo :** le modèle ne connaît que 5 animaux ; une photo de personne n'est pas reconnue et n'est donc pas gardée. Si une personne apparaît à côté d'un animal reconnu, la photo est gardée mais n'est jamais montrée aux autres utilisateurs.
- **Sécurité :** [10. Sécurité](10-Securite).

## Limites

- L'utilisateur ne peut pas encore supprimer son compte lui-même : il doit passer par un administrateur (US08 partielle).
- Pas de politique de confidentialité dans l'app ni de registre des traitements.
- Pas d'âge minimum ni de consentement parental, alors que les enfants font partie du public.

Référence : [Règlement (UE) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
