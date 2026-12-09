# Primeo

Primeo met en relation des **commerçants** et des **installateurs certifiés RGE**.

Un commerçant estime en quelques minutes les aides et les économies possibles pour son local (prime CEE, solaire), puis peut être mis en relation avec un installateur de sa zone.

## Les trois rôles

| Rôle (API) | Qui | Peut faire |
|---|---|---|
| `MERCHANT` | Commerçant | Simuler (même sans compte), retrouver et supprimer ses simulations, demander une mise en relation, gérer son compte, exporter ou supprimer ses données. |
| `RENOVATION_PRO` | Installateur | Gérer son profil (SIRET, n° RGE, zones, spécialités) et ses justificatifs, voir les demandes qui lui sont attribuées, gérer son abonnement. Son profil est validé à la main par un administrateur. |
| `ADMIN` | Administrateur | Valider ou refuser les installateurs, consulter simulations, demandes et messages, mettre à jour les barèmes. Chaque action est tracée. Ne peut pas être créé par l'inscription publique. |

## Fonctionnalités

| Fonctionnalité | Front | API (contrat) | Back |
|---|---|---|---|
| Inscription, connexion, session | ✅ | ✅ | ❌ |
| Simulateur sur la page d'accueil (3 étapes + résultat) | ✅ | ✅ | ❌ |
| Rattacher une simulation anonyme au compte | ✅ | ✅ | ❌ |
| Historique des simulations (espace commerçant) | ❌ | ✅ | ❌ |
| Parcours installateur (profil, justificatifs, validation) | ❌ | ❌ | ❌ |
| Demande de mise en relation | ❌ | ❌ | ❌ |
| Espace d'administration | ❌ | 🟡 (liste des utilisateurs) | ❌ |
| Offres et paiement Stripe (mode test) | ❌ | ❌ | ❌ |
| Pages légales, cookies, contact | 🟡 | ❌ | ❌ |

### Règles produit à respecter

- Le **calcul se fait uniquement côté serveur**, avec des barèmes datés stockés en base (modifiables sans redéployer). Chaque simulation garde le barème et la version du moteur utilisés.
- La prime CEE et le solaire sont **présentés séparément** : la prime CEE ne réduit jamais le coût du solaire.
- Les résultats sont présentés comme des **estimations**, avec la date des barèmes.
- Tous les textes visibles sont **en français, sans anglicismes** (« demande » et non « lead », « tableau de bord » et non « dashboard »).
- Aucun chiffre, témoignage ou compteur inventé. Aucune mention d'intelligence artificielle.
- Aucune clé secrète dans le navigateur ; les droits (rôle, accès payant) sont toujours vérifiés par le serveur.

## Structure du dépôt

```
primeo/
├── client/        Front Nuxt 4 (Vue, Tailwind, daisyUI)
├── api/           Back Spring Boot (Java 21, JPA, PostgreSQL)
└── openapi.yaml   Contrat d'API, source de vérité entre front et back
```

## Pages du wiki

- [[Installation]] : lancer le front, le mock et le back
- [[Contrat d'API|Contrat-API]] : routes, mock Prism, comment faire évoluer le contrat
- [[Conventions]] : branches, commits, demandes de fusion, langue du code
