# AKS LogicMonitor Container Monitoring

A practical guide for connecting Azure Kubernetes Service (AKS) to LogicMonitor with the LM Container Helm chart, validating the deployment, inspecting every Helm setting available to you, and tuning Argus when Kubernetes monitoring creates unnecessary API load.

This repository is intentionally environment-neutral. It contains no customer names, tenant IDs, subscription IDs, production cluster names, LogicMonitor credentials, or internal resource IDs.

## What this solves

LogicMonitor's Kubernetes documentation is comprehensive, but the first deployment can be difficult if you are new to AKS, Helm, Argus, or Kubernetes authentication.

This repo reduces the process to an operator-friendly workflow:

```text
Azure access
    |
    v
Connect kubectl to AKS
    |
    v
Add LogicMonitor Helm repository
    |
    v
Create local values file
    |
    v
Install LM Container chart
    |
    +-- Argus
    +-- Collectorset Controller
    +-- LogicMonitor Collectors
    +-- kube-state-metrics
    |
    v
Validate monitoring
    |
    v
Tune scope / API activity if needed
```

LogicMonitor now recommends the unified **LM Container Helm chart** rather than installing the older standalone Argus and Collectorset-Controller charts separately. The unified chart installs the components required for Kubernetes monitoring together.

---

# Install from scratch

## 1. Use Azure Cloud Shell or prepare a workstation

The simplest path is **Azure Cloud Shell (PowerShell)** because Azure authentication and Kubernetes tooling are already available in the browser session.

Confirm the tools you will use:

```powershell
az --version
kubectl version --client
kubelogin --version
helm version
```

LogicMonitor's current Kubernetes support matrix specifies **Helm 3** for LM Container deployments. Check your Helm version before continuing.

If you are using your own workstation, install the Azure CLI, kubectl, kubelogin, and a LogicMonitor-supported Helm version first.

## 2. Sign in to Azure and select the correct subscription

```powershell
az login --tenant "<TENANT_ID>"
az account set --subscription "<SUBSCRIPTION_ID>"
```

Confirm where you are before touching Kubernetes:

```powershell
az account show --query "{Name:name, Subscription:id, Tenant:tenantId}" -o table
```

## 3. Connect kubectl to the AKS cluster

```powershell
az aks get-credentials `
    --resource-group "<RESOURCE_GROUP>" `
    --name "<AKS_CLUSTER_NAME>" `
    --overwrite-existing
```

Confirm the Kubernetes context and cluster access:

```powershell
kubectl config current-context
kubectl get nodes
kubectl cluster-info
```

Do not continue unless the context is the cluster you intended to modify.

For modern Microsoft Entra-integrated AKS clusters, `az aks get-credentials` normally configures the kubelogin exec-plugin format automatically. If authentication is stale or your environment requires an explicit refresh, use:

```powershell
kubelogin remove-cache-dir
kubelogin convert-kubeconfig -l azurecli --tenant-id "<TENANT_ID>"
```

This repository also includes a helper that performs the connection and context validation:

```powershell
.\scripts\Connect-Aks.ps1 `
    -TenantId "<TENANT_ID>" `
    -SubscriptionId "<SUBSCRIPTION_ID>" `
    -ResourceGroup "<RESOURCE_GROUP>" `
    -ClusterName "<AKS_CLUSTER_NAME>"
```

## 4. Confirm you have enough Kubernetes access

Before installing anything, check the permissions needed to create and manage the monitoring workloads:

```powershell
kubectl auth can-i create namespaces
kubectl auth can-i create deployments -A
kubectl auth can-i create statefulsets -A
kubectl auth can-i create clusterroles
kubectl auth can-i create clusterrolebindings
```

If these return `no`, stop and correct the AKS RBAC assignment before continuing.

## 5. Create a LogicMonitor API token

In LogicMonitor, create an LMv1 API token with access to the resource groups where the Kubernetes cluster and discovered resources will be created.

LogicMonitor's current installation flow places this under:

```text
Settings > Users & Roles > LMv1 API Tokens
```

You will need:

```text
LogicMonitor account name
Access ID
Access Key
Target group / container IDs
```

Do not place real credentials in the example files committed to Git.

## 6. Add the LogicMonitor Helm repository

```powershell
helm repo add logicmonitor https://logicmonitor.github.io/helm-charts
helm repo update logicmonitor
```

Confirm the LM Container chart is available:

```powershell
helm search repo -r logicmonitor/lm-container
```

To see every version available in the repository:

```powershell
helm search repo logicmonitor/lm-container -l
```

Choose a chart version that is compatible with your Kubernetes version. Pinning an exact version makes changes easier to control and reproduce.

## 7. Create your local LM Container values file

Copy the safe example:

```powershell
Copy-Item .\values.example.yaml .\values.local.yaml
```

Edit `values.local.yaml`:

```yaml
argus:
  clusterName: "<FRIENDLY_CLUSTER_NAME>"
  clusterTreeParentID: <LOGICMONITOR_PARENT_GROUP_ID>
  resourceContainerID: <LOGICMONITOR_RESOURCE_CONTAINER_ID>

  monitoring:
    disable: []

