# Diagnostic pas à pas

Commencer par l’état, puis les événements, puis les journaux. Éviter de redémarrer au hasard : les événements indiquent souvent si le problème vient du scheduling, du DNS, d’une image ou d’une variable.

## Docker Compose

```sh
docker compose ps -a
docker compose logs --tail=100 <service>
docker compose config --quiet
```

- `pull access denied` : vérifier nom/registre/tag. L’image MinIO utilisée ici est communautaire ; la source amont a retiré ses images publiques historiques.
- `Invalid or corrupt jarfile app.jar` : reconstruire le service `docker compose build --no-cache <service>`, puis `docker compose up -d --force-recreate <service>`.
- Service `unhealthy` : lire les logs et inspecter la commande healthcheck. Les ports et chemins Actuator doivent correspondre au service.
- MySQL ne s’initialise pas : consulter `docker compose logs mysql`. Les scripts d’init ne sont exécutés que sur un volume de données neuf.

## Kubernetes

```sh
kubectl get pods,pvc,svc -n jangalma-production
kubectl get events -n jangalma-production --sort-by=.lastTimestamp
kubectl describe pod -n jangalma-production <pod>
kubectl logs -n jangalma-production deployment/<service> --tail=100
```

- `ImagePullBackOff` : vérifier le tag SHA, la visibilité GHCR et `imagePullSecrets` si package privé.
- `Pending` / `Insufficient cpu` : regarder les events et le nombre de pods. Sur le PC de classe, arrêter un namespace avant de démarrer l’autre.
- PVC `Pending` : vérifier `kubectl get storageclass` et les events du claim.
- API en `502` depuis le frontend : consulter `kubectl logs deployment/frontend`; vérifier la résolution de `api-gateway` et que le ConfigMap `frontend-nginx` est monté.
- Service Java `CrashLoopBackOff` : vérifier les logs précédents avec `kubectl logs <pod> --previous`, puis confirmer que MySQL/Eureka sont disponibles, que la clé JWT est en Base64 standard et que les noms des variables correspondent à l’application.
- Eureka `Connection refused` au tout début peut être transitoire pendant le démarrage ; attendre l’état `1/1` avant de tester les API.

## État d’une API protégée

Un `401 Unauthorized` prouve que Nginx et la Gateway répondent et que la route atteint un service protégé ; ce n’est pas une erreur de DNS. Un `502` venant de Nginx indique plutôt qu’il ne parvient pas à résoudre ou joindre la Gateway.
