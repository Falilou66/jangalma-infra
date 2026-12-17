# DEV avec Docker Compose

## Ce qu’on apprend ici

Compose décrit plusieurs conteneurs dans un seul fichier. Il crée un réseau DNS, des volumes nommés, démarre les dépendances et peut vérifier leur santé. Il convient au développement local ; il ne fournit pas l’orchestration/réparation multi-nœud de Kubernetes.

## Prérequis et démarrage

Les dépôts `jangalma-react`, `jangalma-backend` et `jangalma-infra` doivent être côte à côte. Docker Engine et Compose v2 sont requis. Depuis ce dossier :

```sh
cp .env.example .env
# Remplacer les valeurs CHANGE_ME par des valeurs de démonstration privées
docker compose config --quiet
docker compose up --build -d
docker compose ps
```

`config --quiet` valide le YAML et les variables interpolées sans démarrer les conteneurs. `up --build -d` construit le backend depuis son Dockerfile commun, télécharge l’image frontend, puis démarre la stack en arrière-plan.

## Adresses

| Service | Adresse depuis l’hôte | Exposition |
|---|---|---|
| Frontend | `http://localhost:8088` | Publique sur la machine locale |
| API Gateway | `http://localhost:8080` | Publique sur la machine locale |
| MinIO API | `http://localhost:9000` | Publique sur la machine locale |
| MinIO Console | `http://localhost:9001` | Publique sur la machine locale |
| Eureka | `eureka-server:8761` | Seulement sur le réseau Compose |
| MySQL | `mysql:3306` | Seulement sur le réseau Compose |

Le frontend et Gateway partagent le réseau `app`; Nginx résout donc `api-gateway`. Les appels API passent par `/api/` sur le même origin que le frontend.

## Cycle de vie et diagnostic

```sh
docker compose ps -a
docker compose logs -f api-gateway
docker compose logs --tail=100 identity-service
docker compose restart identity-service
docker compose down
```

Les health checks Spring testent `/actuator/health` avec `wget`. Les dépendances Compose `service_healthy` attendent les vérifications MySQL/Eureka ; une dépendance `service_started` signifie seulement que le processus conteneur a commencé. Les applications Java peuvent encore prendre du temps à écouter.

`down` conserve les volumes nommés. `docker compose down -v` les supprime et efface les données MySQL/MinIO locales : ne l’utiliser que pour réinitialiser volontairement DEV.

## Images et reproductibilité

Le frontend consomme `ghcr.io/seydina-ibrahima-dieng/jangalma-front:${IMAGE_TAG:-latest}`. `latest` peut changer ; fixer `IMAGE_TAG` à un tag SHA pour répéter une démonstration. Les images des six composants backend sont construites depuis les sources locales avec les Dockerfiles du backend. Kubernetes, lui, utilise les tags GHCR confirmés.
