# ADR 0002 : Stratégie de branches et protections (GitFlow allégé)

- Statut : accepté
- Date : 17/12/2026

## Contexte

Le dépôt a démarré avec une seule branche `main`. Le groupe a ensuite renommé `main` en `master` et créé `develop`, devenue la branche par défaut. Il faut des règles claires pour savoir où l'on travaille, comment on fusionne et ce que GitHub empêche.

## Décision

| Branche | Rôle | Qui y écrit |
|---|---|---|
| `develop` | Intégration : le code fusionné et validé par la CI | Uniquement par Pull Request |
| `master` | Version livrée | Uniquement par une PR `develop` → `master` |
| `feat/…`, `fix/…`, `ci/…`, `docs/…`, `chore/…` | Une branche courte par tâche, créée depuis `develop` | Chaque développeur |

Méthodes de fusion :

- vers `develop` : **merge commit** ou **rebase and merge** ;
- vers `master` : **merge commit** uniquement.

Protections GitHub (rulesets `protection-develop` et `protection-master`) : PR obligatoire avec 1 approbation, contrôles de sécurité au vert, discussions résolues, pas de force-push ni de suppression de la branche, aucune exception, même pour les administrateurs. Le détail case par case est dans le document « Règles du dépôt GitHub ».

## Explications

**Pourquoi deux branches permanentes ?** `develop` reçoit le travail au fil de l'eau ; `master` ne bouge que lors d'une livraison. On peut donc toujours dire quelle version est « en production » et montrer, à la soutenance, une vraie étape de promotion dans le cycle de vie.

**Pourquoi pas de squash ?** Le squash (« Squash and merge » sur GitHub) regroupe tous les commits d'une PR en un seul. C'est propre, mais aucun membre du groupe ne le pratique. On reste sur merge et rebase, maîtrisés par tous : une méthode mal comprise crée plus de problèmes qu'elle n'en règle.

**Pourquoi « Require linear history » est décoché ?** Cochée, cette option interdit les commits de fusion : le bouton « Create a merge commit » serait grisé. Elle est incompatible avec le choix du merge.

**Pourquoi merge uniquement vers `master` ?** Si la PR `develop` → `master` était fusionnée en squash ou en rebase, GitHub créerait de nouveaux commits sur `master`, différents de ceux de `develop`. Les deux branches divergeraient et chaque livraison suivante produirait des conflits. Le merge commit garde les mêmes commits des deux côtés.

**Pourquoi aucune exception pour les administrateurs ?** Une règle contournable n'est pas une règle. Si un blocage survient, un administrateur peut s'ajouter temporairement à la liste d'exceptions, ce qui laisse une trace dans l'historique des réglages.

## Alternatives écartées

- **Une seule branche `main` (trunk-based)** : plus simple, mais ne montre pas d'étape de livraison.
- **GitFlow complet** (branches `release/…` et `hotfix/…`) : trop lourd pour 3 personnes et un POC.
