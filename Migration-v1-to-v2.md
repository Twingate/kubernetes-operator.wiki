v2 of the operator drops two long-deprecated features. This guide covers what changed and the upgrade path.

## What changed

**Legacy Service annotations removed.** The old `twingate.com/resource*` annotations no longer work; use the `resource.twingate.com*` form. The mapping is:

* `twingate.com/resource` -> `resource.twingate.com`
* `twingate.com/resource-name` -> `resource.twingate.com/name`
* `twingate.com/resource-alias` -> `resource.twingate.com/alias`
* `twingate.com/resource-isVisible` -> `resource.twingate.com/isVisible`
* `twingate.com/resource-isBrowserShortcutEnabled` -> `resource.twingate.com/isBrowserShortcutEnabled`
* `twingate.com/resource-securityPolicyId` -> `resource.twingate.com/securityPolicyId`
* `twingate.com/resource-syncLabels` -> `resource.twingate.com/syncLabels`

**Kubernetes proxy removed.** The `spec.proxy` field on `TwingateResource` is gone. Kubernetes resources now bind to a Gateway with `spec.gatewayRef` (see [[Identity Firewall|Guide-Identity-Firewall#kubernetes-resources]]), and `type: Kubernetes` can no longer be created by annotating a `Service`. The bundled gateway subchart is what exposes in-cluster Kubernetes access.

## Before you upgrade

Rename any legacy annotations on your `Service` objects to the `resource.twingate.com*` form using the mapping above. Do this while still on v1 so nothing breaks during the upgrade.

## Upgrade path

> [!IMPORTANT]
> Helm does not upgrade CRDs in `crds/`. You must apply the new CRDs yourself (step 3), or the new fields and validations will be missing.

1. **Disable the gateway subchart.** Set `gateway.enabled: false` and upgrade. This removes the in-cluster Kubernetes access resource so it can be recreated cleanly under the new model.

```yaml
# values.yaml
twingateOperator:
  network: "<network slug>"
  apiKey: "<api key>"
  remoteNetworkId: "<remote network id>"

gateway:
  enabled: false
```

2. **Delete manual Kubernetes resources.** Delete any `TwingateResource` of `type: Kubernetes` you created by hand. In v1 these all use the now-removed `spec.proxy` field, so they must be deleted before upgrading and re-created under the Gateway model (step 4).

3. **Apply the new CRDs.** Helm does not upgrade CRDs, and they are not published on their own; they ship inside the chart. Pull the same chart you are about to install and apply the CRDs from its `crds/` directory so they match the chart version:

```bash
helm pull oci://ghcr.io/twingate/helmcharts/twingate-operator --untar
kubectl apply -f twingate-operator/crds/
```

4. **Upgrade the operator and re-enable the gateway subchart.** Set `gateway.enabled: true` again and run the Helm upgrade. Without `--version`, this installs the latest published chart:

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
```

```bash
helm upgrade twop oci://ghcr.io/twingate/helmcharts/twingate-operator --install --wait -f ./values.yaml
```

The gateway subchart re-provisions in-cluster Kubernetes access under the new Gateway model. Re-declare any hand-authored Kubernetes resources with `gatewayRef` instead of `proxy`.