global:
  account: "<LOGICMONITOR_ACCOUNT>"
  accessID: "<LOGICMONITOR_ACCESS_ID>"
  accessKey: "<LOGICMONITOR_ACCESS_KEY>"
```

`values.local.yaml` is ignored by this repository's `.gitignore` because it contains environment-specific information and credentials.

### What the required values mean

| Value | Purpose |
|---|---|
| `argus.clusterName` | Friendly name LogicMonitor uses for the monitored Kubernetes cluster |
| `argus.clusterTreeParentID` | LogicMonitor resource group under which the Kubernetes cluster group is created |
| `argus.resourceContainerID` | Resource group where Argus is allowed to create discovered Kubernetes resources |
| `global.account` | LogicMonitor portal/account name |
| `global.accessID` | LMv1 API token Access ID |
| `global.accessKey` | LMv1 API token Access Key |

## 8. Install Argus and the LM Container components into AKS

The Helm client runs from Cloud Shell or your workstation. The chart then creates the LogicMonitor workloads **inside the AKS cluster**.

This repo uses `lmc` as the Helm release name and `logicmonitor` as the namespace:

```powershell
helm upgrade --install `
    --debug `
    --wait `
    --namespace "logicmonitor" `
    --create-namespace `
    -f .\values.local.yaml `
    lmc `
    --version "<CHART_VERSION>" `
    logicmonitor/lm-container
```

If the install takes longer than Helm's wait period, retry with a longer timeout after checking the pod state:

```powershell
helm upgrade --install `
    --debug `
    --wait `
    --timeout 10m `
    --namespace "logicmonitor" `
    --create-namespace `
    -f .\values.local.yaml `
    lmc `
    --version "<CHART_VERSION>" `
    logicmonitor/lm-container
```

## 9. Verify the installation

Check the Helm release:

```powershell
helm status lmc -n logicmonitor --show-resources
helm list -n logicmonitor
```

Check the Kubernetes workloads:

```powershell
kubectl get pods -n logicmonitor -o wide
kubectl get deployments -n logicmonitor
kubectl get statefulsets -n logicmonitor
```

Using the LogicMonitor labels:

```powershell
kubectl get pods -n logicmonitor -l "app.kubernetes.io/instance=lmc" -o wide
kubectl get pods -n logicmonitor -l "app.kubernetes.io/name=argus,app.kubernetes.io/instance=lmc" -o wide
kubectl get pods -n logicmonitor -l "app.kubernetes.io/name=collectorset-controller,app.kubernetes.io/instance=lmc" -o wide
```

Review Argus logs:

```powershell
kubectl logs `
    -n logicmonitor `
    -l "app.kubernetes.io/name=argus,app.kubernetes.io/instance=lmc" `
    --tail=100
```

Or run the included health helper:

```powershell
.\scripts\Get-LmHealth.ps1
```

Finally, confirm the Kubernetes cluster and expected resources begin appearing in LogicMonitor.

---

# See every Helm variable you can adjust

This is the part that is easy to miss.

There are three different views of Helm values, and they answer different questions.

## 1. What did I explicitly configure?

```powershell
helm get values lmc -n logicmonitor -o yaml
```

This shows the values supplied to your installed release.

## 2. What values is the installed release actually using?

```powershell
helm get values lmc -n logicmonitor -a -o yaml
```

`-a` includes the computed values, including defaults inherited from the chart.

This is usually the fastest command when troubleshooting an existing cluster.

## 3. What variables does this chart version allow me to configure?

First identify the installed chart version:

```powershell
helm list -n logicmonitor
```

Then inspect the default values for that exact version:

```powershell
helm show values logicmonitor/lm-container --version "<CHART_VERSION>"
```

Save the full list to a file if you want to review it comfortably:

```powershell
helm show values logicmonitor/lm-container `
    --version "<CHART_VERSION>" `
    > .\lm-container-default-values.yaml
