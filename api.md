# API Reference

Packages:

- [twingate.com/v1beta](#twingatecomv1beta)

# twingate.com/v1beta

Resource Types:

- [TwingateResourceAccess](#twingateresourceaccess)

- [TwingateResource](#twingateresource)




## TwingateResourceAccess
<sup><sup>[↩ Parent](#twingatecomv1beta )</sup></sup>






TwingateResourceAccess represents a resource access policy in Twingate.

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
          <br/>
            <i>Validations</i>:<li>self.principalId == oldSelf.principalId: principalId is immutable</li>
        </td>
        <td>false</td>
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
        <td><b>principalId</b></td>
        <td>string</td>
        <td>
          principalId is the ID of the principal to provide access to the resource.<br/>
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
            <i>Validations</i>:<li>(self.isBrowserShortcutEnabled && !(self.address.contains('*') || self.address.contains('?'))) || (self.isBrowserShortcutEnabled == false): if isBrowserShortcutEnabled is set to true, then address can't be wildcard</li>
        </td>
        <td>false</td>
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
        <td><b>securityPolicyId</b></td>
        <td>string</td>
        <td>
          <br/>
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
          <br/>
          <br/>
            <i>Validations</i>:<li>(self.policy == "ALLOW_ALL" && size(self.ports) == 0) || (self.policy == "RESTRICTED" && size(self.ports) > 0): Can't specify port ranges for ALLOW_ALL policy, and must specify port ranges for RESTRICTED policy</li>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b><a href="#twingateresourcespecprotocolsudp">udp</a></b></td>
        <td>object</td>
        <td>
          <br/>
          <br/>
            <i>Validations</i>:<li>(self.policy == "ALLOW_ALL" && size(self.ports) == 0) || (self.policy == "RESTRICTED" && size(self.ports) > 0): Can't specify port ranges for ALLOW_ALL policy, and must specify port ranges for RESTRICTED policy</li>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.protocols.tcp
<sup><sup>[↩ Parent](#twingateresourcespecprotocols)</sup></sup>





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
            <i>Minimum</i>: 0<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>start</b></td>
        <td>integer</td>
        <td>
          <br/>
          <br/>
            <i>Minimum</i>: 0<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>


### TwingateResource.spec.protocols.udp
<sup><sup>[↩ Parent](#twingateresourcespecprotocols)</sup></sup>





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
            <i>Minimum</i>: 0<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>false</td>
      </tr><tr>
        <td><b>start</b></td>
        <td>integer</td>
        <td>
          <br/>
          <br/>
            <i>Minimum</i>: 0<br/>
            <i>Maximum</i>: 65535<br/>
        </td>
        <td>false</td>
      </tr></tbody>
</table>
