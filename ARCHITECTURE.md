# Text-2-SQL : architecture

Un utilisateur pose une question en français ou en anglais. Un agent la traduit en SQL, l'exécute en lecture seule et renvoie la réponse avec le SQL et les hypothèses retenues.

Version visuelle : [tableau blanc](https://claude.ai/artifact/9D9MGBtdVZcyQAfsxrX1Yh) (privé tant qu'il n'est pas partagé).

## Principes

1. **La sécurité est dans le code, jamais dans le prompt.** Une consigne donnée au LLM n'est pas une protection.
2. **Le pire bug est silencieux.** Un SQL qui plante se voit. Un SQL faux qui s'exécute, non.
3. **Un seul agent, borné.** Pas de multi-agents tant que les mesures ne le justifient pas.
4. **Un seul point d'accès au LLM.** C'est lui qui compte les tokens et les coûts.

## Vue d'ensemble

```mermaid
flowchart TB
    UI["Interface"] --> AUTH["Auth SSO<br/>identité et rôle"]
    AUTH --> QUOTA["Quota<br/>budget par utilisateur"]
    QUOTA --> CACHE["Cache SQL"]

    CACHE -->|"nouvelle question"| S1
    CACHE -->|"déjà connue"| CTRL

    subgraph AGENT["Agent : 8 étapes maximum"]
        S1["1. Comprendre<br/>choisir les tables"] --> S2["2. Écrire<br/>la requête SQL"]
        S3["3. Vérifier<br/>vide, doublons, totaux"] -->|"3 corrections max"| S2
        S1 -->|"si ambigu"| ASK["Demander une précision"]
    end

    CAT[("Catalogue<br/>schéma, définitions")] --> S1
    S2 -->|"requête"| CTRL["Contrôle SQL<br/>SELECT seul, LIMIT, timeout"]
    CTRL -->|"refus"| S2
    CTRL -->|"SQL autorisé"| DB[("Base<br/>copie en lecture seule")]
    DB -->|"lignes ou erreur"| S3

    AGENT <--> LLM["Service LLM"]
    LLM <--> PROV["Fournisseur LLM"]
    LLM -->|"tokens utilisés"| TRACE["Traces et coûts"]
    TRACE -->|"budget restant"| QUOTA
    TRACE --> EVAL["Évaluation"]

    ASK --> UI
    S3 -->|"réponse + SQL + hypothèses"| UI

    classDef controle fill:#ffd8a8,stroke:#d9730d,color:#1a1a1a
    classDef cache fill:#b2f2bb,stroke:#2b8a3e,color:#1a1a1a
    classDef llm fill:#e5dbff,stroke:#6741d9,color:#1a1a1a
    class AUTH,QUOTA,CTRL controle
    class CACHE,CAT cache
    class S1,S2,S3,LLM,PROV llm
```

Orange : peut refuser la demande. Vert : cache. Violet : appel LLM payant.

## Parcours d'une question

1. L'utilisateur est authentifié, son rôle est chargé et son budget vérifié.
2. Le cache est consulté.
   - **Question connue** : le SQL enregistré va directement au contrôle SQL.
   - **Question nouvelle** : l'agent choisit les tables et écrit le SQL. Si la question est ambiguë, il demande une précision.
3. Le contrôle SQL accepte ou refuse la requête. **Aucun chemin ne le contourne, cache compris.**
4. La base exécute la requête avec les droits de l'utilisateur.
5. L'agent vérifie le résultat et corrige si besoin, 3 fois au maximum.
6. L'utilisateur reçoit la réponse, le SQL et les hypothèses. Un SQL validé est ajouté au cache avec ses hypothèses.

Si une limite est atteinte, l'agent répond qu'il n'a pas réussi. Il n'invente jamais de résultat.

## Composants

### Auth et droits
- Connexion SSO. Le rôle vient du jeton vérifié côté serveur, jamais de la question ni du LLM.
- Le rôle suit la requête jusqu'à la base, qui filtre elle-même les tables et les lignes visibles.
- Le compte technique de l'application n'a aucun droit d'écriture.

### Quota
- Budget par utilisateur et par période, vérifié avant chaque question.
- Plafond de tokens par question, pour arrêter un agent qui s'emballe.

### Cache

| Cache | Contenu | Clé | Invalidation |
|---|---|---|---|
| SQL | Requête validée et hypothèses, pas le résultat | Question normalisée + langue de l'interface + rôle + version du schéma | Changement de schéma ou de définition |
| Catalogue | Schéma et définitions métier | Version du schéma | Changement de schéma ou de définition |
| Prompt | Début fixe du prompt, si le fournisseur le permet | Géré par le fournisseur | Géré par le fournisseur |

Deux pièges :
- **Dates relatives.** « Le mois dernier » doit donner un SQL calculé depuis la date du jour. Avec une date écrite en dur, le cache devient faux le mois suivant.
- **Questions proches.** « Ventes 2025 » et « ventes 2026 » se ressemblent beaucoup. Commencer par une correspondance exacte, pas par similarité.

### Agent

| Outil | Rôle |
|---|---|
| `chercher_tables(question)` | Trouver les tables pertinentes |
| `decrire_table(nom)` | Colonnes, clés, définitions métier |
| `executer_sql(requete)` | Passer par le contrôle, puis exécuter |
| `demander_precision(question)` | Interroger l'utilisateur |
| `repondre(sql, resultat, hypotheses)` | Terminer |

Limites de départ : 8 étapes, 3 corrections. À ajuster après les premières mesures.

Le contenu de la base est une **donnée, pas une instruction** : un champ texte peut contenir une consigne destinée à tromper l'agent.

### Service LLM
- Seul composant qui connaît la clé d'API et le fournisseur, donc on peut en changer sans toucher à l'agent.
- Gère les délais, les nouvelles tentatives et le comptage des tokens.
- Commence par un petit modèle et passe au grand en cas d'échec (plus tard, voir l'ordre de construction).

