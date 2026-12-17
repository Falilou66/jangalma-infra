# Jangalma — gestion des environnements

Ce dépôt accompagne un projet de présentation sur la gestion des environnements **DEV, STAGING et PROD avec Docker Compose et Kubernetes**. Il montre comment décrire, isoler, démarrer, vérifier et mettre à jour une même application dans des contextes différents.

Jangalma est une plateforme pédagogique de ressources et de tutorat pour l’UADB. Son infrastructure est répartie entre trois dépôts :

- `jangalma-react` : frontend React servi par Nginx ;
- `jangalma-backend` : API Gateway, Eureka et six microservices Spring Boot, MySQL et MinIO ;
- `jangalma-infra` : fichiers d’infrastructure et procédures d’exploitation.

## Le modèle démontré

| Environnement | Technologie | Rôle dans le projet |
|---|---|---|
| DEV | Docker Compose | Développer et démarrer localement les composants |
| STAGING | Kubernetes / Kustomize | Vérifier les images candidates dans un namespace séparé |
| PROD | Kubernetes / Kustomize | Exécuter la version retenue avec configuration et secrets distincts |

Les manifests utilisent les mêmes tags SHA d’images pour staging et production. Kustomize réutilise une base commune et applique les différences d’environnement. Le déploiement de ce projet est manuel ; les dépôts applicatifs possèdent leurs propres workflows de build et publication.

## Démarrage rapide

### DEV

Prérequis : Docker Compose v2 et les dépôts `jangalma-react`, `jangalma-backend` et `jangalma-infra` côte à côte. Depuis `docker/`, créer le fichier local de variables et démarrer :

```sh
cp .env.example .env
# Remplacer les marqueurs dans .env avant le démarrage
docker compose up --build -d
docker compose ps
```

Le frontend est servi sur `http://localhost:8088`. Voir [docker/README.md](docker/README.md).

### Kubernetes avec Minikube

Le cluster de démonstration du projet est Minikube sur le driver QEMU :

```sh
minikube start --driver=qemu2 --cpus=4 --memory=5120
kubectl config current-context
kubectl apply -k kubernetes/overlays/staging
kubectl get pods,pvc -n jangalma-staging
```

Le poste utilisé ne faisait tourner qu’un environnement complet à la fois. Pour basculer, consulter [docs/deployment.md](docs/deployment.md). L’accès web local se fait par `kubectl port-forward`.

## Guide de lecture et présentation

1. [Architecture](docs/architecture.md) — composants, flux réseau, DNS et stockage.
2. [Environnements](docs/environments.md) — isolation, différences et promotion d’une image.
3. [Déploiement](docs/deployment.md) — commandes détaillées pour Compose, Minikube, Kustomize, diagnostic et rollback.
4. [Sécurité](docs/security.md) — secrets, namespaces, réseau et limites pédagogiques.
5. [Dépannage](docs/troubleshooting.md) — erreurs rencontrées et méthodes de diagnostic.
6. [Plan de présentation](docs/presentation.md) — déroulé oral et démonstration en classe.

## Arborescence

- `docker/` : environnement DEV Compose.
- `kubernetes/base/` : ressources communes Kubernetes.
- `kubernetes/overlays/staging/` et `production/` : namespaces, tags et secrets propres à chaque environnement.
- `docs/` : explications de fond et procédures.
- `scripts/k8s/` : commandes répétitives de démarrage/arrêt par namespace.

La stack de monitoring n’est pas incluse. La configuration Kubernetes est pédagogique : les PVC ne sont ni des sauvegardes ni de la haute disponibilité, et l’accès web utilise un port-forward sans Ingress/TLS.
