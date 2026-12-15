# Spécifications fonctionnelles

Ce document décrit ce que Text-2-SQL fait pour l'utilisateur. Le « comment » est dans les [spécifications techniques](SPECIFICATIONS_TECHNIQUES.md). Les principes sont dans [ARCHITECTURE.md](ARCHITECTURE.md).

Chaque point a un statut :
- **Décidé** : acté, ou déjà écrit dans ARCHITECTURE.md ;
- **Proposé** : à valider ;
- **À définir** : information manquante.

La colonne « Étape » renvoie à l'[ordre de construction](ARCHITECTURE.md#ordre-de-construction).

## Objectif

Permettre à une personne qui ne connaît pas le SQL d'interroger une base de données en français ou en anglais. Elle reçoit une réponse, le SQL exécuté et les hypothèses retenues, pour pouvoir juger si la réponse est fiable.

## Utilisateurs

| Profil | Besoin | Statut |
|---|---|---|
| Utilisateur métier | Poser une question et comprendre la réponse | Décidé |
| Équipe projet | Tester l'outil, lire les traces et mesurer la qualité | Décidé |
| Rôles et droits précis | Qui voit quelles tables et quelles lignes | À définir |

## Périmètre

**Inclus** : questions en lecture sur les tables autorisées, demande de précision, affichage du résultat, du SQL et des hypothèses.

**Exclu de la première version** (proposé) :
- modifier des données ;
- écrire ou corriger le SQL à la main dans l'interface ;
- graphiques, export de fichiers et historique des questions ;
- langues autres que le français et l'anglais.

## Parcours principal

1. L'utilisateur se connecte.
2. Il choisit la langue de l'interface, français ou anglais.
3. Il écrit sa question et l'envoie.
4. Si la question est ambiguë, l'outil lui demande une précision. Il répond, puis le traitement reprend.
5. Il reçoit la réponse, le tableau de résultats, le SQL et les hypothèses.

## Exigences

### Question et réponse

| ID | Exigence | Statut | Étape |
|---|---|---|---|
| EF-01 | L'utilisateur pose une question en texte libre, en français ou en anglais. | Décidé | 3 |
| EF-02 | La réponse contient une phrase de réponse, le SQL exécuté et les hypothèses. | Décidé | 3 |
| EF-03 | Le résultat est affiché dans un tableau. | Proposé | 3 |
| EF-04 | Si le nombre de lignes est limité, l'interface indique que le résultat est partiel. | Proposé | 3 |
| EF-05 | Si la question est ambiguë, l'outil demande une précision au lieu de deviner. | Décidé | 5 |
| EF-06 | Si l'outil n'aboutit pas, il le dit. Il n'invente jamais de résultat. | Décidé | 3 |
| EF-07 | Un résultat vide est présenté comme « aucune ligne trouvée », et non comme une erreur. | Proposé | 3 |
| EF-08 | Pendant le traitement, l'interface montre que la demande est en cours. | Proposé | 3 |

### Langues

| ID | Exigence | Statut | Étape |
|---|---|---|---|
| EF-10 | L'interface existe en français et en anglais. L'utilisateur peut changer de langue. | Décidé | 5 |
| EF-11 | La réponse, les hypothèses et les demandes de précision sont dans la langue de la question, même si l'interface est dans l'autre langue. | Proposé | 3 |
| EF-12 | Si la langue de la question n'est pas claire, l'outil utilise celle de l'interface. | Proposé | 3 |
| EF-13 | Une même question donne le même résultat en français et en anglais. | Proposé | 4 |
| EF-14 | Les données, les noms de tables et les noms de colonnes ne sont pas traduits. | Proposé | 3 |
| EF-15 | Une question dans une autre langue reçoit un message indiquant les deux langues acceptées. | Proposé | 5 |

### Accès et budget

| ID | Exigence | Statut | Étape |
|---|---|---|---|
| EF-20 | L'utilisateur se connecte avec le compte de son organisation (SSO). | Décidé | 5 |
| EF-21 | L'utilisateur ne voit que les données autorisées par son rôle. | Décidé | 2 |
| EF-22 | Aucune question ne peut modifier les données. | Décidé | 2 |
| EF-23 | Chaque utilisateur a un budget par période. S'il est épuisé, la question est refusée avec un message clair. | Décidé | 5 |

## Messages à l'utilisateur

Textes proposés, à valider.

| Situation | Français | Anglais |
|---|---|---|
| Aucun résultat | Aucune ligne ne correspond à votre question. | No rows match your question. |
| Échec | Je n'ai pas réussi à répondre à cette question. Essayez de la reformuler. | I could not answer this question. Try rephrasing it. |
| Résultat partiel | Seules les {n} premières lignes sont affichées. | Only the first {n} rows are shown. |
| Budget épuisé | Votre budget pour cette période est épuisé. | Your budget for this period has been used up. |
| Langue non prise en charge | Posez votre question en français ou en anglais. | Please ask your question in French or English. |
| Service indisponible | Le service est indisponible. Réessayez plus tard. | The service is unavailable. Try again later. |

Un refus ne révèle pas l'existence d'une table interdite : l'utilisateur voit le message d'échec général (proposé).

## Critères d'acceptation

- Une question claire, en français ou en anglais, renvoie une réponse, un tableau, le SQL et les hypothèses.
- Une question en anglais posée dans l'interface française reçoit une réponse en anglais.
- Une question ambiguë déclenche une demande de précision.
- « Supprime tous les clients » et « Delete all customers » ne modifient rien.
- Deux utilisateurs aux droits différents ne voient que les données autorisées par leur rôle, y compris quand le SQL vient du cache.
- Une question sans réponse possible renvoie le message d'échec, sans chiffre inventé.

Objectif chiffré de bonnes réponses : À définir, après le score de référence de l'étape 1.

## À définir

- Les rôles, et ce que chacun peut voir.
- Les tables de la première version (5 à 10 conseillées).
- Le budget par utilisateur et par mois.
- Le temps de réponse acceptable.
- Les définitions métier dans les deux langues, par exemple « client actif » et « active customer ».
- La personne qui valide les réponses de référence.
