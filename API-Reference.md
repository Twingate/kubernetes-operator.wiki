# API Reference

Packages:

- [twingate.com/v1beta](#twingatecomv1beta)

# twingate.com/v1beta

Resource Types:

- [TwingateConnector](#twingateconnector)

- [TwingateGroup](#twingategroup)

- [TwingateResourceAccess](#twingateresourceaccess)

- [TwingateResource](#twingateresource)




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
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#objectmeta-v1-meta">metadata</a></b></td>
      <td>object</td>
      <td>Refer to the Kubernetes API documentation for the fields of the `metadata` field.</td>
      <td>true</td>
      </tr><tr>
        <td><b><a href="#twingateconnectorspec">spec</a></b></td>
        <td>object</td>
        <td>
          TwingateConnectorSpec defines the desired state of TwingateConnector<br/>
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
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#objectmeta-v1-meta">metadata</a></b></td>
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
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#objectmeta-v1-meta">metadata</a></b></td>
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
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourceaccessspecresourceref">resourceRef</a></b></td>
        <td>object</td>
        <td>
          resourceRef specifies the TwingateResource reference to provide access to.<br/>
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
          Namespace of TwingateGroup object.<br/>
          <br/>
            <i>Default</i>: default<br/>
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
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>type</b></td>
        <td>enum</td>
        <td>
          Type of the external reference.<br/>
          <br/>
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
          Namespace of the resource.<br/>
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
      <td><b><a href="https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.20/#objectmeta-v1-meta">metadata</a></b></td>
      <td>object</td>
      <td>Refer to the Kubernetes API documentation for the fields of the `metadata` field.</td>
      <td>true</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespec">spec</a></b></td>
        <td>object</td>
        <td>
          TwingateResourceSpec defines the desired state of TwingateResource<br/>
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
          protocols specifies the resource's protocol policies.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecproxy">proxy</a></b></td>
        <td>object</td>
        <td>
          <br/>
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
            <i>Enum</i>: Network, Kubernetes<br/>
            <i>Default</i>: Network<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.protocols
<sup><sup>[↩ Parent](#twingateresourcespec)</sup></sup>



protocols specifies the resource's protocol policies.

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
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecprotocolsudp">udp</a></b></td>
        <td>object</td>
        <td>
          udp specifies the resource's UDP protocol policy.<br/>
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


### TwingateResource.spec.proxy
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
        <td><b>address</b></td>
        <td>string</td>
        <td>
          Address of the proxy.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>certificateAuthorityCert</b></td>
        <td>string</td>
        <td>
          Base64-encoded certificate of the Certificate Authority issuing the proxy's TLS certificate.<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecproxycertificateauthoritycertsecretref">certificateAuthorityCertSecretRef</a></b></td>
        <td>object</td>
        <td>
          <br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.proxy.certificateAuthorityCertSecretRef
<sup><sup>[↩ Parent](#twingateresourcespecproxy)</sup></sup>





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
          Name of the Secret object containing the certificate of the Certificate Authority issuing the proxy's TLS certificate.<br/>
        </td>
        <td>true</td>
      </tr><tr>
        <td><b>namespace</b></td>
        <td>string</td>
        <td>
          Namespace of the Secret object.<br/>
          <br/>
            <i>Default</i>: default<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>