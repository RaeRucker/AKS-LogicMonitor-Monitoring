# Helm Values: What Can I Change?

When troubleshooting or tuning LM Container, the phrase "show me the Helm values" can mean three different things.

## User-supplied values

Shows only the values explicitly provided to the installed release:

```powershell
helm get values lmc -n logicmonitor -o yaml
```

Use this when you want to know what your team intentionally overrode.

## Computed values

Shows the release values after Helm combines your overrides with chart defaults:

```powershell
helm get values lmc -n logicmonitor -a -o yaml
```

Use this when you want to know what the installed release is actually using.

## Every default value exposed by the chart

First identify the chart version:

```powershell
helm list -n logicmonitor
```

Then inspect that exact chart version:

```powershell
helm show values logicmonitor/lm-container --version "<CHART_VERSION>"
```

Export it for review:

```powershell
helm show values logicmonitor/lm-container `
    --version "<CHART_VERSION>" `
    > .\lm-container-default-values.yaml
```

This is the best command for discovering tunable options before creating an override.

## Rendered release details

All release information:

```powershell
helm get all lmc -n logicmonitor
```

Rendered Kubernetes manifests only:

```powershell
helm get manifest lmc -n logicmonitor
```

Release status:

```powershell
helm status lmc -n logicmonitor --show-resources
```

Revision history:

```powershell
helm history lmc -n logicmonitor
```

## Recommended workflow

1. `helm list` to record the chart version.
2. `helm get values` to capture your overrides.
3. `helm get values -a` to capture the computed state.
4. `helm show values` for the exact chart version to see available settings.
5. Put only the settings you want to change into your local override file.
6. Apply them with `helm upgrade`.
7. Validate pods, logs, LogicMonitor discovery, and API behavior.

Do not assume value paths from another LM Container release are valid for yours.
