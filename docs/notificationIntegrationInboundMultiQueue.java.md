# `notificationIntegrationInboundMultiQueue` Submodule <a name="`notificationIntegrationInboundMultiQueue` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationInboundMultiQueue <a name="NotificationIntegrationInboundMultiQueue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue"></a>

- *Implements:* software.constructs.IConstruct, software.constructs.IDependable, io.cdktn.cdktn.ITerraformResource, io.cdktn.cdktn.ITerraformDependable, io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue | snowflake_notification_integration_inbound_multi_queue}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueue;

NotificationIntegrationInboundMultiQueue.Builder.create(Construct scope, java.lang.String id)
//  .connection(SSHProvisionerConnection|WinrmProvisionerConnection)
//  .count(java.lang.Number|TerraformCount)
//  .dependsOn(java.util.List<ITerraformDependable>)
//  .forEach(ITerraformIterator)
//  .lifecycle(TerraformResourceLifecycle)
//  .provider(TerraformProvider)
//  .provisioners(java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner>)
    .active(java.lang.String)
    .enabled(java.lang.Boolean|IResolvable)
    .name(java.lang.String)
    .queues(IResolvable|java.util.List<NotificationIntegrationInboundMultiQueueQueues>)
//  .comment(java.lang.String)
//  .id(java.lang.String)
//  .timeouts(NotificationIntegrationInboundMultiQueueTimeouts)
    .build();
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.scope">scope</a></code> | <code>software.constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id">id</a></code> | <code>java.lang.String</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.connection">connection</a></code> | <code>io.cdktn.cdktn.SSHProvisionerConnection\|io.cdktn.cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.count">count</a></code> | <code>java.lang.Number\|io.cdktn.cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.dependsOn">dependsOn</a></code> | <code>java.util.List<io.cdktn.cdktn.ITerraformDependable></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.forEach">forEach</a></code> | <code>io.cdktn.cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>io.cdktn.cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.provider">provider</a></code> | <code>io.cdktn.cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.provisioners">provisioners</a></code> | <code>java.util.List<io.cdktn.cdktn.FileProvisioner\|io.cdktn.cdktn.LocalExecProvisioner\|io.cdktn.cdktn.RemoteExecProvisioner></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.active">active</a></code> | <code>java.lang.String</code> | Specifies the name of the queue that is active in the current account. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.enabled">enabled</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.name">name</a></code> | <code>java.lang.String</code> | Specifies the identifier for the notification integration inbound multi queue; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.queues">queues</a></code> | <code>io.cdktn.cdktn.IResolvable\|java.util.List<<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>></code> | queues block. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.comment">comment</a></code> | <code>java.lang.String</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id">id</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#id \| NotificationIntegrationInboundMultiQueue#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | timeouts block. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.scope"></a>

- *Type:* software.constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id"></a>

- *Type:* java.lang.String

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.connection"></a>

- *Type:* io.cdktn.cdktn.SSHProvisionerConnection|io.cdktn.cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.count"></a>

- *Type:* java.lang.Number|io.cdktn.cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.dependsOn"></a>

- *Type:* java.util.List<io.cdktn.cdktn.ITerraformDependable>

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.forEach"></a>

- *Type:* io.cdktn.cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.lifecycle"></a>

- *Type:* io.cdktn.cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.provider"></a>

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.provisioners"></a>

- *Type:* java.util.List<io.cdktn.cdktn.FileProvisioner|io.cdktn.cdktn.LocalExecProvisioner|io.cdktn.cdktn.RemoteExecProvisioner>

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.active"></a>

- *Type:* java.lang.String

Specifies the name of the queue that is active in the current account.

It has to match the name of one of the `queues`, including the case. Changing it rebinds every auto-ingest pipe that uses the integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#active | NotificationIntegrationInboundMultiQueue#active}

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.enabled"></a>

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#enabled | NotificationIntegrationInboundMultiQueue#enabled}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.name"></a>

- *Type:* java.lang.String

Specifies the identifier for the notification integration inbound multi queue;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#name | NotificationIntegrationInboundMultiQueue#name}

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.queues"></a>

- *Type:* io.cdktn.cdktn.IResolvable|java.util.List<<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>>

queues block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#queues | NotificationIntegrationInboundMultiQueue#queues}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.comment"></a>

- *Type:* java.lang.String

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#comment | NotificationIntegrationInboundMultiQueue#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id"></a>

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#id | NotificationIntegrationInboundMultiQueue#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.timeouts"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#timeouts | NotificationIntegrationInboundMultiQueue#timeouts}

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toHclTerraform">toHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addDependsOn">addDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addMoveTarget">addMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.hasResourceMove">hasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom">importFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.instanceFqn">instanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveFromId">moveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo">moveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveToId">moveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putQueues">putQueues</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts">putTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetComment">resetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetId">resetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetTimeouts">resetTimeouts</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toString"></a>

