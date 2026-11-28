# AKS LogicMonitor Container Monitoring

How to add an Azure Kubernetes Service (AKS) cluster to LogicMonitor with the LM Container Helm chart, check that it worked, and tune it so it makes fewer API calls.

Everything runs from Azure Cloud Shell, which already has `kubectl` and `helm`. Nothing needs installing.

## What it does

The LM Container chart installs LogicMonitor's monitoring components into the cluster. They find the cluster's nodes, pods and services and add them to your LogicMonitor portal, then collect metrics for them.

| Component | What it does |
|---|---|
| Argus | Watches the Kubernetes API and adds, updates and removes resources in LogicMonitor |
| Collectorset Controller | Creates and manages the LogicMonitor collectors in the cluster |
| LogicMonitor collectors | Collect the metrics and send them to the portal |
| kube-state-metrics | Gives the collectors extra data about deployments, replica sets and other objects |

This repo covers:

- the access you need in Azure, LogicMonitor and Kubernetes
- an install that keeps the LogicMonitor API key in a Kubernetes secret instead of a values file
- how to see every Helm setting the chart has, in [`HELM-VALUES.md`](HELM-VALUES.md)
- an example tuning profile that makes Argus sync less often and run fewer workers at once

The release name `lmc` and the namespace `logicmonitor` match LogicMonitor's own install guide. Use the same ones so their docs and these commands line up.

## Permissions

You need these before you start.

| Who | Role | Where it's assigned | Why |
|---|---|---|---|
| You | Azure Kubernetes Service Cluster User Role | The AKS cluster | To download the cluster's kubeconfig with `az aks get-credentials` |
| You | Azure Kubernetes Service RBAC Cluster Admin, or `cluster-admin` in Kubernetes RBAC | The AKS cluster | To create the namespace, secret, ClusterRoles and the CollectorSet custom resource the chart installs |
| The LogicMonitor user that owns the API token | Administrator, or a custom role with Manage on the target resource group, a collector group, a dashboard group and LogicModules, plus View on all collector groups | LogicMonitor portal, Settings → Users & Roles | So Argus can create the cluster's groups and resources |
| The Argus and collector service accounts | ClusterRoles the chart creates | The cluster, created by Helm | So they can read pods, nodes, services and other objects |

Kubeconfig is the file `kubectl` uses to find and sign in to a cluster. Azure RBAC for Kubernetes is the AKS setting that lets Azure role assignments control what you can do inside the cluster. If your cluster uses plain Kubernetes RBAC instead, a cluster admin needs to bind you to `cluster-admin` or to LogicMonitor's minimum install role. LogicMonitor lists that role on its [required permissions page](https://www.logicmonitor.com/support/kubernetes-monitoring-considerations-and-required-permissions).

Avoid the Azure Kubernetes Service Cluster Admin Role unless you have no other option. It hands out a local admin kubeconfig that skips Microsoft Entra ID, and many clusters have local accounts turned off.

The chart creates the service account roles for you because `rbac.create` is `true` by default. Argus gets read, list and watch on pods, nodes, services, namespaces, secrets and similar objects, and update on the same set. The collectors get read access to pods, nodes, node metrics and events.

## What to change for your environment

