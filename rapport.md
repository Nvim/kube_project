# Rapport projet Kubernetes - Naïm Chefirat

---

## Architecture finale

Le cluster Minikube utilise Kubernetes 1.37.0, Podman et containerd. Il héberge l’application et ses services dans des namespaces séparés.

- `todolist` contient les Deployments, les Services, la configuration, les ressources RBAC et l’Ingress.
- `db` contient PostgreSQL, son Service, son PVC de 5 Gio et son Secret.
- `monitoring` contient Prometheus et Grafana.
- `vault` contient Vault en mode dev.
- `cert-manager` contient cert-manager.
- `logging` contient OpenSearch, OpenSearch Dashboards et Fluent Bit.

Le navigateur ouvre `https://app.localhost`. L’Ingress envoie `/` au frontend et `/api` au backend. Le backend se connecte à PostgreSQL avec le nom DNS `postgres.db.svc.cluster.local` sur le port `5432`.

Les manifests sont dans le dossier `manifests`, j'ai respecté la structure recommandée par le sujet.

## Tester localement

`manifests/README.md` contient un guide de déploiement complet avec toutes les commandes à éxécuter. Les seuls pré-requis sont ceux de l'étape 0 du sujet.

## Décisions techniques

### Déploiement et configuration

Les images du backend et du frontend sont construites localement, puis chargées dans Minikube. Le frontend est construit avec `VITE_API_BASE_URL` vide. Les Deployments utilisent `imagePullPolicy: IfNotPresent`.

Les ressources de l’application sont déclarées avec des manifests Kubernetes bruts. Helm installe les outils de plateforme. Terraform et OpenTofu ne sont pas utilisés.

Les ConfigMaps contiennent la configuration non sensible. SOPS chiffre les fichiers dotenv des secrets avec une clé age. La clé privée reste hors du dépôt, dans `~/.config/sops/age/keys.txt`. Les Secrets Kubernetes sont créés au déploiement à partir des fichiers déchiffrés. La clé doit être transmise séparément pour permettre la validation.

Le backend et le frontend ont chacun un Deployment à une réplique. Le backend a des probes HTTP sur `/health` et `/ready`, demande 100m de CPU et 128 Mio de mémoire, avec des limits de 500m et 512 Mio. Le frontend demande 50m de CPU et 64 Mio de mémoire, avec des limits de 200m et 256 Mio.

Le backend utilise le ServiceAccount `backend`. Son Role autorise uniquement la création de pods dans le namespace `todolist`. Le frontend utilise le ServiceAccount par défaut.

### Base de données

Le projet utilise PostgreSQL 18 plutôt que CockroachDB. L’application a besoin d’une base relationnelle, et PostgreSQL répond à ce besoin sans ajouter la complexité d’un cluster distribué.

PostgreSQL fonctionne avec une réplique dans le namespace `db`. Le PVC `postgres-pvc` fournit 5 Gio de stockage persistant. Le backend atteint la base par le DNS complet du Service. Le script `resources/init_db.py` initialise la table `items`.

### Vault

Vault est installé avec le chart 0.35.0 en mode dev. Son moteur Database Secrets Engine crée le rôle PostgreSQL temporaire `ro`. Sa durée de vie par défaut est d’une heure et sa durée maximale est de 24 heures. Les permissions de ce rôle autorisent la lecture, mais pas les écritures. Les identifiants générés ont été testés avec `alpine/psql`.

L’authentification Kubernetes est aussi configurée. Le rôle Vault `backend` est lié au ServiceAccount `backend` du namespace `todolist` et à la politique `ro`.

Le backend lit ses identifiants dans le Secret `backend-secret`, je n'ai pas configuré la récupération d'identifiants dynamiques depuis Vault au démarrage.

### HTTPS

cert-manager est installé avec le chart 1.22.0 et ses CRD. L’Issuer `selfsigned-issuer` signe le certificat `app.localhost`. cert-manager crée le Secret TLS `app-localhost-tls`, que l’Ingress utilise.

Le contrôleur NGINX vient de l’extension Ingress de Minikube. Son nombre de processus worker est limité à un pour éviter l’épuisement des processus sur le nœud. Le Service du contrôleur est de type `LoadBalancer`. `minikube tunnel` lui fournit une adresse IP.

