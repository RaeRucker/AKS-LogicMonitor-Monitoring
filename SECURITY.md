# Security

## Do not commit secrets

Keep the following out of Git history:

- LogicMonitor access IDs and access keys
- Azure tenant IDs and subscription IDs
- Customer or company names
- Production AKS cluster names
- Internal resource group names
- LogicMonitor resource/container IDs tied to a real environment
- kubeconfig files or authentication tokens

Use the placeholders in the example files and create local copies for real environments.

## If a credential is exposed

Treat it as compromised. Revoke or rotate it in the source system and remove it from any published Git history before continuing.

## Context validation

Destructive Kubernetes operations should only be performed after confirming both the Azure subscription and active Kubernetes context.
