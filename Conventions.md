# Conventions

## Langue

- **Code en anglais** : variables, fonctions, fichiers, routes, champs de l'API, messages de commit.
- **Interface en français** : tous les textes visibles par l'utilisateur, sans anglicismes.

## Branches

| Branche | Rôle |
|---|---|
| `main` | Version en production. Protégée. |
| `develop` | Branche d'intégration. Toutes les demandes de fusion partent vers `develop`. |
| `<type>/<sujet>` | Une branche par tâche, créée depuis `develop`. Ex. `feat/simulator`, `fix/login-redirect`. |

## Commits

Format [Conventional Commits](https://www.conventionalcommits.org/fr/), **avec une portée obligatoire** :

```
<type>(<portée>): <description>
```

### Portées

| Portée | Dossier |
|---|---|
| `client` | `client/` : front Nuxt |
| `api` | `api/` : back Spring Boot |
| `contract` | `openapi.yaml` |
| `repo` | Le reste : racine du dépôt, CI, outils, configuration partagée |

Si un commit touche deux portées, découpez-le en deux commits. Exception : une évolution du contrat avec son implémentation ou ses types, qui peut rester groupée sous la portée principale.

### Types

| Type | Quand |
|---|---|
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction de bug |
| `refactor` | Changement de code sans effet visible |
| `style` | Mise en forme du code (pas le CSS d'une fonctionnalité : c'est `feat` ou `fix`) |
| `test` | Ajout ou correction de tests |
| `docs` | Documentation |
| `perf` | Performance |
| `chore` | Dépendances, configuration, outillage |
| `ci` | Intégration continue |

### Règles

- Description **en anglais**, à l'impératif, en minuscules, sans point final, 72 caractères maximum.
- Un commit = un changement cohérent.
- Changement cassant : `!` après la portée, et un pied de page `BREAKING CHANGE: …`.

### Exemples

```
feat(client): add 3-step simulator to the home page
fix(client): parse number inputs in the simulator
feat(api): implement POST /simulations
fix(api): reject roof areas above 20000 m²
feat(contract): add simulation routes and reference cases
docs(repo): update installation guide
chore(client): bump nuxt to 4.6.5
feat(contract)!: rename heatedArea to heatedAreaM2

BREAKING CHANGE: clients must send heatedAreaM2
```

## Demandes de fusion

- Une branche par tâche, une demande de fusion vers `develop`.
- **Relue et approuvée par un autre membre** avant fusion.
- Aucune fusion si l'intégration continue échoue.
- Toute modification de `openapi.yaml` est relue par une personne du front **et** une du back.
- Le titre de la demande de fusion suit le même format que les commits.