### Monitoring

La stack `kube-prometheus-stack` 96.14.1 installe Prometheus et Grafana. Le `ServiceMonitor` `backend` cible le Service du backend, collecte `/metrics` toutes les 30 secondes et ajoute les labels `pod_name` et `namespace`.

La `PrometheusRule` `backend-alerts` définit cinq alertes. Elles couvrent l’indisponibilité du backend, le taux d’erreurs HTTP 5xx, la latence p95, l’échec de readiness et le nombre de requêtes simultanées.

Grafana charge le dashboard depuis le ConfigMap `grafana-dashboard-exam-backend`, défini dans `manifests/monitoring/grafana-dashboard.yaml`. Cette méthode provisionne le dashboard au lieu de demander un import manuel dans l’interface.

### Logs

OpenSearch utilise le chart 3.11.0 et OpenSearch Dashboards le chart 3.10.0. Fluent Bit utilise le chart 0.59.1 et s’exécute en DaemonSet.

Sur ma machine, le nœud Minikube a `vm.max_map_count` à `65530`, alors que le contrôle de démarrage d’OpenSearch demande `262144`. J'ai donc ajouté la value `singleNode=true` au lieu de devoir modifier le réglage du host.

Fluent Bit décode le format CRI et utilise des parsers personnalisés pour les logs Uvicorn et Nginx. Le parser Uvicorn correspond au format réellement produit par le backend. L’index pattern `todolist*` utilise le champ temporel `@timestamp`.

## CRD utilisées

Les manifests utilisent les CRD suivantes.

| CRD | Fournisseur | Usage |
| --- | --- | --- |
| `Issuer` | cert-manager | Déclare l’autorité auto-signée dans `todolist`. |
| `Certificate` | cert-manager | Demande un certificat pour `app.localhost` et le Secret TLS associé. |
| `CertificateRequest` | cert-manager | Ressource créée automatiquement pendant l’émission du certificat. |
| `ServiceMonitor` | Prometheus Operator | Déclare la collecte des métriques du backend. |
| `PrometheusRule` | Prometheus Operator | Déclare les alertes du backend. |

L’Ingress, les Deployments, les Services, le PVC, les ConfigMaps, les Secrets et les ressources RBAC sont des ressources Kubernetes natives.

## Limites de Minikube

Mon cluster Minikube n'a qu'un seul nœud, ce qui signifie que les applications, PostgreSQL et OpenSearch n’ont donc pas de haute disponibilité. PostgreSQL utilise un seul volume persistant local.

Le navigateur résout `app.localhost` vers l’adresse de boucle locale et ignore l’entrée correspondante de `/etc/hosts`. Un port-forward des ports 80 et 443 vers le contrôleur Ingress permet l’accès depuis le navigateur.

Le réglage `vm.max_map_count` du nœud est trop bas pour un démarrage OpenSearch multi-nœuds. Le mode mono-nœud évite de changer le réglage du système hôte. L’état de santé OpenSearch reste jaune, car le nœud unique ne peut pas affecter la réplique d’index.

Vault fonctionne en mode dev et garde sa configuration en mémoire. Un redémarrage du pod Vault supprime cette configuration. Il faut alors la recréer.

## Captures d’écran

### Logs du backend

![Logs du backend filtrés dans OpenSearch Dashboards](img/opensearch_backend.png)

### Logs du frontend

![Logs du frontend filtrés dans OpenSearch Dashboards](img/opensearch_frontend.png)

### Dashboard Grafana

![Dashboard Grafana avec les métriques du backend](img/grafana_dashboard.png)

### Métriques du backend dans Prometheus

![Métriques du backend dans Prometheus](img/prometheus_metrics.png)

### Application en HTTPS

![Application accessible sur https://app.localhost](img/app_https.png)

### Credentials dynamiques dans Vault

![Credentials dynamiques générés par Vault](img/vault_dynamic_credentials.png)

### Moteurs Database et Kubernetes dans Vault

![Moteurs Database et Kubernetes configurés dans Vault](img/vault_secret_engines.png)

### Test PostgreSQL en lecture seule

![Connexion alpine/psql et refus d’une suppression](img/psql_readonly.png)
