# Préparer la présentation

## Proposition de titre

**Gestion des environnements DEV, STAGING et PROD avec Docker Compose et Kubernetes : cas de la plateforme Jangalma.**

## Objectif à annoncer

« Je montre comment décrire et isoler trois environnements, démarrer l’application de façon reproductible, utiliser des configurations/secrets séparés et promouvoir une même version d’image de staging vers production. »

## Plan oral (10 à 15 minutes)

1. **Contexte (1 min)** — Jangalma et ses trois dépôts : frontend, backend, infra.
2. **Architecture (2 min)** — navigateur → Nginx → Gateway → Eureka/microservices → MySQL/MinIO.
3. **Pourquoi les environnements (2 min)** — DEV pour itérer, staging pour valider, production pour exécuter la version choisie.
4. **Compose (2 min)** — réseau DNS `app`, dépendances, health checks et volumes nommés.
5. **Kubernetes (3 min)** — Pods/Deployments, Services DNS, namespaces, StatefulSets/PVC et Kustomize base/overlays.
6. **Promotion/retour arrière (2 min)** — mêmes tags SHA, configuration différente, `kubectl rollout undo`.
7. **Limites (1 min)** — cluster Minikube mono-nœud, PVC sans backup/HA, aucun Ingress/TLS, monitoring hors scope.

## Démonstration recommandée

Préparer le cluster et les images avant le cours ; les premières pulls peuvent prendre plusieurs minutes. Ne pas faire de `minikube delete` devant la classe.

### 1. Montrer DEV

Dans `docker/` :

```sh
docker compose ps
docker compose config --quiet
```

Expliquer que Compose fournit le réseau `app`, DNS par nom de service, volumes et health checks. Le frontend joint `api-gateway:8080`.

### 2. Montrer Kubernetes STAGING

```sh
kubectl get pods,pvc,svc -n jangalma-staging
kubectl kustomize kubernetes/overlays/staging | less
```

Expliquer qu’un Pod exécute un conteneur, un Deployment le remplace/maintient, un Service donne un DNS stable, un PVC conserve les données au-delà de la vie d’un pod, et un namespace sépare les objets.

### 3. Montrer PROD

Sur un seul PC, production est l’environnement actif pour la démonstration. Montrer les deux overlays et comparer les namespaces/secrets, puis montrer les mêmes tags SHA dans les images. Le YAML de ConfigMap Nginx adapté à Kubernetes montre pourquoi le DNS Compose `127.0.0.11` ne pouvait pas être réutilisé dans un pod.

### 4. Accéder au frontend

```sh
kubectl port-forward -n jangalma-production service/frontend 8088:80
```

Ouvrir `http://localhost:8088`. Ne pas afficher les fichiers `.env`/`secrets.env` ni saisir leurs valeurs dans des captures.

### 5. Montrer un rollback (explication ou exécution contrôlée)

```sh
kubectl rollout history deployment/api-gateway -n jangalma-production
kubectl rollout undo deployment/api-gateway -n jangalma-production
```

Préciser que le rollback remet l’image/révision précédente du Deployment, mais ne restaure pas les données de la base.

## Questions probables du professeur

**Pourquoi Compose et Kubernetes ?** Compose est léger pour l’itération locale ; Kubernetes démontre orchestration, Services, probes, namespaces et stockage déclaré.

**Staging et production sont-ils vraiment isolés ?** Les objets, secrets et PVC ont des namespaces distincts ; avec Minikube ils partagent le même nœud. Deux clusters seraient plus isolés.

**Pourquoi garder Eureka si Kubernetes a le DNS ?** Pour ne pas modifier l’application pendant cette première version. Une migration native demande de revoir la configuration cliente.

**Un PVC protège-t-il des pertes ?** Non. Il persiste un volume local, mais ne fournit pas de sauvegarde ou de réplication.

**Pourquoi les mêmes SHA ?** Pour éviter de valider une image puis d’en reconstruire une autre pour production. La version promue est celle qui a été testée.

**Pourquoi pas Ingress/HTTPS, RBAC complet ou monitoring ?** Le périmètre de démonstration porte sur les environnements et leur déploiement local. Ce sont des étapes de durcissement et d’extension.

## Vérifications avant la séance

- Le cluster Minikube démarre et `kubectl get nodes` affiche `Ready`.
- Un namespace au plus est démarré pour garder des ressources.
- Tous les pods de l’environnement de démo sont `1/1 Running`.
- Le frontend s’ouvre par port-forward et les API répondent.
- `.env` et `secrets.env` ne sont pas dans `git status`.
- Aucun terminal/capture ne montre les valeurs des secrets.
