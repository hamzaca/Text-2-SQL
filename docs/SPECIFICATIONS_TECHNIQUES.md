# Spécifications techniques

Ce document décrit comment construire Text-2-SQL. Il complète [ARCHITECTURE.md](ARCHITECTURE.md), qui reste la référence pour les composants et les principes. Le besoin est dans les [spécifications fonctionnelles](SPECIFICATIONS_FONCTIONNELLES.md).

Statuts : **Décidé**, **Proposé** (à valider), **À définir**. Aucun code n'existe encore.

## Technologies

| Partie | Choix | Statut | Raison |
|---|---|---|---|
| Front | Angular | Décidé | Choix du projet |
| Back | Python | Décidé | Bibliothèques solides pour le LLM, le SQL et l'évaluation |
| API | FastAPI | Décidé | Le front Angular a besoin d'une API HTTP |
| Contrôle SQL | sqlglot | Proposé | Vrai parseur SQL, compatible avec plusieurs dialectes |
| Tests du back | pytest | Proposé | Standard en Python |
| Traduction de l'interface | `@angular/localize` | Proposé | Outil officiel d'Angular, suffisant pour deux langues |
| Base de données | À définir | À définir | Fixe le dialecte SQL et le filtrage des lignes |
| Fournisseur LLM | À définir | À définir | Dépend du droit d'envoyer les données à l'extérieur |
| Fournisseur d'identité | À définir | À définir | |
| Hébergement | À définir | À définir | |

Les versions seront fixées à la création du code.

## Répartition front et back

```mermaid
flowchart LR
    NG["Front Angular"] -->|"HTTPS + jeton"| API["API"]
    API --> CACHE["Cache SQL"]
    CACHE -->|"déjà connue"| CTRL["Contrôle SQL"]
    CACHE -->|"nouvelle"| AGENT["Agent"]
    AGENT <-->|"requête ou refus"| CTRL
    CTRL --> DB[("Base en lecture seule")]
    DB -->|"lignes ou erreur"| AGENT
    AGENT <--> LLM["Service LLM"]
```

- **Le front affiche et envoie.** Il ne contient ni règle de sécurité, ni clé d'API, ni appel direct au LLM ou à la base.
- **Le back décide.** Il vérifie le jeton, le rôle, le budget, le SQL et les limites de l'agent.

## API

Contrat proposé. Une seule route suffit pour commencer : `POST /api/questions`.

### Requête

```json
{
  "question": "How many orders were placed in 2025?",
  "langue_interface": "fr",
  "precisions": []
}
```

- `langue_interface` vaut `fr` ou `en`. Elle fait partie de la clé du cache et sert de langue de réponse si celle de la question n'est pas claire.
- `precisions` contient les échanges précédents, sous la forme `{"question": "...", "reponse": "..."}`. Le serveur ne garde donc pas de conversation en mémoire.
- L'utilisateur et le rôle viennent du jeton, jamais du corps de la requête.
- La longueur de la question et le nombre de précisions sont plafonnés. Valeurs : À définir.

### Réponse

Exemple fictif :

```json
{
  "statut": "reponse",
  "langue": "en",
  "message": "1,284 orders were placed in 2025.",
  "sql": "SELECT COUNT(*) AS nb FROM commandes WHERE ...",
  "hypotheses": ["Cancelled orders are included."],
  "colonnes": ["nb"],
  "lignes": [[1284]],
  "partiel": false
}
```

| `statut` | Sens | Champs utiles |
|---|---|---|
| `reponse` | L'agent a répondu | Tous |
| `precision` | L'agent pose une question | `langue`, `message` |
| `echec` | Aucune réponse fiable, ou limite atteinte | `langue`, `message` |

| Code HTTP | Cas |
|---|---|
| 200 | Demande traitée, quel que soit le `statut` |
| 401 | Jeton absent ou invalide |
| 422 | Requête mal formée |
| 429 | Budget épuisé |
| 503 | LLM ou base indisponible |

Les erreurs détaillées vont dans les traces, jamais dans la réponse HTTP.

## Front Angular

