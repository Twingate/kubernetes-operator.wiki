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

## Protocol and Port Restrictions

By default, the operator automatically restricts the Twingate resource's protocols to the ports defined in the Kubernetes Service spec. You can override this behavior with the following annotations:

- `resource.twingate.com/protocols.tcp.policy` — set to `ALLOW_ALL` or `RESTRICTED`
- `resource.twingate.com/protocols.tcp.ports` — comma-separated ports or ranges (e.g. `"80"`, `"80,443"`, `"8080-8090,443"`)
- `resource.twingate.com/protocols.udp.policy` — same as TCP
- `resource.twingate.com/protocols.udp.ports` — same as TCP
- `resource.twingate.com/protocols.allowIcmp` — `"true"` or `"false"`

When port annotations are set, the policy is automatically set to `RESTRICTED` unless explicitly overridden with a policy annotation.

Example — restrict a service to only TCP port 80:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-web-app
  annotations:
    resource.twingate.com: "true"
    resource.twingate.com/alias: "myapp.internal"
    resource.twingate.com/protocols.tcp.policy: "RESTRICTED"
    resource.twingate.com/protocols.tcp.ports: "80"
spec:
  selector:
    app.kubernetes.io/name: MyApp
  ports:
    - protocol: TCP
      port: 80
      targetPort: 8080
    - protocol: TCP
      port: 443
      targetPort: 8443
```

In this example, even though the Service exposes ports 80 and 443, the Twingate resource will only allow access to TCP port 80.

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

