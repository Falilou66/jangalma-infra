# Architecture technique

## Vue générale

```text
Navigateur
   │ HTTP
   ▼
Frontend React / Nginx ── /api/* ──► Spring Cloud Gateway
                                         │ routes lb://
                                         ▼
                                      Eureka
                           ┌─────────────┼──────────────┐
                           ▼             ▼              ▼
                    Identity, Academic, Matching, Resource, Notification
                           │             │              │
                           └─────────────┴──────┬───────┘
                                                ▼
                                      MySQL / MinIO
```

Le navigateur ne connaît que le frontend. Nginx transmet les chemins `/api/` à la Gateway. La Gateway distribue les routes vers les services backend. Les microservices s’enregistrent dans Eureka ; les données relationnelles sont stockées dans cinq bases logiques MySQL, et les objets pédagogiques dans MinIO.

## Composants

| Composant | Port conteneur | Rôle |
|---|---:|---|
| Frontend Nginx | 8080 | Sert React et transmet `/api/` |
| API Gateway | 8080 | Point d’entrée HTTP et routage |
| Eureka Server | 8761 | Registre de découverte des microservices |
| Identity Service | 8081 | Comptes, profils, authentification |
| Academic Service | 8082 | Structure académique et cours |
| Matching Service | 8083 | Mise en relation tutorat |
| Resource Service | 8084 | Ressources et stockage MinIO |
| Notification Service | 8085 | Notifications |
| MySQL | 3306 | Bases `identity_db`, `academic_db`, `matching_db`, `resource_db`, `notification_db`, `institution_db` |
| MinIO | 9000 / 9001 | API objet / console web |

## Résolution DNS et différence Compose/Kubernetes

Dans Compose, chaque service reçoit un nom DNS sur le réseau `app`; le frontend peut donc joindre `api-gateway`. Le DNS Docker dans Nginx est `127.0.0.11`.

Dans Kubernetes, chaque `Service` ClusterIP fournit un nom DNS dans le namespace, par exemple `api-gateway.jangalma-production.svc`. Ce DNS n’est pas `127.0.0.11`. Le dépôt monte donc un fichier Nginx adapté à Kubernetes depuis le ConfigMap `frontend-nginx`. Ce point explique les 502 rencontrés au premier déploiement : le DNS Compose de Nginx n’existait pas dans le pod Kubernetes.

Kubernetes peut fournir la découverte par Services DNS ; cette première version garde Eureka parce que l’application l’utilise déjà. Migrer vers la découverte native nécessiterait un changement applicatif et sort du périmètre.

## Ressources et persistance

Les microservices sont des Deployments, donc des pods remplaçables. MySQL et MinIO sont des StatefulSets mono-réplique avec PVC `ReadWriteOnce`. Les données survivent à la suppression d’un pod, mais le PVC n’assure ni sauvegarde, ni réplication, ni restauration, ni disponibilité multi-nœud.

## Exposition

Les Services backend, Eureka, MySQL et MinIO restent internes. Le frontend est également `ClusterIP` ; la démonstration l’expose temporairement par `kubectl port-forward`. Aucun Ingress ni certificat TLS n’est configuré.