| Setting | What to put in |
|---|---|
| Resource group and cluster name | Used in step 3. The Azure resource group and AKS cluster name, like `rg-aks-demo` and `aks-demo-eastus2`. |
| LogicMonitor portal name | The first part of your portal URL. For `https://contoso.logicmonitor.com` it's `contoso`. Goes in the secret in step 5. |
| Access ID | From the API token in step 1. Goes in the secret in step 5. |
| Access key | From the API token in step 1. Goes in the secret in step 5. Never put it in a values file. |
| `global.userDefinedSecret` | Name of the Kubernetes secret that holds the three values above. Default in the example is `lm-credentials`. Lives in `values.local.yaml`. |
| `argus.clusterName` | The name the cluster gets in LogicMonitor, like `aks-demo-eastus2`. Lives in `values.local.yaml`. Don't change it after install. LogicMonitor ties the cluster's history to this name. |
| `argus.clusterTreeParentID` | The number ID of the resource group the cluster goes under. `1` is the root group. Lives in `values.local.yaml`. |
| `argus.resourceContainerID` | The number ID of the resource group Argus is allowed to add resources to. Required if the token's user isn't an Administrator. Lives in `values.local.yaml`. |
| Chart version | Used in step 8 with `--version`. The exact version from step 6, like `13.7.0`. |
| Tuning values | Optional. See [Reducing API load](#reducing-api-load). |

Your filled-in values file is `values.local.yaml`. It's in `.gitignore` so it doesn't get committed by accident. It holds no keys either. Keys go in the Kubernetes secret only.

## Setup

### Step 1. Get what you need from LogicMonitor

1. Sign in to your LogicMonitor portal.
2. Go to Settings → Users & Roles → LMv1 API Tokens and add a token for the user from the permissions table.
3. Copy the Access ID and Access Key before you save. The key isn't shown again after that.
4. Go to Resources and select the group you want the cluster under.
5. Open its Info tab and note the `system.deviceGroupId` value. That's your `argus.clusterTreeParentID`. If you're not an Administrator, use the same ID for `argus.resourceContainerID`, or the ID of the group your role can manage.

Store the access key in a password manager until step 5.

### Step 2. Open Cloud Shell

1. In the Azure portal, click the Cloud Shell icon in the top bar.
2. Pick Bash.
3. Select the subscription the cluster is in:

   ```bash
   az account set --subscription "<SUBSCRIPTION_ID>"
   az account show --query "{Name:name, Subscription:id}" -o table
   ```

   You should see the subscription you meant to use.
4. Check the tools:

   ```bash
   kubectl version --client
   helm version
   ```

   Both should print a version. LogicMonitor's charts need Helm 3.

### Step 3. Connect to the cluster

1. Download the kubeconfig:

   ```bash
   az aks get-credentials --resource-group "<RESOURCE_GROUP>" --name "<AKS_CLUSTER_NAME>" --overwrite-existing
   ```

2. Check you're on the right cluster:

   ```bash
   kubectl config current-context
   kubectl get nodes
   ```

   The context should be your cluster's name and every node should show `Ready`. On a Microsoft Entra ID cluster you may get a sign-in prompt the first time. Follow it.

Don't go on until the context is the cluster you mean to change.

### Step 4. Check your Kubernetes access

```bash
kubectl auth can-i create namespaces
kubectl auth can-i create secrets -n logicmonitor
kubectl auth can-i create clusterroles
kubectl auth can-i create clusterrolebindings
kubectl auth can-i create customresourcedefinitions
```

Every line should say `yes`. If any say `no`, fix your role in the permissions table first.

### Step 5. Create the namespace and the secret

1. Create the namespace:

   ```bash
   kubectl create namespace logicmonitor
   ```

2. Read the three values into the shell. The access key prompt doesn't echo, so it stays out of your screen and your shell history.

   ```bash
   read -rp "Portal name: " LM_ACCOUNT
   read -rp "Access ID: " LM_ACCESS_ID
   read -rsp "Access key: " LM_ACCESS_KEY; echo
   ```

3. Create the secret:

   ```bash
   kubectl create secret generic lm-credentials -n logicmonitor \
     --from-literal=account="$LM_ACCOUNT" \
     --from-literal=accessID="$LM_ACCESS_ID" \
     --from-literal=accessKey="$LM_ACCESS_KEY"
   unset LM_ACCOUNT LM_ACCESS_ID LM_ACCESS_KEY
   ```

4. Check it:

   ```bash
   kubectl get secret lm-credentials -n logicmonitor
   ```

   You should see `lm-credentials` with `DATA` set to `3`.

The secret must be in the same namespace the chart goes in. Using a secret this way needs chart version 5.0.0 or later.

### Step 6. Add the LogicMonitor Helm repo

```bash
helm repo add logicmonitor https://logicmonitor.github.io/helm-charts
helm repo update logicmonitor
helm search repo logicmonitor/lm-container
```

You should see `logicmonitor/lm-container` with a chart version. Note it down. Pinning an exact version means nothing changes until you choose to upgrade.

### Step 7. Create your values file

1. Get this repo into Cloud Shell:

   ```bash
   git clone https://github.com/RaeRucker/AKS-LogicMonitor-Monitoring.git
   cd AKS-LogicMonitor-Monitoring
   cp values.example.yaml values.local.yaml
   ```

2. Open it in the Cloud Shell editor:

   ```bash
   code values.local.yaml
   ```

3. Fill in `argus.clusterName`, `argus.clusterTreeParentID` and `argus.resourceContainerID`. The IDs are numbers with no quotes.
4. Leave `global.userDefinedSecret` as `lm-credentials` unless you named the secret something else.
5. Save with Ctrl+S.

### Step 8. Install the chart

```bash
helm upgrade --install --debug --wait --timeout 10m \
  --namespace logicmonitor \
  -f values.local.yaml \
  lmc \
  --version "<CHART_VERSION>" \
  logicmonitor/lm-container
```

It can take a few minutes. When it's done, Helm prints `STATUS: deployed`.

### Step 9. Check the pods

```bash
helm status lmc -n logicmonitor
kubectl get pods -n logicmonitor
```

Every pod should be `Running` with all containers ready. You should see an Argus pod, a Collectorset Controller pod, a kube-state-metrics pod and at least one collector pod. The collector pods can take a few more minutes to show up after the others.

Check Argus's log for errors:

```bash
kubectl logs -n logicmonitor -l "app.kubernetes.io/name=argus,app.kubernetes.io/instance=lmc" --tail=100
```

### Step 10. Check LogicMonitor

1. In the portal, go to Resources and open the parent group from step 1.
2. You should see a new group named `Kubernetes Cluster: <your clusterName>`.
3. Open it. Nodes show up first, then pods and services grouped by namespace.
4. Go to Settings → Collectors. You should see a collector group for the cluster with its collectors listed and up.

Data starts filling in over the next several minutes.

## Changing a setting later

Change the setting in `values.local.yaml` and run the upgrade again with the same release name, namespace and chart version:

```bash
helm upgrade --wait --namespace logicmonitor -f values.local.yaml lmc --version "<CHART_VERSION>" logicmonitor/lm-container
```

Then redo step 9. Don't edit the running Kubernetes objects by hand. The next Helm upgrade puts them back.

To see what settings exist and what's set right now, use [`HELM-VALUES.md`](HELM-VALUES.md).

To change the API token, update the secret and restart Argus and the Collectorset Controller:

```bash
kubectl rollout restart deployment -n logicmonitor -l "app.kubernetes.io/instance=lmc"
```

## Reducing API load

Argus keeps LogicMonitor in sync with the cluster. In a busy cluster, frequent full syncs and lots of parallel workers can add up to a lot of LogicMonitor API calls. LogicMonitor rate limits its API, and every tool using the same portal shares those limits.

[`values.rate-limit-tuned.example.yaml`](values.rate-limit-tuned.example.yaml) is an example that syncs less often and runs fewer workers. These are the settings it changes, with the defaults from the current chart:

| Setting | Chart default | Example |
|---|---|---|
| `argus.daemons.lmCacheSync.interval` | `1h` | `4h` |
| `argus.daemons.lmResourceSweeper.interval` | `10m` | `120m` |
| `argus.daemons.watcher.bulkSyncInterval` | `30m` | `4h` |
| `argus.daemons.watcher.runner.poolSize` | `10` | `5` |
| `argus.daemons.worker.poolSize` | `10` | `5` |

The trade-off is that changes in the cluster can take longer to show up in LogicMonitor, and deleted resources stay in the portal longer.

The example also turns off monitoring for some resource types with `argus.monitoring.disable`. Turning off a type means Argus doesn't add those objects to LogicMonitor at all, so you lose monitoring for them. The example list turns off pods, deployments and services, which is a big cut. Start with an empty list and only add types you know you don't need.

Newer chart versions already filter some high-churn types by default. Check the defaults for your chart version with `helm show values` before you add your own.

Change one setting at a time, run the upgrade, and check that what you need still shows up in LogicMonitor.

## If something goes wrong

| What you see | What to check |
|---|---|
| `az aks get-credentials` fails with AuthorizationFailed | You're missing Azure Kubernetes Service Cluster User Role on the cluster, or you're in the wrong subscription. Redo step 2. |
| `kubectl get nodes` says Forbidden | You can reach the cluster but have no Kubernetes role. See the permissions table. |
| `kubectl` says `kubelogin` is not found | Run `kubelogin --version`. If it's missing, run `az aks install-cli --install-location ~/bin/kubectl --kubelogin-install-location ~/bin/kubelogin` and open a new Cloud Shell session. |
| `kubectl` keeps asking you to sign in or gives an expired token error | Run `az login` again, then redo step 3. |
| Step 4 says `no` | Ask a cluster admin for the role in the permissions table. |
| Helm says `A valid accessID is required in the provided secret` | The secret is missing a value or a key name is wrong. Key names are case sensitive: `account`, `accessID`, `accessKey`. Redo step 5. |
| Helm says `A valid .Values.clusterName entry is required` | `argus.clusterName` is empty in `values.local.yaml`. |
| Helm times out | Run `kubectl get pods -n logicmonitor` and `kubectl describe pod <pod> -n logicmonitor` to see which pod is stuck and why. |
| Pods stuck in `Pending` | The nodes don't have enough CPU or memory free. Check `kubectl describe pod`. |
| Argus log shows 401 or authentication errors | The access ID or key is wrong, or the token was turned off in LogicMonitor. Recreate the secret and restart the pods. |
| Argus log shows 403 or insufficient permissions | The token's user can't manage the group in `argus.clusterTreeParentID` or `argus.resourceContainerID`. Non-admin users can't use the root group. |
| Argus log shows 429 errors | The portal is hitting its API limit. See [Reducing API load](#reducing-api-load). |
| Nothing shows up in LogicMonitor after 15 minutes | Check the Argus log, then check `argus.clusterTreeParentID` points at the group you're looking in. |

A good first set of commands for any problem:

```bash
kubectl config current-context
helm status lmc -n logicmonitor
kubectl get pods -n logicmonitor -o wide
kubectl logs -n logicmonitor -l "app.kubernetes.io/name=argus,app.kubernetes.io/instance=lmc" --tail=200
```

## How it's built

A few choices worth explaining:

- The API key lives in a Kubernetes secret that you create by hand, and the values file only names it. With `global.userDefinedSecret` set, the chart doesn't create its own secret and doesn't need the key in any file. That keeps keys out of git and out of `helm get values`.
- The key is typed at a hidden prompt so it doesn't end up in Cloud Shell's history file.
- The example tuning only touches Argus sync timing and worker counts. It doesn't change what the collectors collect.

## Files

| File | What it is |
|---|---|
| `values.example.yaml` | The values file to copy to `values.local.yaml`. Placeholders only. |
| `values.rate-limit-tuned.example.yaml` | The same plus the tuning settings from [Reducing API load](#reducing-api-load). |
| `HELM-VALUES.md` | How to see the settings you set, the settings in use, and every setting the chart has. |
| `SECURITY.md` | What not to commit and what to do if a key leaks. |
| `.github/workflows/ci.yml` | The checks below. |
| `.yamllint.yml` | yamllint settings used by CI. |

## Checks

CI runs on every push to main and on every pull request. It fails if any of these happen:

- a YAML file has a syntax error or fails yamllint
- a values file sets `accessID`, `accessKey` or `account`
- gitleaks finds a secret

CI doesn't install the chart. Nothing here has been run against a cluster in CI.

## Known gaps

- The resource type names in the example `argus.monitoring.disable` list aren't checked against the chart. LogicMonitor's docs only show `replicasets` as an example.
- The tuning values are a starting point, not measured results. The right numbers depend on the size of your cluster and how many other tools use your portal's API.
- Chart defaults change between versions. The defaults in the tuning table are from the chart's current values file.
- Cloud Shell sessions end after 20 minutes without activity. If that happens mid-install, open a new session, redo step 3 and run step 8 again.

## References

- [Installing the LM Container Helm Chart](https://www.logicmonitor.com/support/installing-the-lm-container-helm-chart)
- [User Defined Secrets in LM Container](https://www.logicmonitor.com/support/user-defined-secrets-in-lm-container)
- [Kubernetes Monitoring Considerations and Required Permissions](https://www.logicmonitor.com/support/kubernetes-monitoring-considerations-and-required-permissions)
- [Disabling Resources from Monitoring](https://www.logicmonitor.com/support/disabling-resources-from-monitoring)
- [Default Filtering for Kubernetes Resources](https://www.logicmonitor.com/support/default-filtering-for-kubernetes-resources)
- [Support Matrix for Kubernetes Monitoring](https://www.logicmonitor.com/support/monitoring/containers/kubernetes/support-matrix-for-kubernetes-monitoring)
- [LogicMonitor Helm charts source](https://github.com/logicmonitor/helm-charts)
- [Use Azure RBAC for Kubernetes authorization](https://learn.microsoft.com/azure/aks/manage-azure-rbac)
- [Microsoft Entra ID authentication for AKS](https://learn.microsoft.com/azure/aks/entra-id-control-plane-authentication)

This isn't an official LogicMonitor repo.
