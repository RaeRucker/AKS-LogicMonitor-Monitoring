# Seeing the Helm values

"Show me the Helm values" can mean three different things. Each one has its own command. Run them in Cloud Shell after step 3 of the [README](README.md).

## What you set

```bash
helm get values lmc -n logicmonitor -o yaml
```

This shows only the values you passed in with `-f` or `--set`. Use it to see what you changed from the defaults.

## What the release is using

```bash
helm get values lmc -n logicmonitor -a -o yaml
```

`-a` adds the chart defaults to your values, so you see the full set the release is running with. This is usually the quickest one when something isn't working.

## Every setting the chart has

1. Find the chart version you're on:

   ```bash
   helm list -n logicmonitor
   ```

   The version is the number at the end of the `CHART` column, like `lm-container-13.7.0`.

2. Show the defaults for that exact version:

   ```bash
   helm show values logicmonitor/lm-container --version "<CHART_VERSION>"
   ```

3. To read it more easily, save it to a file and open it in the editor:

   ```bash
   helm show values logicmonitor/lm-container --version "<CHART_VERSION>" > lm-container-default-values.yaml
   code lm-container-default-values.yaml
   ```

   To download it, use Manage files → Download in the Cloud Shell toolbar and enter the file's path.

Settings for Argus sit under `argus:` and settings for the Collectorset Controller under `collectorset-controller:`.

## Other release details

| Command | What it shows |
|---|---|
| `helm status lmc -n logicmonitor --show-resources` | Release status and the Kubernetes objects it created |
| `helm get manifest lmc -n logicmonitor` | The Kubernetes YAML Helm applied |
| `helm get all lmc -n logicmonitor` | Values, notes, hooks and manifests together |
| `helm history lmc -n logicmonitor` | Every upgrade and rollback with its revision number |

## Changing a setting

1. Run `helm list` and note the chart version.
2. Run `helm get values -a` and save the output, so you have a copy of what it was before.
3. Run `helm show values` for that version and find the setting you want.
4. Add only that setting to `values.local.yaml`.
5. Run the upgrade from [Changing a setting later](README.md#changing-a-setting-later).
6. Check the pods, the Argus log and LogicMonitor.

Setting names can change between chart versions. Don't assume a setting from another version works on yours.

`helm get values` doesn't show your access key, because the key is in the Kubernetes secret and not in the values.