### Contrôle SQL
Le SQL est analysé par un vrai parseur, pas par des expressions régulières. Tout ce qui n'est pas explicitement autorisé est refusé :
- une seule instruction, en lecture ;
- tables et fonctions présentes dans une liste autorisée ;
- `LIMIT` imposé ;
- délai maximal appliqué par la base.

La lecture seule côté base reste indispensable : c'est la deuxième barrière si le contrôle laisse passer une requête.

### Catalogue
Pour chaque table : description, colonnes, valeurs codées, clés et jointures. S'y ajoutent les définitions métier (« client actif », « chiffre d'affaires » HT ou TTC) et quelques exemples de questions avec leur SQL.

### Traces et coûts
Pour chaque question : utilisateur, étapes, appels d'outils, SQL, erreurs, tokens, durée et coût.

```text
coût d'une question = somme, pour chaque appel LLM, de :
    tokens d'entrée × prix d'entrée + tokens de sortie × prix de sortie
```

Leviers, du plus simple au plus complexe : limiter les étapes, n'envoyer que les tables utiles, tronquer les résultats renvoyés au LLM, activer le cache, utiliser un petit modèle.

### Évaluation
- 50 à 100 questions réelles avec leur SQL de référence, validé par quelqu'un qui connaît les données.
- On compare les **résultats**, pas le texte du SQL.
- Le jeu de test contient aussi des questions ambiguës, sans réponse possible et interdites par le rôle.
- Le cache est désactivé pendant l'évaluation, sinon on mesure le cache et non l'agent.

À chaque version : % de bonnes réponses, nombre d'étapes, coût et durée par question.

## Ordre de construction

| Étape | Contenu | Terminé quand |
|---|---|---|
| 1 | Jeu de test et version sans agent (schéma + prompt, un appel) | Un score de référence existe |
| 2 | Base en lecture seule, contrôle SQL, auth et droits | Les requêtes interdites sont refusées par des tests, sans LLM |
| 3 | Agent avec limites, service LLM, traces et coûts | Chaque étape est lisible dans une trace |
| 4 | Analyse des échecs et catalogue enrichi | L'agent fait mieux que la version sans agent |
| 5 | Interface, demande de précision, quota | Un utilisateur réel peut s'en servir |
| 6 | Cache SQL, petit puis grand modèle | Le coût baisse sans perte de qualité |

Si l'agent ne bat pas la version sans agent à l'étape 4, on garde la version simple.

## Décisions à prendre

- [ ] **Base de données** : laquelle ? Elle fixe le dialecte SQL et la façon de filtrer les lignes.
- [ ] **Données** : peuvent-elles sortir chez un fournisseur externe ? L'étape 3 envoie des lignes de résultat au LLM. Si non, il faut un modèle hébergé en interne.
- [ ] **Périmètre** : quelles tables pour la première version ? Cible conseillée : 5 à 10.
- [ ] **Budget** : quel montant par utilisateur et par mois ?
- [ ] **Connexion** : quel fournisseur d'identité ?
- [ ] **Traces** : combien de temps les garder, et qui peut les lire ? Elles contiennent des questions et des données réelles.
