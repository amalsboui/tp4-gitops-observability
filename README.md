# TP4 – GitOps, ArgoCD et Observabilité

## Architecture globale

Cluster Kubernetes local (Kind). Ce dépôt est l'unique source de vérité (Single Source of Truth) : tout ce qui tourne sur le cluster y est décrit.

- **ArgoCD** est installé une seule fois avec Helm (bootstrap), avec ses métriques activées.
- Tout le reste est déployé **par ArgoCD** depuis ce dépôt, via trois Applications :

| Application | Contenu | Namespace |
|---|---|---|
| `monitoring` | kube-prometheus-stack (Prometheus, Grafana, Alertmanager, kube-state-metrics) | monitoring |
| `monitoring-config` | ServiceMonitor d'ArgoCD + règles d'alerte | monitoring |
| `my-app` | API Flask (`hophopp/tp4-app:v1`) packagée en Chart Helm | production |

Flux : `git push` → ArgoCD détecte le changement (pull) → applique sur le cluster → Prometheus collecte les métriques → Grafana les affiche → les règles d'alerte se déclenchent en cas d'anomalie.

## Structure du dépôt

```
bootstrap/argocd-values.yaml      paramètres d'installation d'ArgoCD
argocd/                           définitions des 3 Applications ArgoCD
my-app/                           Chart Helm de l'application
monitoring-config/                ServiceMonitor ArgoCD + PrometheusRule
grafana/dashboard.json            export du dashboard Grafana
```

## Installation

```bash
kind create cluster --name tp4b
helm repo add argo https://argoproj.github.io/argo-helm
helm install argocd argo/argo-cd -n argocd --create-namespace -f bootstrap/argocd-values.yaml
kubectl apply -f argocd/monitoring.yaml          # attendre que les pods monitoring soient Running
kubectl apply -f argocd/monitoring-config.yaml
kubectl apply -f argocd/my-app.yaml
```

Ensuite, toute modification passe par Git.

## Choix techniques

- **Helm** pour l'application : templates paramétrables, une seule valeur à changer (réplicas, tag d'image).
- **Auto-sync + selfHeal + prune** sur toutes les Applications : déploiement automatique et correction de toute modification manuelle.
- **Supervision gérée en GitOps** : kube-prometheus-stack est lui-même déployé par une Application ArgoCD.
- **progressDeadlineSeconds: 60** : un déploiement en échec passe en Degraded après 1 minute (au lieu de 10).
- **ServerSideApply** pour kube-prometheus-stack, dont certaines CRD sont trop volumineuses pour l'apply classique.
- **Vérification du dépôt toutes les 60 s** (au lieu de 3 min) pour accélérer les démonstrations.
- Composants non disponibles sur Kind désactivés (etcd, scheduler, controller-manager, kube-proxy) et règles d'alerte par défaut désactivées pour ne garder que les nôtres.

## Requêtes PromQL utilisées (dashboard Grafana)

### ArgoCD
| Panneau | Requête |
|---|---|
| Nombre d'applications | `count(argocd_app_info)` |
| Applications Healthy / non Healthy | `count(argocd_app_info{health_status="Healthy"})` / `count(argocd_app_info{health_status!="Healthy"})` |
| Applications OutOfSync | `count(argocd_app_info{sync_status!="Synced"})` |
| État de chaque application (tableau) | `argocd_app_info` |
| Historique Health de my-app | `argocd_app_info{name="my-app"}` |
| Synchronisations | `sum by (phase) (increase(argocd_app_sync_total{name="my-app"}[1m]))` |
| Appels Git | `sum by (request_type) (rate(argocd_git_request_total[5m]))` |
| Annotations (lignes de sync) | `changes(argocd_app_sync_total{name="my-app"}[1m]) > 0` |

### Workloads
| Panneau | Requête |
|---|---|
| Pods désirés | `sum(kube_deployment_spec_replicas{namespace="production"})` |
| Pods disponibles | `sum(kube_deployment_status_replicas_available{namespace="production"})` |
| Pods indisponibles | `sum(kube_deployment_status_replicas_unavailable{namespace="production"})` |
| Pods en erreur | `sum by (reason) (kube_pod_container_status_waiting_reason{namespace="production"}) > 0` |
| CPU par pod | `sum by (pod) (rate(container_cpu_usage_seconds_total{namespace="production",container!=""}[2m]))` |
| Mémoire par pod | `sum by (pod) (container_memory_working_set_bytes{namespace="production",container!=""})` |
| Redémarrages | `sum by (pod) (kube_pod_container_status_restarts_total{namespace="production"})` |
| Alertes actives | `count(ALERTS{alertstate="firing"})` |

### Application
| Panneau | Requête |
|---|---|
| Requêtes/s | `sum(rate(flask_http_request_total{namespace="production"}[1m]))` |
| Erreurs 5xx/s | `sum(rate(flask_http_request_total{namespace="production",status=~"5.."}[1m]))` |
| Latence p95 | `histogram_quantile(0.95, sum by (le) (rate(flask_http_request_duration_seconds_bucket{namespace="production"}[5m])))` |

## Alertes (monitoring-config/alerts.yaml)

| Alerte | Condition | Durée |
|---|---|---|
| `ArgoAppNotHealthy` | `argocd_app_info{health_status!="Healthy"} == 1` | 2 minutes |
| `PodImagePullOrCrash` | `kube_pod_container_status_waiting_reason{reason=~"ErrImagePull\|ImagePullBackOff\|CrashLoopBackOff"} == 1` | 1 minute |

## Scénarios démontrés

1. **Déploiement continu** : modification de `replicaCount` dans Git → ArgoCD applique automatiquement.
2. **Drift & self-healing** : `kubectl scale` / `kubectl delete` → ArgoCD restaure l'état de Git.
3. **Sync vs Health** : tag d'image inexistant → Synced mais Degraded (ImagePullBackOff).
4. **Rollback** : désactivation de l'auto-sync, rollback depuis l'historique, puis `git revert` et réactivation.
5. **Corrélation & alerting** : image invalide → courbes Grafana + alerte Firing, puis retour à la normale après `git revert`.