```

That file is the best starting point for discovering tunable settings such as:

```text
monitoring scope
resource filters
Argus behavior
sync intervals
worker concurrency
collector settings
kube-state-metrics settings
logging
resource requests / limits
```

For a complete release dump including values, notes, hooks, and rendered Kubernetes manifests:

```powershell
helm get all lmc -n logicmonitor
```

To inspect only what Helm rendered into Kubernetes:

```powershell
helm get manifest lmc -n logicmonitor
```

To review previous changes:

```powershell
helm history lmc -n logicmonitor
```

The repo includes a helper that exports these views for you:

```powershell
.\scripts\Export-LmValues.ps1
```

See [`docs/HELM-VALUES.md`](docs/HELM-VALUES.md) for a short explanation of when to use each command.

---

# Changing LM Container settings safely

Do not edit running Kubernetes objects by hand when the setting belongs to the Helm chart. Put the override in a values file and let Helm manage the change.

Example:

```yaml
argus:
  monitoring:
    disable:
      - configmaps
      - endpoints
```

Apply the new values using the **same release name, namespace, chart, and chart version**:

```powershell
helm upgrade `
    --wait `
    --namespace logicmonitor `
    -f .\values.local.yaml `
    lmc `
    --version "<CHART_VERSION>" `
    logicmonitor/lm-container
```

Validate after every change:

```powershell
helm status lmc -n logicmonitor
kubectl get pods -n logicmonitor -o wide
kubectl logs -n logicmonitor -l "app.kubernetes.io/name=argus,app.kubernetes.io/instance=lmc" --tail=200
```

---

# API throttling and monitoring scope

Argus discovers Kubernetes resources and synchronizes them with LogicMonitor. In active clusters, the combination of many monitored object types, frequent broad synchronization, and high worker concurrency can create unnecessary API traffic.

The `argus.monitoring.disable` list is therefore an important operational control.

Example:

```yaml
argus:
  monitoring:
    disable:
      - pods
      - deployments
      - services
      - endpoints
      - persistentvolumeclaims
      - storageclasses
      - configmaps
      - clusterroles
      - clusterrolebindings
      - serviceaccounts
      - secrets
      - resourcequotas
```

Disabling a resource type means fewer Kubernetes objects need to be discovered, reconciled, cached, and represented in LogicMonitor. That can reduce synchronization churn and lower the chance that a Kubernetes integration contributes to LogicMonitor account-level API throttling.

It can also change the monitored-resource footprint seen by LogicMonitor. Whether that changes cost depends on the licensing model attached to the account, so treat exclusions primarily as **scope and API-efficiency controls**, not guaranteed cost savings.

Newer LM Container releases also ship with default filtering/disabled-resource behavior for several non-essential or high-churn object types. Always inspect the defaults for the chart version you are actually running before adding your own exclusions.

## Example rate-limit tuning profile

The included [`values.rate-limit-tuned.example.yaml`](values.rate-limit-tuned.example.yaml) demonstrates the tuning pattern used in a real deployment:

```yaml
argus:
  daemons:
    lmCacheSync:
      interval: 4h

    lmResourceSweeper:
      interval: 120m

    watcher:
      bulkSyncInterval: 4h
      runner:
        poolSize: 5

    worker:
      poolSize: 5
```

The intent is simple:

```text
less frequent broad synchronization
            +
lower processing concurrency
            +
only monitor useful resource types
            =
