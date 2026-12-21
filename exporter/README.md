<!-- SPDX-License-Identifier: Apache-2.0 -->
<!-- Copyright (c) 2026 NVIDIA Corporation -->

# Read the SkyPilot job result in Workload Map

Kueue can report `Finished=True` with reason `Succeeded` when a Pod group ends after a failed command. For example, this Kueue Workload has two terminal conditions.

```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: Workload
status:
  conditions:
    - type: Finished
      status: "True"
      reason: Succeeded
    - type: skypilot.co/JobFinished
      status: "True"
      reason: Failed
      lastTransitionTime: "2026-12-21T03:38:33Z"
```

The [Karta definition](skypilot-kueue.yaml) tells the exporter to use the SkyPilot result. Here the active `dsx_workload_status` phase is `Failed`. Reason `Succeeded` on the SkyPilot condition maps to `Completed`. Without a true SkyPilot condition, the definition keeps the Workload Map 0.4.0 Kueue rules.

The [Helm settings](values.yaml) also expose the condition's reason and transition time as `skypilot_job_status` and `skypilot_end_time`. These optional labels appear only when SkyPilot reports a result. The time is a string label. Omit the time rule if the added Prometheus series are undesirable.

## Enable the proposed SkyPilot setting

This example requires a jobs controller with the proposed patch. Set the Kubernetes context and namespace to those of the dedicated managed tasks. Restart the controller after updating its configuration.

```yaml
jobs:
  kueue_workload_retention:
    - context: kind-sky-finish
      namespace: skytest
      seconds: 120
```

The controller needs permission to list Pods, list and patch Kueue Workloads and patch `workloads/status` in that namespace. It leaves Kueue’s `Finished` condition alone. Before removing a configured namespace or uninstalling the patch, set `seconds` to zero and restart. Wait for `kubectl get workloads.kueue.x-k8s.io -n skytest -l skypilot.co/retain-job-outcome=true` to return no objects. Otherwise a finalizer can hold deletion indefinitely.

## Update an existing exporter

These commands assume a Workload Map 0.4.0 Helm release with the exporter enabled. Run them from this directory with the intended kubeconfig. Set the release and namespace to match your installation.

```sh
RELEASE=workload-map
NS=monitoring
CHART=oci://ghcr.io/dsx-ai-factory/workload-map/karta
VERSION=0.4.0

helm get values "$RELEASE" -n "$NS" --all
kubectl get crd kartas.run.ai
```

If the CRD is absent, install it once with `helm show crds "$CHART" --version "$VERSION" | kubectl create -f -`. The Karta is cluster-scoped. Check other consumers that select experimental definitions before applying it.

Helm replaces lists. Preserve existing `metrics.labelRules` and `kartaDefinitionSource.cluster.include` entries when merging `values.yaml`. If the release already accepts all cluster definitions, leave its include list empty. Check that exclusions allow the new definition. Enabling experimental definitions also affects the selected catalog entries.

```sh
kubectl apply --server-side -f skypilot-kueue.yaml
helm upgrade "$RELEASE" "$CHART" --version "$VERSION" -n "$NS" \
  --reuse-values --skip-crds --set crdUpgrader.enabled=false \
  -f values.yaml --dry-run=server --hide-secret
```

Inspect the rendered settings. To apply the upgrade, replace `--dry-run=server --hide-secret` with `--wait`. The command leaves the shared CRD unchanged and disables the chart's CRD upgrade hook for this release. Preserve the existing hook setting if this release manages the CRD.

## Verify the result

While the Workload still exists, read the exporter Service. Adjust the Service name if the release uses a name override.

```sh
kubectl get --raw "/api/v1/namespaces/$NS/services/http:dsx-workload-exporter:metrics/proxy/metrics" \
  | grep '^dsx_workload_status{' | grep 'karta="skypilot-kueue-workload-v1beta2"' | grep '} 1$'
```

Check the Workload UID, `observation_valid="true"` and the active phase. A retained Workload remains visible during deletion. The exporter drops its rows once Kubernetes removes it. This configuration only reads Workloads. SkyPilot must write the condition and manage retention.

In the local Kind check, two exporter 0.4.0 instances read the same Workloads. The custom mapping passed six synthetic cases covering opposite results, each SkyPilot result alone, and native Kueue success or failure to start. A server-side Helm dry run preserved the original exporter's namespace selection and Pod association. The original release remained unchanged.
