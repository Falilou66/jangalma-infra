# Sécurité et limites

## Secrets

Les identifiants ne doivent pas être dans Git. Compose lit `docker/.env`, qui est ignoré. Kustomize génère le Secret Kubernetes à partir de `kubernetes/overlays/<env>/secrets.env`, également ignoré et avec permissions `0600`. Les deux environnements disposent de valeurs distinctes. Le mot de passe JWT est Base64 standard parce que le code backend le décode en Base64 ; Base64 n’est pas du chiffrement.

Vérifier qu’un secret n’est pas suivi par Git avec `git check-ignore -v kubernetes/overlays/staging/secrets.env`. Ne jamais imprimer les contenus des secrets dans une capture de présentation. Dans un vrai cluster, préférer un gestionnaire de secrets et activer le chiffrement des Secrets au repos.

## Moindre exposition et isolation

Eureka, Gateway interne, MySQL et MinIO sont des Services ClusterIP et n’ont pas de LoadBalancer/NodePort. Le frontend est aussi ClusterIP et est exposé temporairement par port-forward. Les namespaces séparent les ressources staging/production, mais le nœud Minikube reste commun.

Les NetworkPolicies présentes montrent le mécanisme, mais autorisent le trafic entrant des pods du même namespace. Il faut les tester avec le CNI cible et les durcir avant un cluster partagé. Aucun RBAC applicatif dédié ni Ingress/TLS n’est fourni.

## Conteneurs et ressources

Les Dockerfiles applicatifs utilisent un utilisateur non-root. Ce réglage n’a pas été confirmé pour toutes les images d’infrastructure. Les manifests imposent des requests/limits comme garde-fous pédagogiques ; ils ne remplacent pas la planification de capacité.

## Données

Les PVC persistent les fichiers après remplacement d’un pod, mais ne sont pas des sauvegardes. MySQL/MinIO sont chacun mono-réplique. Une production réelle demande sauvegardes régulières et restaurations testées, stockage redondant, surveillance et plan de reprise.

## Valeurs de configuration

Ne réutilisez pas les identifiants d’un environnement dans un autre. Si une valeur réelle est commitée ou partagée, remplacez-la et faites-la tourner. Les secrets actuellement utilisés sont locaux à ce projet de démonstration.