smoother API activity
```

Do not copy tuning values blindly. Helm schemas and defaults change between LM Container releases. Inspect your chart first, change one category at a time, and verify monitoring coverage after each change.

See [`docs/RATE-LIMIT-TUNING.md`](docs/RATE-LIMIT-TUNING.md).

---

# Day-two operations

Useful commands after the deployment is running:

### Current context

```powershell
az account show --query "{Name:name, Subscription:id, Tenant:tenantId}" -o table
kubectl config current-context
kubectl get nodes
```

### All LogicMonitor pods

```powershell
kubectl get pods -n logicmonitor -l "app.kubernetes.io/instance=lmc" -o wide
```

### Follow Argus logs

```powershell
kubectl logs -n logicmonitor -l "app.kubernetes.io/name=argus,app.kubernetes.io/instance=lmc" -f
```

### View Argus cache ConfigMaps

```powershell
kubectl get configmaps -n logicmonitor -l "app.kubernetes.io/name=argus,app.kubernetes.io/instance=lmc,argus.logicmonitor.com/cache==true"
```

### Restart Argus cleanly

```powershell
kubectl rollout restart deployment -n logicmonitor -l "app.kubernetes.io/name=argus,app.kubernetes.io/instance=lmc"
```

### Restart Collectorset Controller

```powershell
kubectl rollout restart deployment -n logicmonitor -l "app.kubernetes.io/name=collectorset-controller,app.kubernetes.io/instance=lmc"
```

### Rebuild the Argus cache

Use the guarded helper rather than deleting cache objects manually:

```powershell
.\scripts\Rebuild-ArgusCache.ps1
```

More commands are documented in [`docs/OPERATIONS.md`](docs/OPERATIONS.md).

---

# Troubleshooting

Common issues covered in [`docs/TROUBLESHOOTING.md`](docs/TROUBLESHOOTING.md):

- wrong Azure tenant or subscription
- wrong kubectl context
- expired / stale kubelogin authentication
- insufficient AKS RBAC permissions
- local AKS admin accounts disabled
- LogicMonitor pods not becoming ready
- Argus cache inconsistencies
- Helm install / upgrade timeouts
- API throttling and synchronization pressure

A good first diagnostic set is:

```powershell
az account show --query "{Name:name, Subscription:id, Tenant:tenantId}" -o table
kubectl config current-context
kubectl get nodes
helm status lmc -n logicmonitor
kubectl get pods -n logicmonitor -o wide
kubectl logs -n logicmonitor -l "app.kubernetes.io/name=argus,app.kubernetes.io/instance=lmc" --tail=200
```

---

# Repository layout

```text
AKS-LogicMonitor-Monitoring/
|-- README.md
|-- values.example.yaml
|-- values.rate-limit-tuned.example.yaml
|-- scripts/
|   |-- Connect-Aks.ps1
|   |-- Export-LmValues.ps1
|   |-- Get-LmHealth.ps1
|   |-- Rebuild-ArgusCache.ps1
|   `-- Show-LmConfig.ps1
|-- docs/
|   |-- HELM-VALUES.md
|   |-- OPERATIONS.md
|   |-- RATE-LIMIT-TUNING.md
|   `-- TROUBLESHOOTING.md
|-- SECURITY.md
|-- CHANGELOG.md
|-- .gitignore
`-- LICENSE
```

# Security

Never commit:

- LogicMonitor Access IDs or Access Keys
- Azure tenant or subscription IDs
- customer names
- production AKS cluster names
- internal resource group names
- LogicMonitor resource/container IDs from a real environment
- kubeconfig files or authentication tokens

Use the example files in this repository and create ignored local copies for real environments.

See [`SECURITY.md`](SECURITY.md).

# Official references

- LogicMonitor — Installing the LM Container Helm Chart: https://www.logicmonitor.com/support/installing-the-lm-container-helm-chart
- LogicMonitor — Disabling Resources from Monitoring: https://www.logicmonitor.com/support/disabling-resources-from-monitoring
- LogicMonitor — Default Filtering for Kubernetes Resources: https://www.logicmonitor.com/support/default-filtering-for-kubernetes-resources
- LogicMonitor — Kubernetes Monitoring Support Matrix: https://www.logicmonitor.com/support/monitoring/containers/kubernetes/support-matrix-for-kubernetes-monitoring
- Microsoft — AKS Microsoft Entra authentication: https://learn.microsoft.com/azure/aks/entra-id-control-plane-authentication
- Helm — `helm get values`: https://helm.sh/docs/helm/helm_get_values/
- Helm — `helm show values`: https://helm.sh/docs/helm/helm_show_values/

This is an independent engineering reference project and is not an official LogicMonitor repository.
