# Contrat d'API

Le fichier `openapi.yaml`, à la racine du dépôt, est la **source de vérité** entre le front et le back :

- le back implémente exactement ce qu'il décrit ;
- le front s'appuie dessus (types dans `client/app/types/api.ts`) et développe contre le mock Prism en attendant le back ;
- les exemples du contrat servent de jeux de données pour les tests.

## Routes

Base : `http://localhost:8080/api`. Authentification : en-tête `Authorization: Bearer <accessToken>`.

| Route | Accès | Rôle |
|---|---|---|
| `POST /auth/register` | Public | Inscription (`MERCHANT` ou `RENOVATION_PRO`) |
| `POST /auth/login` | Public | Connexion |
| `POST /auth/refresh` | Public | Renouveler le jeton d'accès |
| `POST /auth/logout` | Connecté | Révoquer le jeton de renouvellement |
| `GET /auth/me` | Connecté | Profil de l'utilisateur connecté |
| `GET /users` | `ADMIN` | Liste paginée des utilisateurs |
| `GET /users/{userId}` | `ADMIN` | Détail d'un utilisateur |
| `POST /simulations` | Public ou connecté | Calculer et enregistrer une simulation |
| `GET /simulations` | Connecté | Mes simulations (toutes pour `ADMIN`) |
| `GET /simulations/{id}` | Propriétaire ou `ADMIN` | Détail d'une simulation |
| `DELETE /simulations/{id}` | Propriétaire ou `ADMIN` | Supprimer une simulation |
| `POST /simulations/{id}/claim` | Connecté | Rattacher une simulation anonyme à son compte |

### Simulations sans compte

1. Un visiteur non connecté appelle `POST /simulations`. La réponse contient un `claimToken`.
2. Le front garde `{ id, claimToken }` dans le navigateur.
3. Juste après la connexion ou l'inscription, le front appelle `POST /simulations/{id}/claim` avec ce jeton (usage unique).

### Format des erreurs

Toutes les erreurs suivent le schéma `Error` :

```json
{
  "status": 400,
  "message": "Validation failed",
  "errors": [{ "field": "roofAreaM2", "message": "must be between 10 and 20000" }]
}
```

Le front traduit chaque `status` et chaque `field` en message français (`client/app/utils/apiError.ts`). Le back peut donc renvoyer des messages techniques en anglais.

## Faire évoluer le contrat

1. Modifier `openapi.yaml` dans une branche dédiée, avec un commit `feat(contract): …`.
2. Ajouter au moins un exemple de requête et de réponse pour chaque nouvelle route : le mock et les tests en dépendent.
3. Ne jamais casser une route existante sans prévenir l'autre côté (renommer un champ, rendre un champ obligatoire…).
4. Faire relire la demande de fusion par **une personne du front et une du back**.
5. Mettre à jour les types du front (`client/app/types/api.ts`) dans la même demande de fusion, ou juste après.

Conventions du contrat : chemins, champs et valeurs en anglais (`camelCase` pour les champs, `UPPER_SNAKE_CASE` pour les valeurs d'énumération).
