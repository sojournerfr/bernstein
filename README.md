# Bernstein — déploiement de l'application Poll sur Kubernetes

Ce dépôt contient tout ce qu'il faut pour faire passer l'application Poll du code
source à un cluster Kubernetes accessible depuis Internet :

1. construire les images des trois services (`poll`, `worker`, `result`) ;
2. les publier dans un registry Docker privé (Azure Container Registry) ;
3. les déployer, avec Redis et PostgreSQL, sur un cluster Kubernetes (Azure Kubernetes Service).

La description d'origine de l'application (ports, variables, sondes de santé) est
dans [`APPLICATION.md`](APPLICATION.md).

## Architecture

```
            Internet                                               Internet
               │ IP publique (LoadBalancer)                           │ IP publique (LoadBalancer)
               ▼                                                      ▼
┌───────────── namespace "poll" ──────────────────────────────────────────────────────────────┐
│  ┌──────────┐ RPUSH ┌──────────┐ BLPOP ┌──────────┐ UPSERT ┌────────────┐ SELECT ┌──────────┐ │
│  │ poll ×2+ │──────►│  redis   │──────►│  worker  │───────►│     db     │◄───────│ result ×2│ │
│  │Deployment│       │StatefulSet│      │Deployment│        │ StatefulSet│        │Deployment│ │
│  │ + HPA    │       │ + PVC 1Gi │      │          │        │ + PVC 2Gi  │        │          │ │
│  └──────────┘       └──────────┘       └──────────┘        └────────────┘        └──────────┘ │
│   Service LB          Service ClusterIP                    Service ClusterIP       Service LB │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

| Composant | Objet Kubernetes | Exposition | Réplicas | Stockage |
|---|---|---|---|---|
| poll | Deployment + HPA + PDB | LoadBalancer (public) | 2 à 5 (CPU 70 %) | — |
| result | Deployment + PDB | LoadBalancer (public, affinité ClientIP) | 2 | — |
| worker | Deployment | aucune | 1 | — |
| redis | StatefulSet | ClusterIP (interne) | 1 | PVC 1 Gi (appendonly) |
| db (PostgreSQL 18) | StatefulSet | ClusterIP (interne) | 1 | PVC 2 Gi |

## Contenu du dépôt

| Chemin | Rôle |
|---|---|
| `poll/`, `worker/`, `result/` | Code source et Dockerfile de chaque service (fournis) |
| `schema.sql` | Schéma de la base, appliqué au premier démarrage de PostgreSQL |
| `compose.yml` | Environnement de test local avec Docker Compose |
| `kind-config.yaml` | Cluster Kubernetes local de 3 nœuds (kind) |
| `k8s/base/` | Manifestes Kubernetes (Kustomize) |
| `k8s/policies/` | NetworkPolicies (pare-feu entre pods), appliquées sur AKS |
| `scripts/azure-infra.sh` | Créer / démarrer / arrêter / supprimer l'infrastructure Azure |
| `scripts/deploy.sh` | Build, publication et déploiement (`azure` ou `local`) |
| `scripts/test-no-downtime.sh` | Prouve l'absence de coupure pendant une mise à jour |
| `scripts/status.sh` | Tableau de bord de l'application dans le cluster |
| `.env.example` | Modèle des secrets et paramètres à fournir |

## Prérequis

macOS ou Linux avec : Docker (avec `buildx`), `kubectl`, `az` (Azure CLI), `git`,
et `kind` pour le mode local.

```bash
brew install --cask docker
brew install kubectl azure-cli kind
```

## Secrets et identifiants : où et comment les définir

Aucun secret n'est versionné. Tout passe par un fichier `.env` local, ignoré par Git :

```bash
cp .env.example .env
openssl rand -hex 16    # à utiliser pour POSTGRES_PASSWORD, puis une autre fois pour REDIS_PASSWORD
```

| Variable | Rôle | Où elle va |
|---|---|---|
| `POSTGRES_PASSWORD` | Mot de passe PostgreSQL | Secret Kubernetes `poll-secrets`, créé par `deploy.sh` |
| `REDIS_PASSWORD` | Mot de passe Redis (`requirepass`) | Secret Kubernetes `poll-secrets` |
| `AZURE_SUBSCRIPTION_ID` | Abonnement Azure à utiliser | `az account list -o table` |
| `AZURE_ACR_NAME` | Nom du registry (unique dans tout Azure) | Choisi librement, ex. `acrbernstein<initiales>` |
| `AZURE_LOCATION` | Région Azure | `denmarkeast` par défaut ; Azure for Students n'autorise que 5 régions (voir `.env.example`) |
| autres `AZURE_*`, `AKS_*` | Noms, taille du cluster | Valeurs par défaut fournies |

**Identifiants Azure** : ils ne sont jamais stockés dans le dépôt. Chaque personne
s'authentifie avec son propre compte :

```bash
az login
az account set --subscription <AZURE_SUBSCRIPTION_ID>
```

`az aks get-credentials` (appelé par les scripts) écrit ensuite l'accès au cluster
dans `~/.kube/config`, en dehors du dépôt.

## Déployer sur Azure (depuis zéro)

```bash
az login
cp .env.example .env && nano .env        # secrets + AZURE_SUBSCRIPTION_ID + AZURE_ACR_NAME

