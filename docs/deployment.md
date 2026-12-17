# Procédures de déploiement

Ce document est un runbook : les commandes sont exécutées depuis le chemin indiqué. Aucune commande ne supprime de PVC, sauf `minikube delete`, qui est destructif.

## DEV avec Docker Compose

Depuis `jangalma-infra/docker` :

```sh
cp .env.example .env
# Éditer .env et remplacer les marqueurs
docker compose config --quiet
docker compose up --build -d
docker compose ps
docker compose logs -f api-gateway
```

Frontend `http://localhost:8088`, Gateway `http://localhost:8080`, MinIO `http://localhost:9000`, console `http://localhost:9001`. Eureka reste interne. Pour arrêter en gardant les volumes : `docker compose down`. Ne pas ajouter `-v` sauf si la suppression des données locales est voulue.

## Minikube

Le profil de cette machine utilise QEMU :

```sh
minikube start --profile=minikube --driver=qemu2 --cpus=4 --memory=5120
kubectl config current-context
kubectl cluster-info
kubectl get nodes
kubectl get storageclass
```

`minikube stop` conserve le cluster. `minikube delete` supprime le cluster et ses volumes locaux.

## Secrets et tags d’images

Les fichiers `kubernetes/overlays/staging/secrets.env` et `production/secrets.env` sont locaux, en mode `0600` et ignorés par Git. Kustomize les importe en `jangalma-secrets`. Ne pas les afficher dans un terminal partagé ni les committer. En cas de perte, générer de nouvelles valeurs ; un nouveau JWT invalide les sessions.

Les tags SHA actuels ont été vérifiés sur GHCR. Frontend et backend ont des commits différents ; les sept images backend partagent un tag, le frontend a le sien. Pour publier une nouvelle version, modifier les tags dans les deux overlays et vérifier que staging et production pointent vers les mêmes tags.

## Déployer STAGING

Depuis la racine `jangalma-infra` :

```sh
kubectl kustomize kubernetes/overlays/staging > /tmp/jangalma-staging.yaml
kubectl apply -k kubernetes/overlays/staging
kubectl get pods,pvc,svc -n jangalma-staging
kubectl get events -n jangalma-staging --sort-by=.lastTimestamp
kubectl rollout status deployment --all -n jangalma-staging
kubectl rollout status statefulset --all -n jangalma-staging
```

Chaque pod doit être `1/1 Running` et chaque PVC `Bound`. Les services Spring Boot peuvent prendre plus d’une minute à démarrer. Lire leurs logs avec `kubectl logs -n jangalma-staging deployment/api-gateway --tail=100`.

Accès frontend : `kubectl port-forward -n jangalma-staging service/frontend 8088:80`. Laisser la commande active et ouvrir `http://localhost:8088`, puis arrêter avec Ctrl+C.

## Basculer entre les environnements sur un seul PC

Deux stacks complètes consomment trop de ressources pour le profil de classe. Mettre staging à zéro sans supprimer ses PVC, puis lancer production :

```sh
kubectl scale deployment --all --replicas=0 -n jangalma-staging
kubectl scale statefulset --all --replicas=0 -n jangalma-staging
kubectl apply -k kubernetes/overlays/production
kubectl get pods,pvc -n jangalma-production
kubectl rollout status deployment --all -n jangalma-production
kubectl rollout status statefulset --all -n jangalma-production
```

Pour revenir à staging, arrêter production puis redémarrer les réplicas staging :

```sh
kubectl scale deployment --all --replicas=0 -n jangalma-production
kubectl scale statefulset --all --replicas=0 -n jangalma-production
kubectl scale deployment --all --replicas=1 -n jangalma-staging
kubectl scale statefulset --all --replicas=1 -n jangalma-staging
```

Les PVC restent présents et les données sont conservées.

## Promotion et rollback

Après les vérifications staging, vérifier que les mêmes tags SHA apparaissent dans les deux overlays, puis appliquer production. Pour revenir à une révision précédente d’un Deployment :

```sh
kubectl rollout history deployment/api-gateway -n jangalma-production
kubectl rollout undo deployment/api-gateway -n jangalma-production
kubectl rollout status deployment/api-gateway -n jangalma-production
```

Un rollback de Deployment ne restaure pas les données MySQL ou MinIO. Une sauvegarde/restauration exige une procédure distincte.

## Fin de séance

```sh
kubectl scale deployment --all --replicas=0 -n jangalma-production
kubectl scale statefulset --all --replicas=0 -n jangalma-production
minikube stop
```

Adapter le namespace si staging est actif. Ne pas supprimer les PVC si les données doivent rester.

## Limites

La StorageClass Minikube fournit du stockage local, pas des sauvegardes ou de la haute disponibilité. Aucun Ingress/TLS n’est configuré ; l’accès passe par port-forward. Le cluster doit avoir une StorageClass par défaut. Pour des images privées, configurer un `imagePullSecret`. Cette configuration est destinée au cours, pas à une mise en production réelle.