```java
public java.lang.String toString()
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.with"></a>

```java
public IConstruct with(IMixin... mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.with.parameter.mixins"></a>

- *Type:* software.constructs.IMixin...

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride"></a>

```java
public void addOverride(java.lang.String path, java.lang.Object value)
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride.parameter.path"></a>

- *Type:* java.lang.String

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride.parameter.value"></a>

- *Type:* java.lang.Object

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.overrideLogicalId"></a>

```java
public void overrideLogicalId(java.lang.String newLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* java.lang.String

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetOverrideLogicalId"></a>

```java
public void resetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toHclTerraform"></a>

```java
public java.lang.Object toHclTerraform()
```

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toMetadata"></a>

```java
public java.lang.Object toMetadata()
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toTerraform"></a>

```java
public java.lang.Object toTerraform()
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addDependsOn"></a>

```java
public void addDependsOn(ITerraformDependable dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addDependsOn.parameter.dependency"></a>

- *Type:* io.cdktn.cdktn.ITerraformDependable

---

##### `addMoveTarget` <a name="addMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addMoveTarget"></a>

```java
public void addMoveTarget(java.lang.String moveTarget)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addMoveTarget.parameter.moveTarget"></a>

- *Type:* java.lang.String

The string move target that will correspond to this resource.

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `hasResourceMove` <a name="hasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.hasResourceMove"></a>

```java
public TerraformResourceMoveByTarget|TerraformResourceMoveById hasResourceMove()
```

##### `importFrom` <a name="importFrom" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom"></a>

```java
public void importFrom(java.lang.String id)
public void importFrom(java.lang.String id, TerraformProvider provider)
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom.parameter.id"></a>

- *Type:* java.lang.String

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom.parameter.provider"></a>

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.instanceFqn"></a>

```java
public java.lang.String instanceFqn(java.lang.String|java.lang.Number key)
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.instanceFqn.parameter.key"></a>

- *Type:* java.lang.String|java.lang.Number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `moveFromId` <a name="moveFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveFromId"></a>

```java
public void moveFromId(java.lang.String id)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveFromId.parameter.id"></a>

- *Type:* java.lang.String

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `moveTo` <a name="moveTo" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo"></a>

```java
public void moveTo(java.lang.String moveTarget)
public void moveTo(java.lang.String moveTarget, java.lang.String|java.lang.Number index)
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo.parameter.moveTarget"></a>

- *Type:* java.lang.String

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo.parameter.index"></a>

- *Type:* java.lang.String|java.lang.Number

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `moveToId` <a name="moveToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveToId"></a>

```java
public void moveToId(java.lang.String id)
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveToId.parameter.id"></a>

- *Type:* java.lang.String

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `putQueues` <a name="putQueues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putQueues"></a>

```java
public void putQueues(IResolvable|java.util.List<NotificationIntegrationInboundMultiQueueQueues> value)
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putQueues.parameter.value"></a>

- *Type:* io.cdktn.cdktn.IResolvable|java.util.List<<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>>

---

##### `putTimeouts` <a name="putTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts"></a>

```java
public void putTimeouts(NotificationIntegrationInboundMultiQueueTimeouts value)
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

---

##### `resetComment` <a name="resetComment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetComment"></a>

```java
public void resetComment()
```

##### `resetId` <a name="resetId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetId"></a>

```java
public void resetId()
```

##### `resetTimeouts` <a name="resetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetTimeouts"></a>

```java
public void resetTimeouts()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource">isTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a NotificationIntegrationInboundMultiQueue resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueue;

NotificationIntegrationInboundMultiQueue.isConstruct(java.lang.Object x)
```

Checks if `x` is a construct.

Use this method instead of `instanceof` to properly detect `Construct`
instances, even when the construct library is symlinked.

Explanation: in JavaScript, multiple copies of the `constructs` library on
disk are seen as independent, completely different libraries. As a
consequence, the class `Construct` in each copy of the `constructs` library
is seen as a different class, and an instance of one class will not test as
`instanceof` the other class. `npm install` will not create installations
like this, but users may manually symlink construct libraries together or
use a monorepo tool: in those cases, multiple copies of the `constructs`
library can be accidentally installed, and `instanceof` will behave
unpredictably. It is safest to avoid using `instanceof`, and using
this type-testing method instead.

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct.parameter.x"></a>

- *Type:* java.lang.Object

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueue;

NotificationIntegrationInboundMultiQueue.isTerraformElement(java.lang.Object x)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement.parameter.x"></a>

- *Type:* java.lang.Object

---

##### `isTerraformResource` <a name="isTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueue;

NotificationIntegrationInboundMultiQueue.isTerraformResource(java.lang.Object x)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource.parameter.x"></a>

- *Type:* java.lang.Object

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueue;

NotificationIntegrationInboundMultiQueue.generateConfigForImport(Construct scope, java.lang.String importToId, java.lang.String importFromId),NotificationIntegrationInboundMultiQueue.generateConfigForImport(Construct scope, java.lang.String importToId, java.lang.String importFromId, TerraformProvider provider)
```

Generates CDKTN code for importing a NotificationIntegrationInboundMultiQueue resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.scope"></a>

- *Type:* software.constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.importToId"></a>

- *Type:* java.lang.String

The construct id used in the generated config for the NotificationIntegrationInboundMultiQueue to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.importFromId"></a>

- *Type:* java.lang.String

The id of the existing NotificationIntegrationInboundMultiQueue that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.provider"></a>

- *Type:* io.cdktn.cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationInboundMultiQueue to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.node">node</a></code> | <code>software.constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.cdktfStack">cdktfStack</a></code> | <code>io.cdktn.cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>java.util.Map<java.lang.String, java.lang.Object></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformResourceType">terraformResourceType</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>io.cdktn.cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.connection">connection</a></code> | <code>io.cdktn.cdktn.SSHProvisionerConnection\|io.cdktn.cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.count">count</a></code> | <code>java.lang.Number\|io.cdktn.cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.dependsOn">dependsOn</a></code> | <code>java.util.List<java.lang.String></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.forEach">forEach</a></code> | <code>io.cdktn.cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.lifecycle">lifecycle</a></code> | <code>io.cdktn.cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provider">provider</a></code> | <code>io.cdktn.cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provisioners">provisioners</a></code> | <code>java.util.List<io.cdktn.cdktn.FileProvisioner\|io.cdktn.cdktn.LocalExecProvisioner\|io.cdktn.cdktn.RemoteExecProvisioner></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.describeOutput">describeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList">NotificationIntegrationInboundMultiQueueDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.direction">direction</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fullyQualifiedName">fullyQualifiedName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queues">queues</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList">NotificationIntegrationInboundMultiQueueQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.showOutput">showOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList">NotificationIntegrationInboundMultiQueueShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference">NotificationIntegrationInboundMultiQueueTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.activeInput">activeInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.commentInput">commentInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabledInput">enabledInput</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.idInput">idInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.nameInput">nameInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queuesInput">queuesInput</a></code> | <code>io.cdktn.cdktn.IResolvable\|java.util.List<<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeoutsInput">timeoutsInput</a></code> | <code>io.cdktn.cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.active">active</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.comment">comment</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabled">enabled</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.id">id</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.name">name</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.node"></a>

```java
public Node getNode();
```

- *Type:* software.constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.cdktfStack"></a>

```java
public TerraformStack getCdktfStack();
```

- *Type:* io.cdktn.cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.friendlyUniqueId"></a>

```java
public java.lang.String getFriendlyUniqueId();
```

- *Type:* java.lang.String

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformMetaArguments"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getTerraformMetaArguments();
```

- *Type:* java.util.Map<java.lang.String, java.lang.Object>

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformResourceType"></a>

```java
public java.lang.String getTerraformResourceType();
```

- *Type:* java.lang.String

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformGeneratorMetadata"></a>

```java
public TerraformProviderGeneratorMetadata getTerraformGeneratorMetadata();
```

- *Type:* io.cdktn.cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.connection"></a>

```java
public SSHProvisionerConnection|WinrmProvisionerConnection getConnection();
```

- *Type:* io.cdktn.cdktn.SSHProvisionerConnection|io.cdktn.cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.count"></a>

```java
public java.lang.Number|TerraformCount getCount();
```

- *Type:* java.lang.Number|io.cdktn.cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.dependsOn"></a>

```java
public java.util.List<java.lang.String> getDependsOn();
```

- *Type:* java.util.List<java.lang.String>

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.forEach"></a>

```java
public ITerraformIterator getForEach();
```

- *Type:* io.cdktn.cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.lifecycle"></a>

```java
public TerraformResourceLifecycle getLifecycle();
```

- *Type:* io.cdktn.cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provider"></a>

```java
public TerraformProvider getProvider();
```

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provisioners"></a>

```java
public java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner> getProvisioners();
```

- *Type:* java.util.List<io.cdktn.cdktn.FileProvisioner|io.cdktn.cdktn.LocalExecProvisioner|io.cdktn.cdktn.RemoteExecProvisioner>

---

##### `describeOutput`<sup>Required</sup> <a name="describeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.describeOutput"></a>

```java
public NotificationIntegrationInboundMultiQueueDescribeOutputList getDescribeOutput();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList">NotificationIntegrationInboundMultiQueueDescribeOutputList</a>

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.direction"></a>

```java
public java.lang.String getDirection();
```

- *Type:* java.lang.String

---

##### `fullyQualifiedName`<sup>Required</sup> <a name="fullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fullyQualifiedName"></a>

```java
public java.lang.String getFullyQualifiedName();
```

- *Type:* java.lang.String

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queues"></a>

```java
public NotificationIntegrationInboundMultiQueueQueuesList getQueues();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList">NotificationIntegrationInboundMultiQueueQueuesList</a>

---

##### `showOutput`<sup>Required</sup> <a name="showOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.showOutput"></a>

```java
public NotificationIntegrationInboundMultiQueueShowOutputList getShowOutput();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList">NotificationIntegrationInboundMultiQueueShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeouts"></a>

```java
public NotificationIntegrationInboundMultiQueueTimeoutsOutputReference getTimeouts();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference">NotificationIntegrationInboundMultiQueueTimeoutsOutputReference</a>

---

##### `activeInput`<sup>Optional</sup> <a name="activeInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.activeInput"></a>

```java
public java.lang.String getActiveInput();
```

- *Type:* java.lang.String

---

##### `commentInput`<sup>Optional</sup> <a name="commentInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.commentInput"></a>

```java
public java.lang.String getCommentInput();
```

- *Type:* java.lang.String

---

##### `enabledInput`<sup>Optional</sup> <a name="enabledInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabledInput"></a>

```java
public java.lang.Boolean|IResolvable getEnabledInput();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `idInput`<sup>Optional</sup> <a name="idInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.idInput"></a>

```java
public java.lang.String getIdInput();
```

- *Type:* java.lang.String

---

##### `nameInput`<sup>Optional</sup> <a name="nameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.nameInput"></a>

```java
public java.lang.String getNameInput();
```

- *Type:* java.lang.String

---

##### `queuesInput`<sup>Optional</sup> <a name="queuesInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queuesInput"></a>

```java
public IResolvable|java.util.List<NotificationIntegrationInboundMultiQueueQueues> getQueuesInput();
```

- *Type:* io.cdktn.cdktn.IResolvable|java.util.List<<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>>

---

##### `timeoutsInput`<sup>Optional</sup> <a name="timeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeoutsInput"></a>

```java
public IResolvable|NotificationIntegrationInboundMultiQueueTimeouts getTimeoutsInput();
```

- *Type:* io.cdktn.cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.active"></a>

```java
public java.lang.String getActive();
```

- *Type:* java.lang.String

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabled"></a>

```java
public java.lang.Boolean|IResolvable getEnabled();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.tfResourceType">tfResourceType</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.tfResourceType"></a>

```java
public java.lang.String getTfResourceType();
```

- *Type:* java.lang.String

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationInboundMultiQueueConfig <a name="NotificationIntegrationInboundMultiQueueConfig" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueConfig;

NotificationIntegrationInboundMultiQueueConfig.builder()
//  .connection(SSHProvisionerConnection|WinrmProvisionerConnection)
//  .count(java.lang.Number|TerraformCount)
//  .dependsOn(java.util.List<ITerraformDependable>)
//  .forEach(ITerraformIterator)
//  .lifecycle(TerraformResourceLifecycle)
//  .provider(TerraformProvider)
//  .provisioners(java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner>)
    .active(java.lang.String)
    .enabled(java.lang.Boolean|IResolvable)
    .name(java.lang.String)
    .queues(IResolvable|java.util.List<NotificationIntegrationInboundMultiQueueQueues>)
//  .comment(java.lang.String)
//  .id(java.lang.String)
//  .timeouts(NotificationIntegrationInboundMultiQueueTimeouts)
    .build();
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.connection">connection</a></code> | <code>io.cdktn.cdktn.SSHProvisionerConnection\|io.cdktn.cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.count">count</a></code> | <code>java.lang.Number\|io.cdktn.cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.dependsOn">dependsOn</a></code> | <code>java.util.List<io.cdktn.cdktn.ITerraformDependable></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.forEach">forEach</a></code> | <code>io.cdktn.cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.lifecycle">lifecycle</a></code> | <code>io.cdktn.cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provider">provider</a></code> | <code>io.cdktn.cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provisioners">provisioners</a></code> | <code>java.util.List<io.cdktn.cdktn.FileProvisioner\|io.cdktn.cdktn.LocalExecProvisioner\|io.cdktn.cdktn.RemoteExecProvisioner></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.active">active</a></code> | <code>java.lang.String</code> | Specifies the name of the queue that is active in the current account. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.enabled">enabled</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.name">name</a></code> | <code>java.lang.String</code> | Specifies the identifier for the notification integration inbound multi queue; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.queues">queues</a></code> | <code>io.cdktn.cdktn.IResolvable\|java.util.List<<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>></code> | queues block. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.comment">comment</a></code> | <code>java.lang.String</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.id">id</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#id \| NotificationIntegrationInboundMultiQueue#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | timeouts block. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.connection"></a>

```java
public SSHProvisionerConnection|WinrmProvisionerConnection getConnection();
```

- *Type:* io.cdktn.cdktn.SSHProvisionerConnection|io.cdktn.cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.count"></a>

```java
public java.lang.Number|TerraformCount getCount();
```

- *Type:* java.lang.Number|io.cdktn.cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.dependsOn"></a>

```java
public java.util.List<ITerraformDependable> getDependsOn();
```

- *Type:* java.util.List<io.cdktn.cdktn.ITerraformDependable>

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.forEach"></a>

```java
public ITerraformIterator getForEach();
```

- *Type:* io.cdktn.cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.lifecycle"></a>

```java
public TerraformResourceLifecycle getLifecycle();
```

- *Type:* io.cdktn.cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provider"></a>

```java
public TerraformProvider getProvider();
```

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provisioners"></a>

```java
public java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner> getProvisioners();
```

- *Type:* java.util.List<io.cdktn.cdktn.FileProvisioner|io.cdktn.cdktn.LocalExecProvisioner|io.cdktn.cdktn.RemoteExecProvisioner>

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.active"></a>

```java
public java.lang.String getActive();
```

- *Type:* java.lang.String

Specifies the name of the queue that is active in the current account.

It has to match the name of one of the `queues`, including the case. Changing it rebinds every auto-ingest pipe that uses the integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#active | NotificationIntegrationInboundMultiQueue#active}

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.enabled"></a>

```java
public java.lang.Boolean|IResolvable getEnabled();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#enabled | NotificationIntegrationInboundMultiQueue#enabled}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

Specifies the identifier for the notification integration inbound multi queue;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#name | NotificationIntegrationInboundMultiQueue#name}

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.queues"></a>

```java
public IResolvable|java.util.List<NotificationIntegrationInboundMultiQueueQueues> getQueues();
```

- *Type:* io.cdktn.cdktn.IResolvable|java.util.List<<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>>

queues block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#queues | NotificationIntegrationInboundMultiQueue#queues}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#comment | NotificationIntegrationInboundMultiQueue#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#id | NotificationIntegrationInboundMultiQueue#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.timeouts"></a>

```java
public NotificationIntegrationInboundMultiQueueTimeouts getTimeouts();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#timeouts | NotificationIntegrationInboundMultiQueue#timeouts}

---

### NotificationIntegrationInboundMultiQueueDescribeOutput <a name="NotificationIntegrationInboundMultiQueueDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueDescribeOutput;

NotificationIntegrationInboundMultiQueueDescribeOutput.builder()
    .build();
```


### NotificationIntegrationInboundMultiQueueDescribeOutputQueues <a name="NotificationIntegrationInboundMultiQueueDescribeOutputQueues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues;

NotificationIntegrationInboundMultiQueueDescribeOutputQueues.builder()
    .build();
```


### NotificationIntegrationInboundMultiQueueQueues <a name="NotificationIntegrationInboundMultiQueueQueues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueQueues;

NotificationIntegrationInboundMultiQueueQueues.builder()
    .name(java.lang.String)
//  .awsSnsTopicArn(java.lang.String)
//  .azureStorageQueuePrimaryUri(java.lang.String)
//  .azureTenantId(java.lang.String)
//  .gcpPubsubSubscriptionName(java.lang.String)
    .build();
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.name">name</a></code> | <code>java.lang.String</code> | Specifies the name of the queue. `active` refers to it. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>java.lang.String</code> | Specifies the ARN of the Amazon SNS topic that receives the S3 event notifications. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>java.lang.String</code> | Specifies the URL of the Azure Queue Storage queue. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureTenantId">azureTenantId</a></code> | <code>java.lang.String</code> | Specifies the ID of the Microsoft Entra ID tenant. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>java.lang.String</code> | Specifies the ID of the Pub/Sub subscription. |

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

Specifies the name of the queue. `active` refers to it.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#name | NotificationIntegrationInboundMultiQueue#name}

---

##### `awsSnsTopicArn`<sup>Optional</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.awsSnsTopicArn"></a>

```java
public java.lang.String getAwsSnsTopicArn();
```

- *Type:* java.lang.String

Specifies the ARN of the Amazon SNS topic that receives the S3 event notifications.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#aws_sns_topic_arn | NotificationIntegrationInboundMultiQueue#aws_sns_topic_arn}

---

##### `azureStorageQueuePrimaryUri`<sup>Optional</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureStorageQueuePrimaryUri"></a>

```java
public java.lang.String getAzureStorageQueuePrimaryUri();
```

- *Type:* java.lang.String

Specifies the URL of the Azure Queue Storage queue.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#azure_storage_queue_primary_uri | NotificationIntegrationInboundMultiQueue#azure_storage_queue_primary_uri}

---

##### `azureTenantId`<sup>Optional</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureTenantId"></a>

```java
public java.lang.String getAzureTenantId();
```

- *Type:* java.lang.String

Specifies the ID of the Microsoft Entra ID tenant.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#azure_tenant_id | NotificationIntegrationInboundMultiQueue#azure_tenant_id}

---

##### `gcpPubsubSubscriptionName`<sup>Optional</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.gcpPubsubSubscriptionName"></a>

```java
public java.lang.String getGcpPubsubSubscriptionName();
```

- *Type:* java.lang.String

Specifies the ID of the Pub/Sub subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#gcp_pubsub_subscription_name | NotificationIntegrationInboundMultiQueue#gcp_pubsub_subscription_name}

---

### NotificationIntegrationInboundMultiQueueShowOutput <a name="NotificationIntegrationInboundMultiQueueShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueShowOutput;

NotificationIntegrationInboundMultiQueueShowOutput.builder()
    .build();
```


### NotificationIntegrationInboundMultiQueueTimeouts <a name="NotificationIntegrationInboundMultiQueueTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueTimeouts;

NotificationIntegrationInboundMultiQueueTimeouts.builder()
//  .create(java.lang.String)
//  .delete(java.lang.String)
//  .read(java.lang.String)
//  .update(java.lang.String)
    .build();
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.create">create</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#create \| NotificationIntegrationInboundMultiQueue#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.delete">delete</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#delete \| NotificationIntegrationInboundMultiQueue#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.read">read</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#read \| NotificationIntegrationInboundMultiQueue#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.update">update</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#update \| NotificationIntegrationInboundMultiQueue#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.create"></a>

```java
public java.lang.String getCreate();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#create | NotificationIntegrationInboundMultiQueue#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.delete"></a>

```java
public java.lang.String getDelete();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#delete | NotificationIntegrationInboundMultiQueue#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.read"></a>

```java
public java.lang.String getRead();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#read | NotificationIntegrationInboundMultiQueue#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.update"></a>

```java
public java.lang.String getUpdate();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#update | NotificationIntegrationInboundMultiQueue#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationInboundMultiQueueDescribeOutputList <a name="NotificationIntegrationInboundMultiQueueDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueDescribeOutputList;

new NotificationIntegrationInboundMultiQueueDescribeOutputList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.allWithMapKey"></a>

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.get"></a>

```java
public NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---


### NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference <a name="NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference;

new NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.active">active</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.comment">comment</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.direction">direction</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.id">id</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.queues">queues</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList">NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput">NotificationIntegrationInboundMultiQueueDescribeOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.active"></a>

```java
public java.lang.String getActive();
```

- *Type:* java.lang.String

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.direction"></a>

```java
public java.lang.String getDirection();
```

- *Type:* java.lang.String

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.enabled"></a>

```java
public IResolvable getEnabled();
```

- *Type:* io.cdktn.cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.queues"></a>

```java
public NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList getQueues();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList">NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList</a>

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.internalValue"></a>

```java
public NotificationIntegrationInboundMultiQueueDescribeOutput getInternalValue();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput">NotificationIntegrationInboundMultiQueueDescribeOutput</a>

---


### NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList <a name="NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList;

new NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.allWithMapKey"></a>

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.get"></a>

```java
public NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---


### NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference <a name="NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference;

new NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureConsentUrl">azureConsentUrl</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName">azureMultiTenantAppName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureTenantId">azureTenantId</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount">gcpPubsubServiceAccount</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.name">name</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.notificationProvider">notificationProvider</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint">usePrivatelinkEndpoint</a></code> | <code>io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues">NotificationIntegrationInboundMultiQueueDescribeOutputQueues</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `awsSnsTopicArn`<sup>Required</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.awsSnsTopicArn"></a>

```java
public java.lang.String getAwsSnsTopicArn();
```

- *Type:* java.lang.String

---

##### `azureConsentUrl`<sup>Required</sup> <a name="azureConsentUrl" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureConsentUrl"></a>

```java
public java.lang.String getAzureConsentUrl();
```

- *Type:* java.lang.String

---

##### `azureMultiTenantAppName`<sup>Required</sup> <a name="azureMultiTenantAppName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName"></a>

```java
public java.lang.String getAzureMultiTenantAppName();
```

- *Type:* java.lang.String

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```java
public java.lang.String getAzureStorageQueuePrimaryUri();
```

- *Type:* java.lang.String

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureTenantId"></a>

```java
public java.lang.String getAzureTenantId();
```

- *Type:* java.lang.String

---

##### `gcpPubsubServiceAccount`<sup>Required</sup> <a name="gcpPubsubServiceAccount" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount"></a>

```java
public java.lang.String getGcpPubsubServiceAccount();
```

- *Type:* java.lang.String

---

##### `gcpPubsubSubscriptionName`<sup>Required</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```java
public java.lang.String getGcpPubsubSubscriptionName();
```

- *Type:* java.lang.String

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.notificationProvider"></a>

```java
public java.lang.String getNotificationProvider();
```

- *Type:* java.lang.String

---

##### `usePrivatelinkEndpoint`<sup>Required</sup> <a name="usePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint"></a>

```java
public IResolvable getUsePrivatelinkEndpoint();
```

- *Type:* io.cdktn.cdktn.IResolvable

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.internalValue"></a>

```java
public NotificationIntegrationInboundMultiQueueDescribeOutputQueues getInternalValue();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues">NotificationIntegrationInboundMultiQueueDescribeOutputQueues</a>

---


### NotificationIntegrationInboundMultiQueueQueuesList <a name="NotificationIntegrationInboundMultiQueueQueuesList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueQueuesList;

new NotificationIntegrationInboundMultiQueueQueuesList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.allWithMapKey"></a>

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.get"></a>

```java
public NotificationIntegrationInboundMultiQueueQueuesOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.internalValue">internalValue</a></code> | <code>io.cdktn.cdktn.IResolvable\|java.util.List<<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.internalValue"></a>

```java
public IResolvable|java.util.List<NotificationIntegrationInboundMultiQueueQueues> getInternalValue();
```

- *Type:* io.cdktn.cdktn.IResolvable|java.util.List<<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>>

---


### NotificationIntegrationInboundMultiQueueQueuesOutputReference <a name="NotificationIntegrationInboundMultiQueueQueuesOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueQueuesOutputReference;

new NotificationIntegrationInboundMultiQueueQueuesOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAwsSnsTopicArn">resetAwsSnsTopicArn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureStorageQueuePrimaryUri">resetAzureStorageQueuePrimaryUri</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureTenantId">resetAzureTenantId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetGcpPubsubSubscriptionName">resetGcpPubsubSubscriptionName</a></code> | *No description.* |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `resetAwsSnsTopicArn` <a name="resetAwsSnsTopicArn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAwsSnsTopicArn"></a>

```java
public void resetAwsSnsTopicArn()
```

##### `resetAzureStorageQueuePrimaryUri` <a name="resetAzureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureStorageQueuePrimaryUri"></a>

```java
public void resetAzureStorageQueuePrimaryUri()
```

##### `resetAzureTenantId` <a name="resetAzureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureTenantId"></a>

```java
public void resetAzureTenantId()
```

##### `resetGcpPubsubSubscriptionName` <a name="resetGcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetGcpPubsubSubscriptionName"></a>

```java
public void resetGcpPubsubSubscriptionName()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArnInput">awsSnsTopicArnInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUriInput">azureStorageQueuePrimaryUriInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantIdInput">azureTenantIdInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionNameInput">gcpPubsubSubscriptionNameInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.nameInput">nameInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantId">azureTenantId</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.name">name</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.internalValue">internalValue</a></code> | <code>io.cdktn.cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `awsSnsTopicArnInput`<sup>Optional</sup> <a name="awsSnsTopicArnInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArnInput"></a>

```java
public java.lang.String getAwsSnsTopicArnInput();
```

- *Type:* java.lang.String

---

##### `azureStorageQueuePrimaryUriInput`<sup>Optional</sup> <a name="azureStorageQueuePrimaryUriInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUriInput"></a>

```java
public java.lang.String getAzureStorageQueuePrimaryUriInput();
```

- *Type:* java.lang.String

---

##### `azureTenantIdInput`<sup>Optional</sup> <a name="azureTenantIdInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantIdInput"></a>

```java
public java.lang.String getAzureTenantIdInput();
```

- *Type:* java.lang.String

---

##### `gcpPubsubSubscriptionNameInput`<sup>Optional</sup> <a name="gcpPubsubSubscriptionNameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionNameInput"></a>

```java
public java.lang.String getGcpPubsubSubscriptionNameInput();
```

- *Type:* java.lang.String

---

##### `nameInput`<sup>Optional</sup> <a name="nameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.nameInput"></a>

```java
public java.lang.String getNameInput();
```

- *Type:* java.lang.String

---

##### `awsSnsTopicArn`<sup>Required</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArn"></a>

```java
public java.lang.String getAwsSnsTopicArn();
```

- *Type:* java.lang.String

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```java
public java.lang.String getAzureStorageQueuePrimaryUri();
```

- *Type:* java.lang.String

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantId"></a>

```java
public java.lang.String getAzureTenantId();
```

- *Type:* java.lang.String

---

##### `gcpPubsubSubscriptionName`<sup>Required</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```java
public java.lang.String getGcpPubsubSubscriptionName();
```

- *Type:* java.lang.String

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.internalValue"></a>

```java
public IResolvable|NotificationIntegrationInboundMultiQueueQueues getInternalValue();
```

- *Type:* io.cdktn.cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>

---


### NotificationIntegrationInboundMultiQueueShowOutputList <a name="NotificationIntegrationInboundMultiQueueShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueShowOutputList;

new NotificationIntegrationInboundMultiQueueShowOutputList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.allWithMapKey"></a>

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.get"></a>

```java
public NotificationIntegrationInboundMultiQueueShowOutputOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---


### NotificationIntegrationInboundMultiQueueShowOutputOutputReference <a name="NotificationIntegrationInboundMultiQueueShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference;

new NotificationIntegrationInboundMultiQueueShowOutputOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.category">category</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.comment">comment</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.createdOn">createdOn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.direction">direction</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.enabled">enabled</a></code> | <code>io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.name">name</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.type">type</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput">NotificationIntegrationInboundMultiQueueShowOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.category"></a>

```java
public java.lang.String getCategory();
```

- *Type:* java.lang.String

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

---

##### `createdOn`<sup>Required</sup> <a name="createdOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.createdOn"></a>

```java
public java.lang.String getCreatedOn();
```

- *Type:* java.lang.String

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.direction"></a>

```java
public java.lang.String getDirection();
```

- *Type:* java.lang.String

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.enabled"></a>

```java
public IResolvable getEnabled();
```

- *Type:* io.cdktn.cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.type"></a>

```java
public java.lang.String getType();
```

- *Type:* java.lang.String

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.internalValue"></a>

```java
public NotificationIntegrationInboundMultiQueueShowOutput getInternalValue();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput">NotificationIntegrationInboundMultiQueueShowOutput</a>

---


### NotificationIntegrationInboundMultiQueueTimeoutsOutputReference <a name="NotificationIntegrationInboundMultiQueueTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_inbound_multi_queue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference;

new NotificationIntegrationInboundMultiQueueTimeoutsOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetCreate">resetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetDelete">resetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetRead">resetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetUpdate">resetUpdate</a></code> | *No description.* |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `resetCreate` <a name="resetCreate" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetCreate"></a>

```java
public void resetCreate()
```

##### `resetDelete` <a name="resetDelete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetDelete"></a>

```java
public void resetDelete()
```

##### `resetRead` <a name="resetRead" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetRead"></a>

```java
public void resetRead()
```

##### `resetUpdate` <a name="resetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetUpdate"></a>

```java
public void resetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.createInput">createInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.deleteInput">deleteInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.readInput">readInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.updateInput">updateInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.create">create</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.delete">delete</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.read">read</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.update">update</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.internalValue">internalValue</a></code> | <code>io.cdktn.cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `createInput`<sup>Optional</sup> <a name="createInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.createInput"></a>

```java
public java.lang.String getCreateInput();
```

- *Type:* java.lang.String

---

##### `deleteInput`<sup>Optional</sup> <a name="deleteInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.deleteInput"></a>

```java
public java.lang.String getDeleteInput();
```

- *Type:* java.lang.String

---

##### `readInput`<sup>Optional</sup> <a name="readInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.readInput"></a>

```java
public java.lang.String getReadInput();
```

- *Type:* java.lang.String

---

##### `updateInput`<sup>Optional</sup> <a name="updateInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.updateInput"></a>

```java
public java.lang.String getUpdateInput();
```

- *Type:* java.lang.String

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.create"></a>

```java
public java.lang.String getCreate();
```

- *Type:* java.lang.String

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.delete"></a>

```java
public java.lang.String getDelete();
```

- *Type:* java.lang.String

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.read"></a>

```java
public java.lang.String getRead();
```

- *Type:* java.lang.String

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.update"></a>

```java
public java.lang.String getUpdate();
```

- *Type:* java.lang.String

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.internalValue"></a>

```java
public IResolvable|NotificationIntegrationInboundMultiQueueTimeouts getInternalValue();
```

- *Type:* io.cdktn.cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

---



