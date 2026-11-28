# Changelog

## Unreleased

- Rewrote the README with permissions, settings, Cloud Shell setup steps and troubleshooting
- The API key now goes in a Kubernetes secret through `global.userDefinedSecret` instead of the values files
- Added chart defaults to the tuning example
- Added CI with yamllint, a check for keys in values files, and gitleaks

## 1.0.0

- First release
- Install steps for the LM Container chart on AKS
- How to see Helm values
- Example values file and tuning example
