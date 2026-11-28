# Security

## Keep keys out of git

The LogicMonitor access ID and access key go in a Kubernetes secret, never in a values file. The README's step 5 shows how.

Don't commit any of these either:

- `values.local.yaml` or any other filled-in values file
- Azure tenant IDs, subscription IDs or resource group names
- real cluster names or LogicMonitor portal names
- LogicMonitor group IDs from a real portal
- kubeconfig files or tokens

`.gitignore` already skips `values.local.yaml`, `.env` files and `*.kubeconfig`.

## If a key leaks

Treat it as compromised. Turn off or delete the API token in LogicMonitor, create a new one, and update the Kubernetes secret. If the key was pushed to GitHub, deleting the file isn't enough. It's still in the history.

## Before you change anything

Run `kubectl config current-context` and check it's the cluster you mean to change. Do this before every upgrade, restart or delete.
