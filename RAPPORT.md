# Rapport technique du TP Kubernetes - Par Arthur DRIEUX

## 1. Présentation

Voici le travail effectue
- un certificat cert-manager et un Issuer à l’état `Ready` ;
- une cible backend visible comme `UP` dans Prometheus ;
- un dashboard Grafana affichant des métriques ;
- des logs backend visibles dans OpenSearch Dashboards ;
- la génération de credentials PostgreSQL dynamiques par Vault et le refus d’une opération `DELETE` par le rôle en lecture seule.



## 2. Décisions techniques

### Kubernetes et exposition réseau

- Les namespaces isolent l’application, la base et les outils transverses.
- Les Services applicatifs sont de type `ClusterIP` : ils sont accessibles dans le cluster, et l’accès externe passe par l’Ingress.
- L’Ingress NGINX termine TLS et route `/` vers le frontend et `/api` vers le backend.
- Un Issuer auto-signé est retenu pour l’environnement d’examen local. Le certificat n’est pas reconnu par une autorité publique ; l’avertissement du navigateur est attendu.
- Les Deployments définissent des probes HTTP et des demandes/limites de ressources pour contrôler la santé et éviter une consommation sans borne.
- Le backend et le frontend utilisent le ServiceAccount `todolist-sa`. Le Role et le RoleBinding autorisent la création de pods dans le namespace `todolist`, nécessaire à l’endpoint de test RBAC.
- La configuration non sensible est fournie par ConfigMaps tandis que les paramètres sensibles passent par des Secrets Kubernetes.

### Base de données : PostgreSQL

PostgreSQL a été choisi plutôt que CockroachDB. PostgreSQL est pris en charge directement par l’application et permet de tester le moteur de secrets Database de Vault avec des credentials temporaires et des permissions en lecture seule. 

Le backend utilise le DNS de Service inter-namespace `postgres.db.svc.cluster.local`. La base est déployée dans `db`, avec les paramètres d’initialisation issus d’un Secret et un volume persistant attaché.

### Observabilité

- Le backend expose `/metrics` au format Prometheus.
- Le ServiceMonitor sélectionne le Service backend, scrappe le port nommé `http` sur `/metrics` et ajoute les labels de pod et de namespace.
- Une PrometheusRule définit les alertes relatives à la disponibilité, au taux d’erreurs, à la latence, à la readiness et aux requêtes en cours.
- Le dashboard Grafana exporté est fourni dans `resources/dashboard.json`.


### Secrets PostgreSQL dynamiques avec Vault

Vault utilise le Database Secrets Engine pour créer le rôle `ro` et générer des identifiants PostgreSQL temporaires. Les règles de création accordent la lecture des tables, tandis que les règles de révocation retirent les privilèges et suppriment le rôle généré.

Le rôle a été testé : une lecture de la table `items` a réussi (la table était vide au moment du test) et une suppression a été refusée avec `permission denied`. 

## 3. CRD utilisés

### cert-manager

- **`Issuer` (`cert-manager.io/v1`)** : définit une autorité émettrice de certificats limitée au namespace. Ici, `selfsigned-issuer` utilise le mécanisme `selfSigned`.
- **`Certificate` (`cert-manager.io/v1`)** : décrit le certificat demandé pour `app.localhost`, l’Issuer à utiliser et le nom du Secret TLS. cert-manager crée le Secret `app-localhost-tls`.

### Prometheus Operator

- **`ServiceMonitor` (`monitoring.coreos.com/v1`)** : décrit le Service à découvrir, son port et son chemin de scraping. Prometheus Operator le convertit en configuration de scraping.
- **`PrometheusRule` (`monitoring.coreos.com/v1`)** : déclare des groupes de règles Prometheus, comprenant des alertes et leurs expressions, seuils et annotations.

Les CRD sont installées par les charts Helm cert-manager et `kube-prometheus-stack`. 

Vault Database Secrets Engine n’est pas une CRD Kubernetes : il est configuré dans Vault via son API/CLI.

## 4. Limites et précautions liées à Minikube

- Minikube est un cluster local de développement, généralement à nœud unique. Il ne démontre pas la tolérance aux pannes ni la capacité d’un cluster multi-nœuds.
- Le stockage du PVC dépend du provisionneur et du stockage local de Minikube. Donc il ne garantit pas une persistance ou une reprise après perte de la machine hôte.
- Le certificat auto-signé déclenche un avertissement navigateur et n’est pas destiné à un service public.
- OpenSearch, Prometheus, Grafana et Fluent Bit consomment des ressources importantes pour un environnement local.
- Vault fonctionne en mode dev, avec stockage mémoire, token root connu et sans configuration de production (stockage durable, auto-unseal, politiques minimales, audit et authentification Kubernetes).


## 