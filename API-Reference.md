# API Reference

Packages:

- [twingate.com/v1beta](#twingatecomv1beta)

# twingate.com/v1beta

Resource Types:

- [TwingateCertificateAuthority](#twingatecertificateauthority)

- [TwingateConnector](#twingateconnector)

- [TwingateGateway](#twingategateway)

- [TwingateGroup](#twingategroup)

- [TwingateResourceAccess](#twingateresourceaccess)

- [TwingateResource](#twingateresource)




## TwingateCertificateAuthority
<sup><sup>[↩ Parent](#twingatecomv1beta )</sup></sup>






TwingateCertificateAuthority represents a Certificate Authority in Twingate.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
      <td><b>apiVersion</b></td>
      <td>string</td>
      <td>twingate.com/v1beta</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b>kind</b></td>
      <td>string</td>
      <td>TwingateCertificateAuthority</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#objectmeta-v1-meta">metadata</a></b></td>
      <td>object</td>
      <td>Refer to the Kubernetes API documentation for the fields of the `metadata` field.</td>
      <td>true</td>
      </tr><tr>
        <td><b><a href="#twingatecertificateauthorityspec">spec</a></b></td>
        <td>object</td>
        <td>
          TwingateCertificateAuthoritySpec defines the desired state of TwingateCertificateAuthority<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>status</b></td>
        <td>object</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateCertificateAuthority.spec
<sup><sup>[↩ Parent](#twingatecertificateauthority)</sup></sup>



TwingateCertificateAuthoritySpec defines the desired state of TwingateCertificateAuthority

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name used at creation if the Certificate Authority doesn't exist yet in Twingate.<br/>
          <br/>
            <i>Validations</i>:<li>self == oldSelf: name is immutable</li>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b><a href="#twingatecertificateauthorityspecsecretref">secretRef</a></b></td>
        <td>object</td>
        <td>
          Reference to the kubernetes.io/tls Secret the CA's public certificate (ca.crt) is read from.<br/>
          <br/>
            <i>Validations</i>:<li>self == oldSelf: secretRef is immutable</li>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>id</b></td>
        <td>string</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>type</b></td>
        <td>enum</td>
        <td>
          Type of the Certificate Authority. Only X509 is currently supported.<br/>
          <br/>
            <i>Enum</i>: X509<br/>
            <i>Default</i>: X509<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateCertificateAuthority.spec.secretRef
<sup><sup>[↩ Parent](#twingatecertificateauthorityspec)</sup></sup>



Reference to the kubernetes.io/tls Secret the CA's public certificate (ca.crt) is read from.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the Secret object.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>namespace</b></td>
        <td>string</td>
        <td>
          Namespace of the Secret object. Defaults to the TwingateCertificateAuthority's own namespace when omitted.<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>

## TwingateConnector
<sup><sup>[↩ Parent](#twingatecomv1beta )</sup></sup>






TwingateConnector represents a Connector in Twingate.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
      <td><b>apiVersion</b></td>
      <td>string</td>
      <td>twingate.com/v1beta</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b>kind</b></td>
      <td>string</td>
      <td>TwingateConnector</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#objectmeta-v1-meta">metadata</a></b></td>
      <td>object</td>
      <td>Refer to the Kubernetes API documentation for the fields of the `metadata` field.</td>
      <td>true</td>
      </tr><tr>
        <td><b><a href="#twingateconnectorspec">spec</a></b></td>
        <td>object</td>
        <td>
          TwingateConnectorSpec defines the desired state of TwingateConnector<br/>
          <br/>
            <i>Validations</i>:<li>(!has(oldSelf.id) || self.id == oldSelf.id): id is immutable once set</li><li>(!has(oldSelf.remoteNetworkId) || self.remoteNetworkId == oldSelf.remoteNetworkId): remoteNetworkId is immutable once set</li><li>(has(self.image) && !has(self.imagePolicy)) || (!has(self.image) && has(self.imagePolicy)) || (!has(self.image) && !has(self.imagePolicy)): Can define either `image` or `imagePolicy`, not both.</li>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>status</b></td>
        <td>object</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateConnector.spec
<sup><sup>[↩ Parent](#twingateconnector)</sup></sup>



TwingateConnectorSpec defines the desired state of TwingateConnector

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>containerExtra</b></td>
        <td>object</td>
        <td>
          Extra container configuration for the Connector Deployment's pod template at `.spec.template.spec.containers`.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>hasStatusNotificationsEnabled</b></td>
        <td>boolean</td>
        <td>
          Enable status notifications for the Connector.<br/>
          <br/>
            <i>Default</i>: true<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>id</b></td>
        <td>string</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateconnectorspecimage">image</a></b></td>
        <td>object</td>
        <td>
          Image defines the image to use for the Connector.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateconnectorspecimagepolicy">imagePolicy</a></b></td>
        <td>object</td>
        <td>
          ImagePolicy defines the image to use for the Connector and a schedule to keep it up to date.<br/>
          <br/>
            <i>Validations</i>:<li>self.provider != "google" || (self.provider == "google" && !has(self.repository)): Google provider requires specifying repository.</li>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>logAnalytics</b></td>
        <td>boolean</td>
        <td>
          Enable real-time connection logs.<br/>
          <br/>
            <i>Default</i>: true<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>logLevel</b></td>
        <td>integer</td>
        <td>
          Log level for the Connector (-1 to 7: -1 for no logs, 0 - least verbose, 7 - most verbose, default: 3).<br/>
          <br/>
            <i>Default</i>: 3<br/>
            <i>Minimum</i>: -1<br/>
            <i>Maximum</i>: 7<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the Connector (optional, if not specified Twingate will give a random name)<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>podAnnotations</b></td>
        <td>object</td>
        <td>
          Extra annotations to add to the Connector Deployment's pod template at `.spec.template.metadata.annotations`.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>podExtra</b></td>
        <td>object</td>
        <td>
          Extra pod configuration to be added to the Connector Deployment's pod template at `.spec.template.spec`<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>podLabels</b></td>
        <td>object</td>
        <td>
          Extra labels to add to the Connector Deployment's pod template at `.spec.template.metadata.labels`.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>remoteNetworkId</b></td>
        <td>string</td>
        <td>
          ID of the Twingate Remote Network this Connector belongs to. Overrides the operator-wide default (TWINGATE_REMOTE_NETWORK_ID). Immutable once set.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>sidecarContainers</b></td>
        <td>[]object</td>
        <td>
          SidecarContainers allows injecting additional containers to the Connector Pod.<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateConnector.spec.image
<sup><sup>[↩ Parent](#twingateconnectorspec)</sup></sup>



Image defines the image to use for the Connector.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>repository</b></td>
        <td>string</td>
        <td>
          Repository to use for the Connector.<br/>
          <br/>
            <i>Default</i>: twingate/connector<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>tag</b></td>
        <td>string</td>
        <td>
          Tag to use for the Connector.<br/>
          <br/>
            <i>Default</i>: 1<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateConnector.spec.imagePolicy
<sup><sup>[↩ Parent](#twingateconnectorspec)</sup></sup>



ImagePolicy defines the image to use for the Connector and a schedule to keep it up to date.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>provider</b></td>
        <td>enum</td>
        <td>
          Provider determines how the operator looks for a new connector version.
  * dockerhub: Check Twingate's official DockerHub repository (`twingate/connector`) for new tags.
  * google: Check Google Container Registry specified by the `repository` value for new tags.
<br/>
          <br/>
            <i>Enum</i>: dockerhub, google<br/>
            <i>Default</i>: dockerhub<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>allowPrerelease</b></td>
        <td>boolean</td>
        <td>
          Allow pre-release versions.<br/>
          <br/>
            <i>Default</i>: false<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>repository</b></td>
        <td>string</td>
        <td>
          Repository to use for pod's image.<br/>
          <br/>
            <i>Default</i>: twingate/connector<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>schedule</b></td>
        <td>string</td>
        <td>
          Cron schedule to check for new versions.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>version</b></td>
        <td>string</td>
        <td>
          Semver version specifier (ex: '^1.0.0'). Uses NPM spec: https://github.com/npm/node-semver#ranges<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>

## TwingateGateway
<sup><sup>[↩ Parent](#twingatecomv1beta )</sup></sup>






TwingateGateway represents a Gateway in Twingate.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
      <td><b>apiVersion</b></td>
      <td>string</td>
      <td>twingate.com/v1beta</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b>kind</b></td>
      <td>string</td>
      <td>TwingateGateway</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#objectmeta-v1-meta">metadata</a></b></td>
      <td>object</td>
      <td>Refer to the Kubernetes API documentation for the fields of the `metadata` field.</td>
      <td>true</td>
      </tr><tr>
        <td><b><a href="#twingategatewayspec">spec</a></b></td>
        <td>object</td>
        <td>
          TwingateGatewaySpec defines the desired state of TwingateGateway<br/>
          <br/>
            <i>Validations</i>:<li>(!has(oldSelf.remoteNetworkId) || self.remoteNetworkId == oldSelf.remoteNetworkId): remoteNetworkId is immutable once set</li><li>has(self.serviceRef) != has(self.address): exactly one of serviceRef or address must be set</li>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>status</b></td>
        <td>object</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateGateway.spec
<sup><sup>[↩ Parent](#twingategateway)</sup></sup>



TwingateGatewaySpec defines the desired state of TwingateGateway

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b><a href="#twingategatewayspecx509certificateauthorityref">x509CertificateAuthorityRef</a></b></td>
        <td>object</td>
        <td>
          Reference to the TwingateCertificateAuthority whose X509 CA signs this Gateway's TLS certificates.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b><a href="#twingategatewayspecaddress">address</a></b></td>
        <td>object</td>
        <td>
          Address Connectors dial to reach the Gateway, for when they reach it indirectly, e.g. through a proxy, ingress, or private endpoint. Mutually exclusive with serviceRef.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>id</b></td>
        <td>string</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>remoteNetworkId</b></td>
        <td>string</td>
        <td>
          ID of the Twingate Remote Network this Gateway belongs to. Overrides the operator-wide default (TWINGATE_REMOTE_NETWORK_ID). Immutable once set.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingategatewayspecserviceref">serviceRef</a></b></td>
        <td>object</td>
        <td>
          Reference to the Service fronting the Gateway. The operator resolves the host from the Service and combines it with port into status.address. Mutually exclusive with address.<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateGateway.spec.x509CertificateAuthorityRef
<sup><sup>[↩ Parent](#twingategatewayspec)</sup></sup>



Reference to the TwingateCertificateAuthority whose X509 CA signs this Gateway's TLS certificates.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the TwingateCertificateAuthority object.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>namespace</b></td>
        <td>string</td>
        <td>
          Namespace of the TwingateCertificateAuthority object. Defaults to the TwingateGateway's own namespace when omitted.<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateGateway.spec.address
<sup><sup>[↩ Parent](#twingategatewayspec)</sup></sup>



Address Connectors dial to reach the Gateway, for when they reach it indirectly, e.g. through a proxy, ingress, or private endpoint. Mutually exclusive with serviceRef.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>host</b></td>
        <td>string</td>
        <td>
          DNS name or IPv4 address of the Gateway.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>port</b></td>
        <td>integer</td>
        <td>
          Port the Gateway is reachable on.<br/>
          <br/>
            <i>Minimum</i>: 1<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>true</td>
      </tr></tbody>
</table>


### TwingateGateway.spec.serviceRef
<sup><sup>[↩ Parent](#twingategatewayspec)</sup></sup>



Reference to the Service fronting the Gateway. The operator resolves the host from the Service and combines it with port into status.address. Mutually exclusive with address.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the Service object.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>port</b></td>
        <td>integer</td>
        <td>
          Port the Gateway is reachable on.<br/>
          <br/>
            <i>Minimum</i>: 1<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>namespace</b></td>
        <td>string</td>
        <td>
          Namespace of the Service object. Defaults to the TwingateGateway's own namespace when omitted.<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>

## TwingateGroup
<sup><sup>[↩ Parent](#twingatecomv1beta )</sup></sup>






TwingateGroup represents a Group in Twingate.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
      <td><b>apiVersion</b></td>
      <td>string</td>
      <td>twingate.com/v1beta</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b>kind</b></td>
      <td>string</td>
      <td>TwingateGroup</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#objectmeta-v1-meta">metadata</a></b></td>
      <td>object</td>
      <td>Refer to the Kubernetes API documentation for the fields of the `metadata` field.</td>
      <td>true</td>
      </tr><tr>
        <td><b><a href="#twingategroupspec">spec</a></b></td>
        <td>object</td>
        <td>
          TwingateGroupSpec defines the desired state of TwingateGroup<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>status</b></td>
        <td>object</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateGroup.spec
<sup><sup>[↩ Parent](#twingategroup)</sup></sup>



TwingateGroupSpec defines the desired state of TwingateGroup

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the group.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>id</b></td>
        <td>string</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>

## TwingateResourceAccess
<sup><sup>[↩ Parent](#twingatecomv1beta )</sup></sup>






TwingateResourceAccess represents a resource access policy in Twingate. It allows to configure an access between a Resource and a Principal which is either a Group or a ServiceAccount.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
      <td><b>apiVersion</b></td>
      <td>string</td>
      <td>twingate.com/v1beta</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b>kind</b></td>
      <td>string</td>
      <td>TwingateResourceAccess</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#objectmeta-v1-meta">metadata</a></b></td>
      <td>object</td>
      <td>Refer to the Kubernetes API documentation for the fields of the `metadata` field.</td>
      <td>true</td>
      </tr><tr>
        <td><b><a href="#twingateresourceaccessspec">spec</a></b></td>
        <td>object</td>
        <td>
          TwingateResourceAccessSpec defines the desired state of TwingateResourceAccess<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>status</b></td>
        <td>object</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResourceAccess.spec
<sup><sup>[↩ Parent](#twingateresourceaccess)</sup></sup>



TwingateResourceAccessSpec defines the desired state of TwingateResourceAccess

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b><a href="#twingateresourceaccessspecaccesspolicy">accessPolicy</a></b></td>
        <td>object</td>
        <td>
          Access policy applied to this access edge. Omitting the field or setting it to null clears any existing policy. Must be null when the principal is a ServiceAccount.<br/>
          <br/>
            <i>Validations</i>:<li>self.mode != 'AUTO_LOCK' || has(self.durationSeconds): durationSeconds is required when mode is AUTO_LOCK</li><li>self.mode != 'MANUAL' || !has(self.durationSeconds): durationSeconds must not be set when mode is MANUAL</li>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>approvalMode</b></td>
        <td>enum</td>
        <td>
          Approval mode for the access edge. Omitting the field or setting it to null clears any existing value. Must be null when the principal is a ServiceAccount.<br/>
          <br/>
            <i>Enum</i>: MANUAL, AUTOMATIC<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>expiresAt</b></td>
        <td>string</td>
        <td>
          RFC3339 datetime when this access expires. Omitting the field or setting it to null clears any existing expiration. Must be null when the principal is a ServiceAccount.<br/>
          <br/>
            <i>Format</i>: date-time<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourceaccessspecgroupref">groupRef</a></b></td>
        <td>object</td>
        <td>
          groupRef specifies the TwingateGroup kubernetes object reference to provide access to.<br/>
          <br/>
            <i>Validations</i>:<li>self == oldSelf: groupRef is immutable.</li>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourceaccessspecprincipalexternalref">principalExternalRef</a></b></td>
        <td>object</td>
        <td>
          principalExternalRef allows referencing a Principal (Group/ServiceAccount) by name.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>principalId</b></td>
        <td>string</td>
        <td>
          principalId is the ID of the principal (Group/ServiceAccount) to provide access to the resource.<br/>
          <br/>
            <i>Validations</i>:<li>self == oldSelf: principalId is immutable</li>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourceaccessspecresourceref">resourceRef</a></b></td>
        <td>object</td>
        <td>
          resourceRef specifies the TwingateResource reference to provide access to.<br/>
          <br/>
            <i>Validations</i>:<li>self == oldSelf: resourceRef is immutable.</li>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>securityPolicyId</b></td>
        <td>string</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResourceAccess.spec.accessPolicy
<sup><sup>[↩ Parent](#twingateresourceaccessspec)</sup></sup>



Access policy applied to this access edge. Omitting the field or setting it to null clears any existing policy. Must be null when the principal is a ServiceAccount.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>mode</b></td>
        <td>enum</td>
        <td>
          Access mode.<br/>
          <br/>
            <i>Enum</i>: MANUAL, AUTO_LOCK, ACCESS_REQUEST<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>durationSeconds</b></td>
        <td>integer</td>
        <td>
          Duration of the access policy in seconds. Used with AUTO_LOCK and ACCESS_REQUEST mode.<br/>
          <br/>
            <i>Minimum</i>: 3600<br/>
            <i>Maximum</i>: 3.1536e+07<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResourceAccess.spec.groupRef
<sup><sup>[↩ Parent](#twingateresourceaccessspec)</sup></sup>



groupRef specifies the TwingateGroup kubernetes object reference to provide access to.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the TwingateGroup object.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>namespace</b></td>
        <td>string</td>
        <td>
          Namespace of the TwingateGroup object. Defaults to the TwingateResourceAccess's own namespace when omitted.<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResourceAccess.spec.principalExternalRef
<sup><sup>[↩ Parent](#twingateresourceaccessspec)</sup></sup>



principalExternalRef allows referencing a Principal (Group/ServiceAccount) by name.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the external reference to match. (Note: name uniqueness is not enforce, if 2 entities match the same name, the first will be used)<br/>
          <br/>
            <i>Validations</i>:<li>self == oldSelf: principalExternalRef.name is immutable</li>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>type</b></td>
        <td>enum</td>
        <td>
          Type of the external reference.<br/>
          <br/>
            <i>Validations</i>:<li>self == oldSelf: principalExternalRef.type is immutable</li>
            <i>Enum</i>: group, serviceAccount<br/>
        </td>
        <td>true</td>
      </tr></tbody>
</table>


### TwingateResourceAccess.spec.resourceRef
<sup><sup>[↩ Parent](#twingateresourceaccessspec)</sup></sup>



resourceRef specifies the TwingateResource reference to provide access to.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the resource.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>namespace</b></td>
        <td>string</td>
        <td>
          Namespace of the TwingateResource object. Defaults to the TwingateResourceAccess's own namespace when omitted.<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>

## TwingateResource
<sup><sup>[↩ Parent](#twingatecomv1beta )</sup></sup>






TwingateResource represents a resource in Twingate.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
      <td><b>apiVersion</b></td>
      <td>string</td>
      <td>twingate.com/v1beta</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b>kind</b></td>
      <td>string</td>
      <td>TwingateResource</td>
      <td>true</td>
      </tr>
      <tr>
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/#objectmeta-v1-meta">metadata</a></b></td>
      <td>object</td>
      <td>Refer to the Kubernetes API documentation for the fields of the `metadata` field.</td>
      <td>true</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespec">spec</a></b></td>
        <td>object</td>
        <td>
          TwingateResourceSpec defines the desired state of TwingateResource<br/>
          <br/>
            <i>Validations</i>:<li>(self.isBrowserShortcutEnabled && !(self.address.contains('*') || self.address.contains('?'))) || (self.isBrowserShortcutEnabled == false): if isBrowserShortcutEnabled is set to true, then address can't be wildcard</li><li>(self.type == "Network" && !has(self.gatewayRef)) || ((self.type == "Kubernetes" || self.type == "WebApp") && has(self.gatewayRef)): Kubernetes and WebApp Resources require gatewayRef; Network Resources do not allow it</li><li>(self.type == "WebApp" && has(self.downstream) && has(self.upstream)) || (self.type != "WebApp" && !has(self.downstream) && !has(self.upstream)): WebApp Resource requires downstream and upstream; other Resource types allow neither</li><li>!has(self.requestHeaderRewrites) || self.type == "WebApp": requestHeaderRewrites can only be set for WebApp Resources</li><li>!has(self.protocols) || self.type == "Network": protocols can only be set for Network Resources</li><li>(self.isBrowserShortcutEnabled && self.type == "Network") || (self.isBrowserShortcutEnabled == false): isBrowserShortcutEnabled can only be set to true for Network Resources</li><li>(!has(oldSelf.remoteNetworkId) || self.remoteNetworkId == oldSelf.remoteNetworkId): remoteNetworkId is immutable once set</li>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>status</b></td>
        <td>object</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec
<sup><sup>[↩ Parent](#twingateresource)</sup></sup>



TwingateResourceSpec defines the desired state of TwingateResource

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>address</b></td>
        <td>string</td>
        <td>
          Address of the resource.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the resource.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>alias</b></td>
        <td>string</td>
        <td>
          Alias of the resource.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecdownstream">downstream</a></b></td>
        <td>object</td>
        <td>
          Downstream (client-facing) configuration for a WebApp Resource.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecgatewayref">gatewayRef</a></b></td>
        <td>object</td>
        <td>
          Reference to the TwingateGateway this Kubernetes or WebApp Resource is served by.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>id</b></td>
        <td>string</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>isBrowserShortcutEnabled</b></td>
        <td>boolean</td>
        <td>
          isBrowserShortcutEnabled specifies whether the resource will display a browser shortcut in the Twingate client.<br/>
          <br/>
            <i>Default</i>: false<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>isVisible</b></td>
        <td>boolean</td>
        <td>
          isVisible specifies whether the resource will display in the main resources list in the Twingate client.<br/>
          <br/>
            <i>Default</i>: true<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecprotocols">protocols</a></b></td>
        <td>object</td>
        <td>
          protocols specifies the resource's protocol policies. Only allowed for Network Resources.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>remoteNetworkId</b></td>
        <td>string</td>
        <td>
          ID of the Twingate Remote Network this Resource belongs to. Overrides the operator-wide default (TWINGATE_REMOTE_NETWORK_ID). Immutable once set.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecrequestheaderrewritesindex">requestHeaderRewrites</a></b></td>
        <td>[]object</td>
        <td>
          HTTP headers to rewrite on requests to the upstream of a WebApp Resource.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>securityPolicyId</b></td>
        <td>string</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>syncLabels</b></td>
        <td>boolean</td>
        <td>
          syncLabels specifies whether the resource should sync the metadata labels as resource tags in the Twingate client.<br/>
          <br/>
            <i>Default</i>: true<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>type</b></td>
        <td>enum</td>
        <td>
          The resource type<br/>
          <br/>
            <i>Validations</i>:<li>self == oldSelf: Resource type is immutable</li>
            <i>Enum</i>: Network, Kubernetes, WebApp<br/>
            <i>Default</i>: Network<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecupstream">upstream</a></b></td>
        <td>object</td>
        <td>
          Upstream (target) configuration for a WebApp Resource.<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.downstream
<sup><sup>[↩ Parent](#twingateresourcespec)</sup></sup>



Downstream (client-facing) configuration for a WebApp Resource.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>port</b></td>
        <td>integer</td>
        <td>
          The downstream port.<br/>
          <br/>
            <i>Minimum</i>: 1<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>tlsMode</b></td>
        <td>enum</td>
        <td>
          TLS mode for the downstream (client-facing) connection.<br/>
          <br/>
            <i>Enum</i>: TLS13, NONE<br/>
            <i>Default</i>: NONE<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.gatewayRef
<sup><sup>[↩ Parent](#twingateresourcespec)</sup></sup>



Reference to the TwingateGateway this Kubernetes or WebApp Resource is served by.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          Name of the TwingateGateway object.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>namespace</b></td>
        <td>string</td>
        <td>
          Namespace of the TwingateGateway object. Defaults to the TwingateResource's own namespace when omitted.<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.protocols
<sup><sup>[↩ Parent](#twingateresourcespec)</sup></sup>



protocols specifies the resource's protocol policies. Only allowed for Network Resources.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>allowIcmp</b></td>
        <td>boolean</td>
        <td>
          allowIcmp specifies whether the resource will allow ICMP traffic.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecprotocolstcp">tcp</a></b></td>
        <td>object</td>
        <td>
          tcp specifies the resource's TCP protocol policy.<br/>
          <br/>
            <i>Validations</i>:<li>(self.policy == "ALLOW_ALL" && size(self.ports) == 0) || (self.policy == "RESTRICTED"): Can't specify port ranges for ALLOW_ALL policy.</li>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecprotocolsudp">udp</a></b></td>
        <td>object</td>
        <td>
          udp specifies the resource's UDP protocol policy.<br/>
          <br/>
            <i>Validations</i>:<li>(self.policy == "ALLOW_ALL" && size(self.ports) == 0) || (self.policy == "RESTRICTED"): Can't specify port ranges for ALLOW_ALL policy.</li>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.protocols.tcp
<sup><sup>[↩ Parent](#twingateresourcespecprotocols)</sup></sup>



tcp specifies the resource's TCP protocol policy.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>policy</b></td>
        <td>enum</td>
        <td>
          <br/>
          <br/>
            <i>Enum</i>: ALLOW_ALL, RESTRICTED<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecprotocolstcpportsindex">ports</a></b></td>
        <td>[]object</td>
        <td>
          <br/>
          <br/>
            <i>Default</i>: []<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.protocols.tcp.ports[index]
<sup><sup>[↩ Parent](#twingateresourcespecprotocolstcp)</sup></sup>





<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>end</b></td>
        <td>integer</td>
        <td>
          <br/>
          <br/>
            <i>Minimum</i>: 1<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>start</b></td>
        <td>integer</td>
        <td>
          <br/>
          <br/>
            <i>Minimum</i>: 1<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.protocols.udp
<sup><sup>[↩ Parent](#twingateresourcespecprotocols)</sup></sup>



udp specifies the resource's UDP protocol policy.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>policy</b></td>
        <td>enum</td>
        <td>
          <br/>
          <br/>
            <i>Enum</i>: ALLOW_ALL, RESTRICTED<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecprotocolsudpportsindex">ports</a></b></td>
        <td>[]object</td>
        <td>
          <br/>
          <br/>
            <i>Default</i>: []<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.protocols.udp.ports[index]
<sup><sup>[↩ Parent](#twingateresourcespecprotocolsudp)</sup></sup>





<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>end</b></td>
        <td>integer</td>
        <td>
          <br/>
          <br/>
            <i>Minimum</i>: 1<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>start</b></td>
        <td>integer</td>
        <td>
          <br/>
          <br/>
            <i>Minimum</i>: 1<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.requestHeaderRewrites[index]
<sup><sup>[↩ Parent](#twingateresourcespec)</sup></sup>





<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>name</b></td>
        <td>string</td>
        <td>
          The header name.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>value</b></td>
        <td>string</td>
        <td>
          The header value.<br/>
        </td>
        <td>true</td>
      </tr></tbody>
</table>


### TwingateResource.spec.upstream
<sup><sup>[↩ Parent](#twingateresourcespec)</sup></sup>



Upstream (target) configuration for a WebApp Resource.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
            <th>Required</th>
        </tr>
    </thead>
    <tbody><tr>
        <td><b>port</b></td>
        <td>integer</td>
        <td>
          The upstream port.<br/>
          <br/>
            <i>Minimum</i>: 1<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>tlsMode</b></td>
        <td>enum</td>
        <td>
          TLS mode for the upstream (target) connection.<br/>
          <br/>
            <i>Enum</i>: VERIFY_FULL, VERIFY_CA, INSECURE, NONE<br/>
            <i>Default</i>: NONE<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>