- **Étape 3** : une page de test avec la question, la réponse, le tableau, le SQL et les hypothèses.
- **Étape 5** : la même application reçoit le SSO, les demandes de précision, le message de budget et l'interface bilingue.
- Les valeurs venant de la base sont affichées comme du texte, jamais injectées en HTML.
- `@angular/localize` produit une version de l'application par langue. Changer de langue recharge la page.

Avant le SSO, la page de test utilise des identités de test avec de vrais rôles. Elles n'existent qu'en développement et ne peuvent pas être activées en production (proposé).

## Français et anglais

| Sujet | Règle proposée |
|---|---|
| Langue de la réponse | L'agent renvoie la langue détectée (`fr` ou `en`). Le back refuse toute autre valeur et utilise alors `langue_interface`. |
| Prompt | Un seul prompt pour les deux langues. La langue de réponse est un paramètre. |
| Catalogue | Chaque définition métier a ses termes français et anglais, reliés à la même règle SQL. |
| Messages fixes | Traduits dans le code, sans appel au LLM. |
| Nombres et dates | Le tableau reçoit des valeurs brutes. Le front les met en forme selon la langue de l'interface. |
| Évaluation | Chaque question existe dans les deux langues avec le même SQL de référence. Le score est mesuré par langue. |

## Cache SQL

**Décidé** :
- Le cache enregistre le SQL validé et ses hypothèses, jamais le résultat. La réponse affiche donc toujours ses hypothèses, sans nouvel appel au LLM pour les retrouver.
- La clé contient la question normalisée, la langue de l'interface, le rôle et la version du schéma.
- La clé utilise la langue de l'interface, car celle de la question n'est détectée que par l'agent, après la lecture du cache. Sans elle, une question identique dans les deux langues, comme « Top 10 clients 2025 », pourrait afficher des hypothèses dans la mauvaise langue.

Les règles d'invalidation sont dans [Cache](ARCHITECTURE.md#cache).

## Sécurité

- **Contrôle SQL** : une seule instruction en lecture, tables et fonctions autorisées, `LIMIT` imposé. Le SQL du cache y passe aussi.
- **Base** : compte sans droit d'écriture, délai maximal, filtrage des tables et des lignes selon l'utilisateur.
- **Secrets** : fournis par l'environnement, jamais dans le dépôt ni dans le front.
- **Contenu de la base** : traité comme une donnée, jamais comme une instruction.

Le détail est dans [Contrôle SQL](ARCHITECTURE.md#contrôle-sql) et [Auth et droits](ARCHITECTURE.md#auth-et-droits).

## Limites

| Limite | Valeur |
|---|---|
| Étapes de l'agent | 8 (valeur de départ) |
| Corrections | 3 (valeur de départ) |
| Lignes renvoyées | À définir |
| Délai d'une requête SQL | À définir |
| Délai total d'une question | À définir |
| Tokens par question | À définir |

Pour savoir si un résultat est partiel, le back demande une ligne de plus que la limite et ne la renvoie pas (proposé).

## Organisation du dépôt

Le dossier `docs/` existe. Les trois autres sont proposés et seront créés avec le code :

```text
docs/         documentation, avec les images dans docs/images/
backend/      API, agent, contrôle SQL, service LLM et tests
frontend/     application Angular
evaluation/   questions de référence en français et en anglais
```

## Tests

| Niveau | Ce qui est vérifié | LLM |
|---|---|---|
| Contrôle SQL | Écritures, instructions multiples, tables et fonctions interdites sont refusées | Non |
| Droits | Deux rôles obtiennent des lignes différentes avec le même SQL | Non |
| Cache | Un SQL du cache passe par le contrôle et respecte le rôle | Non |
| API | Codes HTTP, statuts, jeton invalide, budget épuisé | Simulé |
| Agent | Arrêt à 8 étapes et à 3 corrections | Simulé |
| Évaluation | Résultats comparés à la référence, par langue, cache désactivé | Réel |

## À trancher

- **Choix proposés** : valider sqlglot, pytest et `@angular/localize`.
- **Précisions et cache** : proposition de ne pas utiliser le cache quand la question contient des précisions.
- **Attente** : réponse en une fois pour commencer. Affichage progressif seulement si les mesures le justifient.

Les autres décisions en attente sont dans [ARCHITECTURE.md](ARCHITECTURE.md#décisions-à-prendre).