scripts/azure-infra.sh create            # groupe de ressources, ACR, AKS (5 à 10 min)
scripts/deploy.sh azure                  # build amd64, push, déploiement, affiche les 2 URLs
```

### Avec un cluster AKS déjà existant

`scripts/deploy.sh azure` ne crée pas le registry et ne l'autorise pas sur le cluster :
lancé seul sur un cluster qui n'a pas encore d'ACR rattaché, il échoue (`az acr show`)
ou les pods restent en `ImagePullBackOff`. Il faut donc passer d'abord par
`azure-infra.sh create`, qui ne recrée pas un cluster existant :

1. Renseigner dans `.env` le groupe de ressources du cluster (`AZURE_RESOURCE_GROUP`),
   **sa** région (`AZURE_LOCATION`, sinon `az group create` refuse le groupe existant)
   et le nom du cluster (`AZURE_AKS_NAME`). Pour `AZURE_ACR_NAME`, donner un registry
   existant de ce groupe, ou un nouveau nom : il sera créé dans ce groupe.
2. Lancer :

   ```bash
   scripts/azure-infra.sh create    # crée l'ACR si besoin, le rattache au cluster (--attach-acr), configure kubectl
   scripts/deploy.sh azure
   ```

Le rattachement de l'ACR demande des droits *Owner* (ou *User Access Administrator*)
sur le registry, et peut mettre quelques minutes à prendre effet. Si les pods sont en
`ImagePullBackOff` juste après, attendre puis relancer `scripts/deploy.sh azure`.

Les URLs peuvent être réaffichées à tout moment :

```bash
kubectl -n poll get svc poll result
```

## Mise à jour sans coupure

```bash
# terminal 1 : interroge les deux pages en continu
scripts/test-no-downtime.sh http://<IP-poll> http://<IP-result>

# terminal 2 : modifier le code d'un service, commiter, redéployer
git commit -am "Change poll page"
scripts/deploy.sh azure
```

Le tag des images est l'identifiant du commit : chaque modification produit une
nouvelle version, que Kubernetes déploie progressivement (rolling update). Le
bilan du terminal 1 doit afficher `ERREURS: 0`.

Retour à la version précédente : `kubectl -n poll rollout undo deployment/poll`.

## Tester en local (kind)

```bash
scripts/local-cluster.sh create
scripts/deploy.sh local
kubectl -n poll port-forward svc/poll 8080:80      # http://localhost:8080
kubectl -n poll port-forward svc/result 8081:80    # http://localhost:8081
scripts/local-cluster.sh delete
```

Ou, plus simple, sans Kubernetes : `docker compose up -d --build`.

## Exploitation

```bash
scripts/status.sh                                 # vue d'ensemble : nœuds, pods, conso, file Redis, votes
kubectl -n poll get pods -o wide -w               # pods en direct
kubectl -n poll logs -f deployment/worker         # traitement des votes
kubectl -n poll scale deployment/result --replicas=3
kubectl -n poll rollout restart deployment/poll
```

## Maîtrise des coûts (crédits Azure for Students)

| Ressource | Coût indicatif |
|---|---|
| Plan de contrôle AKS (`--tier free`) | gratuit |
| 2 nœuds Standard_B2s | l'essentiel du coût, facturé à l'heure tant qu'ils tournent |
| Registry ACR Basic | quelques dollars par mois |
| 2 IP publiques + disques (3 Gi) | quelques dollars par mois |

```bash
scripts/azure-infra.sh stop      # fin de séance : les nœuds ne sont plus facturés
scripts/azure-infra.sh start     # reprise
scripts/azure-infra.sh destroy   # fin du projet : supprime tout
```

Un budget avec alertes est configuré dans le portail Azure (Cost Management → Budgets).

## Choix techniques (résumé)

- **Kustomize** (intégré à kubectl) plutôt que Helm : des manifestes lisibles tels quels,
  seuls les noms d'images changent selon la cible.
- **StatefulSet + PVC** pour Redis et PostgreSQL : identité stable et données qui
  survivent aux redémarrages. Redis en `appendonly` : aucun vote en file n'est perdu.
- **Sondes** `startup`/`readiness`/`liveness` branchées sur `/healthz` et `/readyz` :
  un pod ne reçoit du trafic que lorsque ses dépendances répondent.
- **Mises à jour sans coupure** : `maxUnavailable: 0`, `minReadySeconds`, `preStop`
  (le pod est retiré du load balancer avant d'être arrêté), PodDisruptionBudgets.
- **Haute disponibilité** des pages publiques : 2 réplicas minimum répartis sur les
  nœuds (`topologySpreadConstraints`), autoscaling de `poll` sur le CPU.
- **Affinité de session** sur `result` : le navigateur utilise le long-polling
  socket.io, toutes ses requêtes doivent atteindre le même pod.
- **Sécurité** : secrets hors du dépôt, Redis protégé par mot de passe, bases non
  exposées (ClusterIP), NetworkPolicies, capacités Linux réduites, `seccomp`.
- **Ressources** : `requests` sur tous les conteneurs (placement), `limits` mémoire
  (protection des nœuds), limite CPU sur Redis.
- **Images taguées par commit Git**, construites en `linux/amd64` pour les nœuds AKS.
