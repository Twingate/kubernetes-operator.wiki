The Twingate Operator's goal is to make exposing services running on Kubernetes via Twingate as easy as possible.

This guide will show you how to deploy the Twingate Operator and define your first TwingateResource.

## Pre-requisites

To follow this guide, you will need a Kubernetes cluster with admin permissions.

## Installing the Operator

1. Go to your Twingate Admin console at `http://<network slug>.twingate.com/`:
    1. Create a new Remote Network that'll represent your Kubernetes Cluster.
        1. Grab the ID (you can find it in the URL - `https://<network slug>.twingate.com/networks/<the remote network id>`)
    1. Create a new API key with "Read, Write, & Provision" permissions.
      1. The API settings is found under Settings -> API section (or you can navigate directly to it via `https://<network slug>.twingate.com/settings/api`)
1. Create a `values.yaml` with the following values:

```yaml
twingateOperator:
  apiKey: "<the api key from step 1>"
  network: "<network slug>"
  remoteNetworkId: "<the id of the remote network from step 1>"
  logFormat: "plain|full|json"
```

(You can look at reference [values.yaml](https://github.com/Twingate/kubernetes-operator/blob/main/deploy/twingate-operator/values.yaml) to see the full list of configuration values)

1. Install the operator using Helm (add -n [namespace] if you want to install to a specific namespace):

```bash
helm upgrade twop oci://ghcr.io/twingate/helmcharts/twingate-operator --install --wait -f ./values.yaml
```

The Twingate Operator introduces new custom resources definitions (CRDs) to Kubernetes to allow declaring various Twingate related settings as Kubernetes objects and have their settings sync to Twingate.
You can see the full references for these CRDs at the [[API Reference]].
For this guide the CRDs of interest are:

* `TwingateConnector`
* `TwingateResource`
* `TwingateResourceAccess`

## Deploy a Connector to connect your cluster to Twingate

In order to start exposing resources on your cluster via Twingate, you first need to run a [Twingate Connector](https://www.twingate.com/docs/connectors) on your cluster.
To do that we simply need to define a `TwingateConnector` resource:

```yaml
apiVersion: twingate.com/v1beta
kind: TwingateConnector
metadata:
  name: my-connector
spec:
  imagePolicy:
    provider: dockerhub
    schedule: "0 0 * * *"
```

This will have the operator provision a new connector and deploy it to the cluster.
Also notice that we've given our connector and [imagePolicy](https://github.com/Twingate/kubernetes-operator/wiki/API-Reference#twingateconnectorspecimagepolicy) that'll check and auto-update it if necessary every day at 00:00.


## Defining your first Twingate Resource

Lets assume you have an existing Kubernetes `Service` called `foo` and you want to allow accessing it via Twingate.
The service's internal DNS name would be - `foo.default.svc.cluster.local`.
Lets define a `TwingateResource` that'll define a Twingate Resource for our `foo` service:

```yaml
apiVersion: twingate.com/v1beta
kind: TwingateResource
metadata:
  name: foo
spec:
  name: Foo
  address: foo.default.svc.cluster.local
  alias: foo.local
```

Now, lets also configure who can access this resource using `TwingateResourceAccess`.
`TwingateResourceAccess` expects a `principal` which is a Group\ServiceAccount that we want to give access to.
We can specify the `principal` by `principalId` which is an ID for a Group\Service-Account or we can reference it by name using `principalExternalRef`.
Lets assume we have a `DevOps Engineers` group that we want to allow accessing this resource:

```yaml
apiVersion: twingate.com/v1beta
kind: TwingateResourceAccess
metadata:
  name: foo-devops-access
spec:
  resourceRef:
    name: foo
    namespace: default
  principalExternalRef:
    type: group
    name: DevOps Engineers
```
