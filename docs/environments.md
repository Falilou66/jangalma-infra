# Gestion des environnements

## Pourquoi trois environnements ?

Un environnement est un ensemble cohérent d’applications, paramètres, secrets, réseau et données. Le séparer permet de vérifier une évolution sans toucher immédiatement aux données de production.

| Aspect | DEV | STAGING | PROD |
|---|---|---|---|
| Orchestrateur | Docker Compose | Kubernetes | Kubernetes |
| Périmètre | Réseau Compose `app` | Namespace `jangalma-staging` | Namespace `jangalma-production` |
| Images | Backend local construit ; frontend GHCR | GHCR par SHA | Mêmes images SHA validées |
| Données | Volumes locaux DEV | PVC staging | PVC production |
| Secrets | `docker/.env` local | `staging/secrets.env` local | `production/secrets.env` local |
| Usage | Modifier et itérer | Vérifier le candidat | Exécuter la version retenue |

## Ce que sépare un namespace

Les namespaces isolent les noms des objets Kubernetes, leurs Services, ConfigMaps et Secrets ; ils donnent aussi un périmètre aux commandes `kubectl`. Les données persistantes et secrets de staging et production sont différents. Les images restent identiques.

Un namespace n’est pas une frontière matérielle ni un cluster indépendant. Les deux environnements partagent le même nœud Minikube et donc les ressources CPU/mémoire.

## Promotion d’une version

Frontend et backend sont deux dépôts, donc ils ont deux commits SHA distincts. Le tag SHA identifie l’image issue du commit. Les sept images backend partagent le SHA du dépôt backend ; le frontend utilise celui du dépôt frontend. Les overlays staging et production référencent les mêmes tags : la promotion ne reconstruit pas d’image.

La promotion manuelle suit ces étapes : déployer staging, vérifier les pods et le parcours API, conserver les références d’images, puis appliquer l’overlay production avec les mêmes références. Les workflows de build et publication existent dans les dépôts applicatifs ; ce dépôt ne met pas en place de pipeline de déploiement.

## Démonstration sur un seul PC

Le profil Minikube de classe est réglé à 4 CPU / 5 Go. Les dix pods (frontend, sept composants backend, MySQL, MinIO) fonctionnent dans un namespace. Deux copies complètes sont plus exigeantes ; pendant la présentation, valider staging puis mettre ses réplicas à zéro sans supprimer ses PVC avant de lancer production. Cela garde les données staging et libère les ressources.

Un namespace n’est pas une garantie de sécurité forte. Dans une installation réelle, staging et production utilisent des clusters ou des ressources isolés et dimensionnés séparément.
