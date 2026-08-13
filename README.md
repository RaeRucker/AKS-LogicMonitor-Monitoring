# AKS LogicMonitor Container Monitoring

A reusable reference for onboarding Azure Kubernetes Service (AKS) into LogicMonitor Container Monitoring, operating the in-cluster components, and tuning Argus to reduce unnecessary API pressure.

This repository is intentionally environment-neutral. It contains no production subscription IDs, tenant IDs, cluster names, LogicMonitor credentials, customer names, or internal resource identifiers.

## What this project covers

- AKS authentication and context validation
- LogicMonitor namespace and workload inspection
- Helm value inspection
- Argus cache operations
- Kubernetes permission checks
- API-rate-limit tuning
- Resource filtering
- Safe restart and validation procedures
- Common AKS / kubelogin troubleshooting

## Architecture

```text
Azure Kubernetes Service
        |
        v
LogicMonitor Helm Release
        |
        +-- Argus
        +-- Collectorset Controller
        +-- Collectors
        +-- kube-state-metrics
        |
        v
Kubernetes resource discovery
        |
        v
LogicMonitor
```

Argus discovers Kubernetes resources and synchronizes them with LogicMonitor. In larger environments, aggressive sync intervals, high worker concurrency, and broad resource discovery can create excessive API activity. The tuning profile in this repository shows one approach to reducing that load while preserving useful infrastructure visibility.

## Repository layout

```text
AKS-LogicMonitor-Monitoring/
|-- README.md
|-- values.example.yaml
|-- values.rate-limit-tuned.example.yaml
|-- scripts/
|   |-- Connect-Aks.ps1
|   |-- Get-LmHealth.ps1
|   |-- Rebuild-ArgusCache.ps1
|   `-- Show-LmConfig.ps1
|-- docs/
|   |-- RATE-LIMIT-TUNING.md
|   |-- OPERATIONS.md
|   `-- TROUBLESHOOTING.md
|-- SECURITY.md
|-- CHANGELOG.md
|-- .gitignore
`-- LICENSE
```

## Quick start

### 1. Confirm required tools

Run from Azure Cloud Shell or a workstation with:

```powershell
az --version
kubectl version --client
kubelogin --version
helm version
```

### 2. Connect to AKS

```powershell
.\scripts\Connect-Aks.ps1 `
    -TenantId "<TENANT_ID>" `
    -SubscriptionId "<SUBSCRIPTION_ID>" `
    -ResourceGroup "<RESOURCE_GROUP>" `
    -ClusterName "<AKS_CLUSTER_NAME>"
```

The script validates both the active Azure subscription and the resulting `kubectl` context before continuing.

### 3. Inspect the LogicMonitor workloads

```powershell
.\scripts\Get-LmHealth.ps1
```

### 4. Review the active Helm configuration

```powershell
.\scripts\Show-LmConfig.ps1
```

Useful native commands:

```powershell
helm get values lmc -n logicmonitor -o yaml
helm get values lmc -n logicmonitor -a
helm list -n logicmonitor
```

## Rate-limit tuning

The included tuned example demonstrates three controls that had the largest operational impact:

1. **Slow full synchronization intervals**
2. **Reduce Argus worker concurrency**
3. **Exclude Kubernetes resources that do not need to be represented in LogicMonitor**

Example tuned values:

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

See [`docs/RATE-LIMIT-TUNING.md`](docs/RATE-LIMIT-TUNING.md) before applying changes.

## Resource filtering

The example tuning profile disables resource types that were not required for the monitoring objective:

```yaml
monitoring:
  disable:
    - pods
    - deployments
    - services
    - endpoints
    - persistentvolumeclaims
    - storageclasses
    - configmaps
```

This is an **example**, not a universal recommendation. Resource filtering should be based on what your organization actually needs to monitor.

Additional resource types may be candidates for filtering in high-volume environments, but should be evaluated individually before being disabled.

## Safe operating rule

Before restarting workloads, rebuilding cache, or changing Helm values, confirm both contexts:

```powershell
az account show --query "{Name:name, Subscription:id, Tenant:tenantId}" -o table
kubectl config current-context
kubectl get nodes
```

Do not continue unless the Azure subscription and Kubernetes context match the intended environment.

## Security

Never commit LogicMonitor API credentials, Azure tenant/subscription details, customer names, internal IDs, or production cluster names to source control.

See [`SECURITY.md`](SECURITY.md).

## Notes

The exact Helm schema can change between LogicMonitor Container Monitoring releases. Validate the available values for your installed chart before applying an example configuration.

This is an independent engineering reference project and is not an official LogicMonitor repository.
