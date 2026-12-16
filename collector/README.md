# Collector.shop

Monorepo du projet Cube (CESI) : marketplace d'objets de collection entre particuliers.

## Structure

| Dossier | Contenu |
|---|---|
| `services/` | Un dossier par microservice (Makefile `lint` / `test` + Dockerfile obligatoires) |
| `frontend/` | Application web |
| `design-system/` | Charte graphique, tokens, Storybook |
| `deploy/base/` | Manifests Kubernetes communs (namespaces, quotas, NetworkPolicies, Ingress) |
| `deploy/overlays/` | Spécificités par environnement (`local`, `cloud`) |
| `docs/adr/` | Décisions d'architecture |
| `.github/workflows/` | CI/CD (GitHub Actions) |

## Flux de travail

1. Une issue par tâche.
2. Une branche courte par issue : `feat/…`, `fix/…`, `docs/…`, `ci/…`.
3. Messages de commit au format Conventional Commits : `feat(search): …`.
4. Pull Request vers `main`, au moins une relecture, tous les contrôles au vert.
5. `main` est protégée : pas de push direct, pas de force-push.

## Pipeline

- `security.yml` : contrôles transverses sur tout le dépôt (Gitleaks, Semgrep, KICS, Trivy).
- `_service-ci.yml` : pipeline commun réutilisable (lint, tests, build, scan d'image, publication sur ghcr.io).
- `service-<nom>.yml` : déclenche le pipeline commun quand le service change.
