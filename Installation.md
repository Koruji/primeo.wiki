# Installation

## Prérequis

| Outil | Version | Pour |
|---|---|---|
| Node.js + pnpm | Node 20 ou plus | Front (`client/`) |
| Prism | `npm i -g @stoplight/prism-cli` | Mock de l'API |
| Java | 21 ou plus | Back (`api/`). Maven est fourni par `./mvnw`. |
| Docker | — | Base PostgreSQL locale |

## Front (`client/`)

```bash
cd client
pnpm install
cp .env.example .env   # NUXT_PUBLIC_API_BASE : adresse de l'API
pnpm dev               # http://localhost:3000
```

`NUXT_PUBLIC_API_BASE` vaut par défaut `http://localhost:4010` (le mock Prism).

## Mock de l'API (Prism)

Tant que le back n'implémente pas une route, le front travaille avec un mock généré depuis `openapi.yaml` :

```bash
cd client
pnpm mock:api          # http://localhost:4010
```

- Prism **ne calcule rien** : il valide la requête puis renvoie l'exemple du contrat. Par exemple, `POST /simulations` renvoie toujours le cas de référence n° 1, quoi qu'on saisisse.
- Choisir un autre exemple : en-tête `Prefer: example=case2`.
- Forcer une erreur : en-tête `Prefer: code=400` (ou `401`, `404`, `409`, `429`).
- Prism ne recharge pas le contrat : **relancez-le** après chaque modification de `openapi.yaml`.

## Back (`api/`)

Le back a besoin d'une base PostgreSQL. Sans elle, il ne démarre pas (« Failed to configure a DataSource »).

```bash
# 1. Base PostgreSQL
docker run -d --name primeo-db -p 5432:5432 \
  -e POSTGRES_DB=primeo -e POSTGRES_USER=primeo -e POSTGRES_PASSWORD=primeo \
  postgres:16

# 2. API
cd api
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/primeo \
SPRING_DATASOURCE_USERNAME=primeo \
SPRING_DATASOURCE_PASSWORD=primeo \
./mvnw spring-boot:run   # http://localhost:8080

# Tests
./mvnw test
```

Vérifier que l'API tourne : `curl localhost:8080/actuator/health`.

### À configurer côté back

- **Préfixe `/api`** : le contrat attend `http://localhost:8080/api`. Ajouter `server.servlet.context-path=/api` dans `application.properties`.
- **CORS** : autoriser l'origine du front (`http://localhost:3000` en local).

## Brancher le front sur le back

```bash
cd client
NUXT_PUBLIC_API_BASE=http://localhost:8080/api pnpm dev
```

## Secrets

Aucun secret dans le dépôt. Les mots de passe, clés Stripe, etc. passent par des variables d'environnement, documentées dans les fichiers `.env.example`.
