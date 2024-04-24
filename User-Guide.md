# Exposing a cluster workload by annotating an existing Service

Edit the `Service` and under `metadata.annotations` add the annotation `twingate.com/resource` with a `"true"` value.
Note that `"true"` is quoted because annotation values are strings, and an unquoted true will be incorrectly interpreted as a boolean.

When you do this, the operator will create a `TwingateResource` object based on your `Service` properties.
You can further customize the generated `TwingateResource` object by adding more annotations on the `Service`, each matches the respective `TwingateResource` [spec property](https://github.com/Twingate/kubernetes-operator/wiki/API-Reference#twingateresourcespec):
- `twingate.com/resource-alias` - the resource's alias
- `twingate.com/resource-isBrowserShortcutEnabled` - 
- `twingate.com/resource-securityPolicyId`
- `twingate.com/resource-isVisible`

For example, here's an annotatted `Service` objects:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service-local
  annotations:
    twingate.com/resource: "true"
    twingate.com/resource-alias: "myapp.internal"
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