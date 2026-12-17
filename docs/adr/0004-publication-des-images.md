# ADR 0004 : Publication des images Docker

- Statut : accepté
- Date : 17/12/2026

## Contexte

Chaque microservice produit une image Docker. Il faut décider quand la publier, où, avec quels noms (tags), et qui la déploie.

## Décision

- **Registre** : GitHub Container Registry, `ghcr.io/collector-cube/collector-<service>`.
- **Quand** : uniquement après fusion, c'est-à-dire sur un push vers `develop` ou `master`. Jamais sur une Pull Request.
- **Tags** : chaque image publiée reçoit deux tags.

| Branche | Tag fixe | Tag de canal |
|---|---|---|
| `develop` | SHA du commit (ex. `3d823fe…`) | `develop` |
| `master` | SHA du commit | `latest` |

- **Déploiement** : la CI ne déploie pas. Le déploiement se fera en GitOps (ArgoCD dans le cluster), une fois l'hébergement choisi.

## Explications

**Pourquoi publier seulement après fusion ?** Une PR contient du code pas encore relu. Si on publiait son image, une version non validée pourrait être déployée. Sur une PR, le pipeline construit et scanne l'image, mais ne la publie pas.

**Le tag fixe (SHA du commit)** : il ne change jamais et relie l'image au code exact qui l'a produite. En cas d'incident, on sait précisément quelle version du code tourne. C'est aussi ce tag qui permet de revenir à une version précédente.

**Le tag de canal** : c'est une étiquette mobile, qui pointe toujours vers la dernière image publiée d'une branche. `develop` désigne la dernière version intégrée, pour l'environnement de test ; `latest` désigne la dernière version livrée. Un environnement peut ainsi « suivre » un canal sans connaître le SHA. On parle de « canal » comme pour les versions stable ou bêta d'un logiciel.

**Pourquoi la CI ne déploie pas ?** En GitOps, c'est le cluster qui vient lire l'état souhaité dans le dépôt et qui l'applique (modèle *pull*). La CI n'a donc pas besoin d'identifiants pour accéder au cluster : moins de secrets exposés, et le déploiement fonctionne aussi avec un cluster local qui n'est pas joignable depuis Internet.

## Conséquences

- Tout service doit fournir un `Dockerfile` à sa racine.
- Les manifests Kubernetes de `deploy/` référenceront les images par SHA ou par canal, selon l'environnement.
