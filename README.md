# Text-2-SQL

Text-2-SQL traduit une question posée en français ou en anglais en requête SQL, l'exécute en lecture seule et renvoie la réponse avec le SQL et les hypothèses retenues.

C'est un projet de stage.

## État actuel

Le projet est en phase de conception. **Il n'y a pas encore de code.**

| Existe | Prévu |
|---|---|
| Document d'architecture | Jeu de test et version sans agent |
| Schéma visuel (HTML et image) | Contrôle SQL, authentification et droits |
| Spécifications fonctionnelles et techniques | Agent, service LLM, traces et coûts |
| | Interface, quota et cache |

Pour commencer, lisez ce README, puis [ARCHITECTURE.md](docs/ARCHITECTURE.md). Le premier travail à faire est l'étape 1 de la [feuille de route](#feuille-de-route).

## Exemple

Cet exemple est **fictif** : les tables et les colonnes sont inventées, et le dialecte SQL reste à définir.

Question :

> Quels sont les 5 clients qui ont passé le plus de commandes en 2025 ?

SQL attendu :

```sql
SELECT c.id, c.nom, COUNT(*) AS nb_commandes
FROM clients AS c
JOIN commandes AS co ON co.client_id = c.id
WHERE co.date_commande >= '2025-01-01'
  AND co.date_commande < '2026-01-01'
GROUP BY c.id, c.nom
ORDER BY nb_commandes DESC
LIMIT 5;
```

Hypothèse affichée avec la réponse : les commandes annulées sont comptées.

## Fonctionnement

```mermaid
flowchart LR
    Q["Question"] --> CACHE["Cache SQL"]
    CACHE -->|"déjà connue"| CTRL["Contrôle SQL"]
    CACHE -->|"nouvelle"| AGENT["Agent"]
    AGENT -->|"requête"| CTRL
    CTRL -->|"refus"| AGENT
    CTRL -->|"SQL autorisé"| DB[("Base en lecture seule")]
    DB -->|"lignes ou erreur"| AGENT
    AGENT --> R["Réponse, SQL et hypothèses"]
```

Si la question est déjà connue, le cache fournit le SQL. Sinon, l'agent choisit les tables et écrit la requête. Dans les deux cas, le SQL passe par le même contrôle avant d'atteindre la base. L'agent vérifie ensuite le résultat et corrige la requête si besoin. Si une limite est atteinte, il dit qu'il n'a pas réussi et n'invente pas de résultat.

Vue complète, avec l'authentification, le quota, le service LLM et les traces :

![Architecture de Text-2-SQL : le SQL du cache et celui de l'agent passent par le même contrôle avant la base](docs/images/architecture_text2sql.png)

## Règles à ne jamais casser

- **La sécurité est dans le code, jamais dans le prompt.** Une consigne donnée au LLM n'est pas une protection.
- **Toute requête passe par le contrôle SQL**, cache compris.
- **La base est en lecture seule** et applique elle-même les droits de l'utilisateur.
- **L'agent est limité à 8 étapes et 3 corrections.** Ce sont des valeurs de départ, à ajuster après les premières mesures.

## Installation et lancement

À compléter quand le code existera.

## Feuille de route

Une case est cochée seulement si un fichier du dépôt le prouve.

- [ ] **Étape 1** : jeu de test et version sans agent
- [ ] **Étape 2** : base en lecture seule, contrôle SQL, authentification et droits
- [ ] **Étape 3** : agent avec limites, service LLM, traces et coûts
- [ ] **Étape 4** : analyse des échecs et catalogue enrichi
- [ ] **Étape 5** : interface, demande de précision, quota
- [ ] **Étape 6** : cache SQL, petit puis grand modèle

Si l'agent ne fait pas mieux que la version sans agent à l'étape 4, on garde la version simple. Les critères de fin de chaque étape sont dans [ARCHITECTURE.md](docs/ARCHITECTURE.md#ordre-de-construction).

## Décisions en attente

- **Base de données** : à définir. Elle fixe le dialecte SQL et la façon de filtrer les lignes.
- **Données** : à définir. Peuvent-elles sortir chez un fournisseur externe ? Si non, il faut un modèle hébergé en interne.
- **Périmètre** : à définir. Quelles tables pour la première version ? Cible conseillée : 5 à 10.
- **Budget** : à définir. Quel montant par utilisateur et par mois ?
- **Connexion** : à définir. Quel fournisseur d'identité ?
- **Traces** : à définir. Combien de temps les garder, et qui peut les lire ?

## Documentation

- [ARCHITECTURE.md](docs/ARCHITECTURE.md) : document de référence, avec les composants, les limites et l'ordre de construction.
- [SPECIFICATIONS_FONCTIONNELLES.md](docs/SPECIFICATIONS_FONCTIONNELLES.md) : ce que l'outil fait pour l'utilisateur.
- [SPECIFICATIONS_TECHNIQUES.md](docs/SPECIFICATIONS_TECHNIQUES.md) : technologies (Angular, Python, FastAPI), API, langues et tests.
- [architecture.html](docs/architecture.html) : version visuelle, à ouvrir dans un navigateur.
