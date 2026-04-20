# Connector Management

## Deploying a Connector

Define a [`TwingateConnector`](https://github.com/Twingate/kubernetes-operator/wiki/API-Reference#twingateconnector) object.

Example:
```
apiVersion: twingate.com/v1beta
kind: TwingateConnector
metadata:
  name: my-connector-auto-updating-image
spec:
  imagePolicy:
    schedule: "0 0 * * *"
```

> [!IMPORTANT]
> For production, run multiple connectors for high availability. Ensure they don’t fail simultaneously:
> 
> * If using imagePolicy, stagger update times to avoid simultaneous restarts.
> * Schedule pods on different nodes using affinity (via `podExtra` and `podLabels`).

An example for a production deployment:
```
apiVersion: twingate.com/v1beta
kind: TwingateConnector
metadata:
  name: my-production-connector-1
spec:
  imagePolicy:
    schedule: "0 0 * * *" # TODO: make this unique per connector
  podLabels:
    component: twingate-connector
  podExtra:
    affinity:
      podAntiAffinity:
        requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: component
                operator: In
                values:
                - twingate-connector
            topologyKey: kubernetes.io/hostname
```

## Adding a sidecar to connector

Use the [`TwingateConnector.spec.sidecarContainers`](https://github.com/Twingate/kubernetes-operator/wiki/API-Reference#twingateconnectorspec) property.

Example:

```
apiVersion: twingate.com/v1beta
kind: TwingateConnector
metadata:
  name: my-connector-auto-updating-image
spec:
  imagePolicy:
    schedule: "0 0 * * *"
  sidecarContainers
    - name: filebeat-sidecar
      image: docker.elastic.co/beats/filebeat:7.5.0
      ...
```


# Resource Management

## Exposing a cluster workload by annotating an existing Service

Edit the `Service` and under `metadata.annotations` add the annotation `twingate.com/resource` with a `"true"` value.
Note that `"true"` is quoted because annotation values are strings, and an unquoted true will be incorrectly interpreted as a boolean.

When you do this, the operator will create a `TwingateResource` object based on your `Service` properties.
You can further customize the generated `TwingateResource` object by adding more annotations on the `Service`, each matches the respective `TwingateResource` [spec property](https://github.com/Twingate/kubernetes-operator/wiki/API-Reference#twingateresourcespec):
- `resource.twingate.com/name` - the resource's name in the Twingate Admin Console.
- `resource.twingate.com/alias` - the resource's alias.
- `resource.twingate.com/isBrowserShortcutEnabled` - wether the “Open in Browser” should show for this resource.
- `resource.twingate.com/securityPolicyId` - assign a [Security Policy](https://www.twingate.com/docs/security-policies) to this resource.
- `resource.twingate.com/isVisible` - is the resource visible in the client dropdown menu.
- `resource.twingate.com/syncLabels` - allows turning off the default behaviors of syncing labels as tags to Twingate.

Example:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service-local
  annotations:
    resource.twingate.com: "true"
    resource.twingate.com/alias: "myapp.internal"
spec:
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376
      name: first
    - protocol: UDP
      port: 22
      targetPort: 9376
      name: second
```

## Tagging Resources

Labels set on the `TwingateResource` object will automatically propagate to Twingate as [resource tags](https://www.twingate.com/docs/tags).
You can disable this behavior by setting `syncLabels: false` property (see [API docs](https://github.com/Twingate/kubernetes-operator/wiki/API-Reference#twingateresourcespec)) on the resource:

Example:

```
apiVersion: twingate.com/v1beta
kind: TwingateResource
metadata:
  name: my-twingate-resource
  labels:
    env: dev
spec:
  name: My K8S Resource
  address: my.default.cluster.local
  syncLabels: false # will prevent syncing labels to twingate
``` 

### Default Tags

Operator also supports applying a certain set of labels system-wide - to all `TwingateResource` objects managed by the operator.
When deploying the operator you can define `defaultResourceTags` in [values.yaml](https://github.com/Twingate/kubernetes-operator/blob/main/deploy/twingate-operator/values.yaml#L21C4-L21C23).

