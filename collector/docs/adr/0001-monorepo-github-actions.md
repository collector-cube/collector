# ADR 0001 : Monorepo GitHub et GitHub Actions

- Statut : proposé
- Date : 16/12/2026

## Contexte
Socle commun pour 3 personnes, microservices polyglottes, factory logicielle avec agents IA.

## Décision
Un monorepo GitHub, dans une organisation dédiée au groupe, avec GitHub Actions pour la CI/CD.

## Raisons
- Meilleure intégration des agents IA (Claude Code Action, Copilot) pour la factory.
- Un seul endroit pour le socle : pipeline commun, manifests, conventions.
- Outils de sécurité transverses disponibles (Gitleaks, Semgrep, KICS, Trivy, Dependabot).

## Conséquences
- Paire CI/CD comparée : GitHub Actions vs GitLab CI.
- Surveiller les minutes Actions si le dépôt est privé (runner auto-hébergé dans le cluster si besoin).
- Permissions minimales du `GITHUB_TOKEN` et relecture humaine obligatoire du code produit par les agents.
