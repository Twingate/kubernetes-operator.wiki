v2 of the operator drops two long-deprecated features and changes how object references resolve namespaces. This guide covers what changed and the upgrade path.

## What changed

**Legacy Service annotations removed.** The old `twingate.com/resource*` annotations no longer work; use the `resource.twingate.com*` form. The mapping is:

| v1 (removed) | v2 |
| --- | --- |
| `twingate.com/resource` | `resource.twingate.com` |
| `twingate.com/resource-name` | `resource.twingate.com/name` |
| `twingate.com/resource-alias` | `resource.twingate.com/alias` |
| `twingate.com/resource-isVisible` | `resource.twingate.com/isVisible` |
| `twingate.com/resource-isBrowserShortcutEnabled` | `resource.twingate.com/isBrowserShortcutEnabled` |
| `twingate.com/resource-securityPolicyId` | `resource.twingate.com/securityPolicyId` |
| `twingate.com/resource-syncLabels` | `resource.twingate.com/syncLabels` |

**Kubernetes proxy removed.**

* The `spec.proxy` field on `TwingateResource` is gone. Kubernetes resources now bind to a Gateway with `spec.gatewayRef` (see [[Identity Firewall|Guide-Identity-Firewall#kubernetes-resources]]).
* `type: Kubernetes` can no longer be created by annotating a `Service`.
* The bundled gateway subchart (which exposes in-cluster Kubernetes access) restructured its `values.yaml`: the annotation-based `twingate.resource.extraAnnotations` block is replaced by `twingateOperator.gateway.*` and `twingateOperator.kubernetesResource.*` fields (see step 4 below).

**Object references resolve in their own namespace.** A reference that omits `namespace` now resolves in the declaring resource's namespace instead of `default`, following Kubernetes convention. Only references that relied on that fallback to reach the `default` namespace from a resource living elsewhere are affected, and of the reference fields only `TwingateResourceAccess`'s `resourceRef` and `groupRef` existed in v1:

* `resourceRef` had no `namespace` default in the v1 CRD; the fallback to `default` came from the operator itself, so nothing is stored on existing objects and resolution changes as soon as the v2 operator is running. It is immutable, so an affected `TwingateResourceAccess` has to be deleted and recreated with an explicit `namespace`.
* `groupRef` defaulted to `namespace: default` in the v1 CRD, so existing objects have that value persisted and keep resolving to `default` no matter which operator version is running. The new behavior needs both the new CRDs, which stop the API server injecting `namespace: default` on write, and the v2 operator; it applies only to objects created once both are in place.

> [!NOTE]
> `resourceRef` and `groupRef` are immutable as a whole, so removing an explicit `namespace: default` from an existing `TwingateResourceAccess` is rejected. Leave existing objects as they are, or delete and recreate them.

## Before you upgrade

Do the following, as they apply to you, while still on v1 so nothing breaks during the upgrade.

1. **Rename legacy annotations.** Rename any legacy annotations on your `Service` objects to the `resource.twingate.com*` form using the mapping above.

2. **Pin cross-namespace `resourceRef` references.** If a `TwingateResourceAccess` outside the `default` namespace references a `TwingateResource` in `default` without naming it, delete it and recreate it with an explicit `resourceRef.namespace`. `resourceRef` is immutable, so it cannot be patched in place, and the principal loses access to the resource until the object is back. Recreate it while still on v1 so `groupRef` keeps its stored `namespace: default`. If you instead recreate it after applying the v2 CRDs, set `groupRef.namespace` explicitly whenever the `TwingateGroup` is not in the `TwingateResourceAccess`'s own namespace.

For most users this is the whole migration: make these two changes, apply the new CRDs (step 3 below, required for every upgrade), then upgrade normally. The rest of the **Upgrade path** is only needed if you use the bundled gateway subchart or created `type: Kubernetes` resources by hand.

## Upgrade path

Applying the new CRDs (step 3) is part of every upgrade. The other steps in this section are only for the bundled gateway subchart and hand-authored `type: Kubernetes` resources; if you use neither, you are done after the two pre-upgrade steps and the CRD apply.

> [!WARNING]
> Twingate access to the cluster's Kubernetes API is interrupted for the duration of this migration: it goes down when the v1 Kubernetes resources are removed (step 1 for the bundled gateway subchart, step 2 for hand-authored ones) and returns once they are re-provisioned under the Gateway model (step 4 for the bundled gateway subchart, step 5 for hand-authored ones). Plan a maintenance window. Network resources reached through a Connector are unaffected.

1. **Disable the gateway subchart.** Set `gateway.enabled: false` and upgrade. This removes the in-cluster Kubernetes access resource so it can be recreated cleanly under the new model.

```yaml
# values.yaml
twingateOperator:
  network: "<network slug>"
  apiKey: "<api key>"
  remoteNetworkId: "<remote network id>"

gateway:
  enabled: false # disable the subchart so in-cluster access can be recreated under the Gateway model
```

2. **Delete manual Kubernetes resources.** Delete any `TwingateResource` of `type: Kubernetes` you created by hand. In v1 these all use the now-removed `spec.proxy` field, so they must be deleted before upgrading and re-created under the Gateway model (step 5).

3. **Apply the new CRDs.** Helm does not upgrade CRDs, and they are not published on their own; they ship inside the chart, so you must apply them yourself or the new fields and validations will be missing. Pull the same chart you are about to install and apply the CRDs from its `crds/` directory so they match the chart version:

```bash
helm pull oci://ghcr.io/twingate/helmcharts/twingate-operator --untar
kubectl apply -f twingate-operator/crds/
```

4. **Upgrade the operator and re-enable the gateway subchart.** Set `gateway.enabled: true` again, but also restructure the subchart's values. The chart now renders the Gateway custom resources directly instead of annotating the Gateway `Service`, so the old `gateway.twingate.resource.extraAnnotations` block is replaced by `gateway.twingateOperator.gateway.*` and `gateway.twingateOperator.kubernetesResource.*`.

Before (v1 subchart, annotation-based):

```yaml
# values.yaml
twingateOperator:
  network: "<network slug>"
  apiKey: "<api key>"
  remoteNetworkId: "<remote network id>"

gateway:
  enabled: true
  twingate:
    network: "<network slug>"
    # v1: Kubernetes resource configured via annotations here; removed in v2
    resource:
      enabled: true
      extraAnnotations:
        resource.twingate.com/name: "My Kubernetes Cluster"
        resource.twingate.com/alias: "my-k8s-cluster.int"
```

After (v2 subchart, resource fields):

```yaml
# values.yaml
twingateOperator:
  network: "<network slug>"
  apiKey: "<api key>"
  remoteNetworkId: "<remote network id>"

gateway:
  enabled: true
  twingate:
    network: "<network slug>"
  # v2: replaces the v1 twingate.resource block
  twingateOperator:
    gateway:
      enabled: true
    kubernetesResource:
      enabled: true
      name: "My Kubernetes Cluster"
      alias: "my-k8s-cluster.int"
```

What moved:

* `gateway.twingate.resource.enabled` splits into two toggles: `gateway.twingateOperator.gateway.enabled` renders the Gateway, and `gateway.twingateOperator.kubernetesResource.enabled` renders the in-cluster Kubernetes resource (which requires the Gateway toggle).
* The `resource.twingate.com/*` annotations under `gateway.twingate.resource.extraAnnotations` become fields under `gateway.twingateOperator.kubernetesResource` (`name`, `alias`, `securityPolicyId`, and so on). Any `TwingateResource` spec field passes through directly.

Run the Helm upgrade. Without `--version`, this installs the latest published chart:

```bash
helm upgrade twop oci://ghcr.io/twingate/helmcharts/twingate-operator --install --wait -f ./values.yaml
```

The gateway subchart re-provisions in-cluster Kubernetes access under the new Gateway model. The in-cluster `TwingateResource` keeps the name `<release>-gateway-resource`, so existing `TwingateResourceAccess` references resolve again once it is recreated.

5. **Re-declare hand-authored Kubernetes resources.** Only if you deleted any in step 2. Re-create each `TwingateResource` of `type: Kubernetes`, binding it to a `TwingateGateway` with `spec.gatewayRef` in place of the removed `spec.proxy` field (see [[Identity Firewall|Guide-Identity-Firewall#kubernetes-resources]]).

```yaml
apiVersion: twingate.com/v1beta
kind: TwingateResource
metadata:
  name: my-cluster
spec:
  type: Kubernetes
  name: My Cluster
  address: kubernetes.default.svc.cluster.local
  gatewayRef:
    name: my-gateway
```
