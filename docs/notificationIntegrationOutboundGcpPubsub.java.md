# `notificationIntegrationOutboundGcpPubsub` Submodule <a name="`notificationIntegrationOutboundGcpPubsub` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationOutboundGcpPubsub <a name="NotificationIntegrationOutboundGcpPubsub" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub"></a>

- *Implements:* software.constructs.IConstruct, software.constructs.IDependable, io.cdktn.cdktn.ITerraformResource, io.cdktn.cdktn.ITerraformDependable, io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub | snowflake_notification_integration_outbound_gcp_pubsub}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsub;

NotificationIntegrationOutboundGcpPubsub.Builder.create(Construct scope, java.lang.String id)
//  .connection(SSHProvisionerConnection|WinrmProvisionerConnection)
//  .count(java.lang.Number|TerraformCount)
//  .dependsOn(java.util.List<ITerraformDependable>)
//  .forEach(ITerraformIterator)
//  .lifecycle(TerraformResourceLifecycle)
//  .provider(TerraformProvider)
//  .provisioners(java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner>)
    .enabled(java.lang.Boolean|IResolvable)
    .gcpPubsubTopicName(java.lang.String)
    .name(java.lang.String)
//  .comment(java.lang.String)
//  .id(java.lang.String)
//  .timeouts(NotificationIntegrationOutboundGcpPubsubTimeouts)
    .build();
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.scope">scope</a></code> | <code>software.constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id">id</a></code> | <code>java.lang.String</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.connection">connection</a></code> | <code>io.cdktn.cdktn.SSHProvisionerConnection\|io.cdktn.cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.count">count</a></code> | <code>java.lang.Number\|io.cdktn.cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.dependsOn">dependsOn</a></code> | <code>java.util.List<io.cdktn.cdktn.ITerraformDependable></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.forEach">forEach</a></code> | <code>io.cdktn.cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>io.cdktn.cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.provider">provider</a></code> | <code>io.cdktn.cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.provisioners">provisioners</a></code> | <code>java.util.List<io.cdktn.cdktn.FileProvisioner\|io.cdktn.cdktn.LocalExecProvisioner\|io.cdktn.cdktn.RemoteExecProvisioner></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.enabled">enabled</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.gcpPubsubTopicName">gcpPubsubTopicName</a></code> | <code>java.lang.String</code> | Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.name">name</a></code> | <code>java.lang.String</code> | Specifies the identifier for the notification integration outbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.comment">comment</a></code> | <code>java.lang.String</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id">id</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id \| NotificationIntegrationOutboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.scope"></a>

- *Type:* software.constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* java.lang.String

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.connection"></a>

- *Type:* io.cdktn.cdktn.SSHProvisionerConnection|io.cdktn.cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.count"></a>

- *Type:* java.lang.Number|io.cdktn.cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.dependsOn"></a>

- *Type:* java.util.List<io.cdktn.cdktn.ITerraformDependable>

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.forEach"></a>

- *Type:* io.cdktn.cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.lifecycle"></a>

- *Type:* io.cdktn.cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.provider"></a>

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.provisioners"></a>

- *Type:* java.util.List<io.cdktn.cdktn.FileProvisioner|io.cdktn.cdktn.LocalExecProvisioner|io.cdktn.cdktn.RemoteExecProvisioner>

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.enabled"></a>

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#enabled | NotificationIntegrationOutboundGcpPubsub#enabled}

---

##### `gcpPubsubTopicName`<sup>Required</sup> <a name="gcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.gcpPubsubTopicName"></a>

- *Type:* java.lang.String

Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#gcp_pubsub_topic_name | NotificationIntegrationOutboundGcpPubsub#gcp_pubsub_topic_name}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.name"></a>

- *Type:* java.lang.String

Specifies the identifier for the notification integration outbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#name | NotificationIntegrationOutboundGcpPubsub#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.comment"></a>

- *Type:* java.lang.String

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#comment | NotificationIntegrationOutboundGcpPubsub#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id | NotificationIntegrationOutboundGcpPubsub#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.timeouts"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#timeouts | NotificationIntegrationOutboundGcpPubsub#timeouts}

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toHclTerraform">toHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn">addDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget">addMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.hasResourceMove">hasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom">importFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn">instanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId">moveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo">moveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId">moveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts">putTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetComment">resetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetId">resetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetTimeouts">resetTimeouts</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toString"></a>

```java
public java.lang.String toString()
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with"></a>

```java
public IConstruct with(IMixin... mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with.parameter.mixins"></a>

- *Type:* software.constructs.IMixin...

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride"></a>

```java
public void addOverride(java.lang.String path, java.lang.Object value)
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride.parameter.path"></a>

- *Type:* java.lang.String

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride.parameter.value"></a>

- *Type:* java.lang.Object

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId"></a>

```java
public void overrideLogicalId(java.lang.String newLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* java.lang.String

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetOverrideLogicalId"></a>

```java
public void resetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toHclTerraform"></a>

```java
public java.lang.Object toHclTerraform()
```

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toMetadata"></a>

```java
public java.lang.Object toMetadata()
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toTerraform"></a>

```java
public java.lang.Object toTerraform()
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn"></a>

```java
public void addDependsOn(ITerraformDependable dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn.parameter.dependency"></a>

- *Type:* io.cdktn.cdktn.ITerraformDependable

---

##### `addMoveTarget` <a name="addMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget"></a>

```java
public void addMoveTarget(java.lang.String moveTarget)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget.parameter.moveTarget"></a>

- *Type:* java.lang.String

The string move target that will correspond to this resource.

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `hasResourceMove` <a name="hasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.hasResourceMove"></a>

```java
public TerraformResourceMoveByTarget|TerraformResourceMoveById hasResourceMove()
```

##### `importFrom` <a name="importFrom" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom"></a>

```java
public void importFrom(java.lang.String id)
public void importFrom(java.lang.String id, TerraformProvider provider)
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom.parameter.id"></a>

- *Type:* java.lang.String

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom.parameter.provider"></a>

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn"></a>

```java
public java.lang.String instanceFqn(java.lang.String|java.lang.Number key)
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn.parameter.key"></a>

- *Type:* java.lang.String|java.lang.Number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `moveFromId` <a name="moveFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId"></a>

```java
public void moveFromId(java.lang.String id)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId.parameter.id"></a>

- *Type:* java.lang.String

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `moveTo` <a name="moveTo" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo"></a>

```java
public void moveTo(java.lang.String moveTarget)
public void moveTo(java.lang.String moveTarget, java.lang.String|java.lang.Number index)
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo.parameter.moveTarget"></a>

- *Type:* java.lang.String

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo.parameter.index"></a>

- *Type:* java.lang.String|java.lang.Number

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `moveToId` <a name="moveToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId"></a>

```java
public void moveToId(java.lang.String id)
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId.parameter.id"></a>

- *Type:* java.lang.String

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `putTimeouts` <a name="putTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts"></a>

```java
public void putTimeouts(NotificationIntegrationOutboundGcpPubsubTimeouts value)
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

---

##### `resetComment` <a name="resetComment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetComment"></a>

```java
public void resetComment()
```

##### `resetId` <a name="resetId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetId"></a>

```java
public void resetId()
```

##### `resetTimeouts` <a name="resetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetTimeouts"></a>

```java
public void resetTimeouts()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource">isTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a NotificationIntegrationOutboundGcpPubsub resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsub;

NotificationIntegrationOutboundGcpPubsub.isConstruct(java.lang.Object x)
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct.parameter.x"></a>

- *Type:* java.lang.Object

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsub;

NotificationIntegrationOutboundGcpPubsub.isTerraformElement(java.lang.Object x)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement.parameter.x"></a>

- *Type:* java.lang.Object

---

##### `isTerraformResource` <a name="isTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsub;

NotificationIntegrationOutboundGcpPubsub.isTerraformResource(java.lang.Object x)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource.parameter.x"></a>

- *Type:* java.lang.Object

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsub;

NotificationIntegrationOutboundGcpPubsub.generateConfigForImport(Construct scope, java.lang.String importToId, java.lang.String importFromId),NotificationIntegrationOutboundGcpPubsub.generateConfigForImport(Construct scope, java.lang.String importToId, java.lang.String importFromId, TerraformProvider provider)
```

Generates CDKTN code for importing a NotificationIntegrationOutboundGcpPubsub resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.scope"></a>

- *Type:* software.constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.importToId"></a>

- *Type:* java.lang.String

The construct id used in the generated config for the NotificationIntegrationOutboundGcpPubsub to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.importFromId"></a>

- *Type:* java.lang.String

The id of the existing NotificationIntegrationOutboundGcpPubsub that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.provider"></a>

- *Type:* io.cdktn.cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationOutboundGcpPubsub to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.node">node</a></code> | <code>software.constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.cdktfStack">cdktfStack</a></code> | <code>io.cdktn.cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>java.util.Map<java.lang.String, java.lang.Object></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformResourceType">terraformResourceType</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>io.cdktn.cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.connection">connection</a></code> | <code>io.cdktn.cdktn.SSHProvisionerConnection\|io.cdktn.cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.count">count</a></code> | <code>java.lang.Number\|io.cdktn.cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.dependsOn">dependsOn</a></code> | <code>java.util.List<java.lang.String></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.forEach">forEach</a></code> | <code>io.cdktn.cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.lifecycle">lifecycle</a></code> | <code>io.cdktn.cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provider">provider</a></code> | <code>io.cdktn.cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provisioners">provisioners</a></code> | <code>java.util.List<io.cdktn.cdktn.FileProvisioner\|io.cdktn.cdktn.LocalExecProvisioner\|io.cdktn.cdktn.RemoteExecProvisioner></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.describeOutput">describeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList">NotificationIntegrationOutboundGcpPubsubDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.direction">direction</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fullyQualifiedName">fullyQualifiedName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.notificationProvider">notificationProvider</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.showOutput">showOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList">NotificationIntegrationOutboundGcpPubsubShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.commentInput">commentInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabledInput">enabledInput</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicNameInput">gcpPubsubTopicNameInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.idInput">idInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.nameInput">nameInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeoutsInput">timeoutsInput</a></code> | <code>io.cdktn.cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.comment">comment</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabled">enabled</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicName">gcpPubsubTopicName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.id">id</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.name">name</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.node"></a>

```java
public Node getNode();
```

- *Type:* software.constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.cdktfStack"></a>

```java
public TerraformStack getCdktfStack();
```

- *Type:* io.cdktn.cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.friendlyUniqueId"></a>

```java
public java.lang.String getFriendlyUniqueId();
```

- *Type:* java.lang.String

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformMetaArguments"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getTerraformMetaArguments();
```

- *Type:* java.util.Map<java.lang.String, java.lang.Object>

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformResourceType"></a>

```java
public java.lang.String getTerraformResourceType();
```

- *Type:* java.lang.String

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformGeneratorMetadata"></a>

```java
public TerraformProviderGeneratorMetadata getTerraformGeneratorMetadata();
```

- *Type:* io.cdktn.cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.connection"></a>

```java
public SSHProvisionerConnection|WinrmProvisionerConnection getConnection();
```

- *Type:* io.cdktn.cdktn.SSHProvisionerConnection|io.cdktn.cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.count"></a>

```java
public java.lang.Number|TerraformCount getCount();
```

- *Type:* java.lang.Number|io.cdktn.cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.dependsOn"></a>

```java
public java.util.List<java.lang.String> getDependsOn();
```

- *Type:* java.util.List<java.lang.String>

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.forEach"></a>

```java
public ITerraformIterator getForEach();
```

- *Type:* io.cdktn.cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.lifecycle"></a>

```java
public TerraformResourceLifecycle getLifecycle();
```

- *Type:* io.cdktn.cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provider"></a>

```java
public TerraformProvider getProvider();
```

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provisioners"></a>

```java
public java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner> getProvisioners();
```

- *Type:* java.util.List<io.cdktn.cdktn.FileProvisioner|io.cdktn.cdktn.LocalExecProvisioner|io.cdktn.cdktn.RemoteExecProvisioner>

---

##### `describeOutput`<sup>Required</sup> <a name="describeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.describeOutput"></a>

```java
public NotificationIntegrationOutboundGcpPubsubDescribeOutputList getDescribeOutput();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList">NotificationIntegrationOutboundGcpPubsubDescribeOutputList</a>

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.direction"></a>

```java
public java.lang.String getDirection();
```

- *Type:* java.lang.String

---

##### `fullyQualifiedName`<sup>Required</sup> <a name="fullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fullyQualifiedName"></a>

```java
public java.lang.String getFullyQualifiedName();
```

- *Type:* java.lang.String

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.notificationProvider"></a>

```java
public java.lang.String getNotificationProvider();
```

- *Type:* java.lang.String

---

##### `showOutput`<sup>Required</sup> <a name="showOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.showOutput"></a>

```java
public NotificationIntegrationOutboundGcpPubsubShowOutputList getShowOutput();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList">NotificationIntegrationOutboundGcpPubsubShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeouts"></a>

```java
public NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference getTimeouts();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference</a>

---

##### `commentInput`<sup>Optional</sup> <a name="commentInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.commentInput"></a>

```java
public java.lang.String getCommentInput();
```

- *Type:* java.lang.String

---

##### `enabledInput`<sup>Optional</sup> <a name="enabledInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabledInput"></a>

```java
public java.lang.Boolean|IResolvable getEnabledInput();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `gcpPubsubTopicNameInput`<sup>Optional</sup> <a name="gcpPubsubTopicNameInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicNameInput"></a>

```java
public java.lang.String getGcpPubsubTopicNameInput();
```

- *Type:* java.lang.String

---

##### `idInput`<sup>Optional</sup> <a name="idInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.idInput"></a>

```java
public java.lang.String getIdInput();
```

- *Type:* java.lang.String

---

##### `nameInput`<sup>Optional</sup> <a name="nameInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.nameInput"></a>

```java
public java.lang.String getNameInput();
```

- *Type:* java.lang.String

---

##### `timeoutsInput`<sup>Optional</sup> <a name="timeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeoutsInput"></a>

```java
public IResolvable|NotificationIntegrationOutboundGcpPubsubTimeouts getTimeoutsInput();
```

- *Type:* io.cdktn.cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabled"></a>

```java
public java.lang.Boolean|IResolvable getEnabled();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `gcpPubsubTopicName`<sup>Required</sup> <a name="gcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicName"></a>

```java
public java.lang.String getGcpPubsubTopicName();
```

- *Type:* java.lang.String

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.tfResourceType">tfResourceType</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.tfResourceType"></a>

```java
public java.lang.String getTfResourceType();
```

- *Type:* java.lang.String

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationOutboundGcpPubsubConfig <a name="NotificationIntegrationOutboundGcpPubsubConfig" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsubConfig;

NotificationIntegrationOutboundGcpPubsubConfig.builder()
//  .connection(SSHProvisionerConnection|WinrmProvisionerConnection)
//  .count(java.lang.Number|TerraformCount)
//  .dependsOn(java.util.List<ITerraformDependable>)
//  .forEach(ITerraformIterator)
//  .lifecycle(TerraformResourceLifecycle)
//  .provider(TerraformProvider)
//  .provisioners(java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner>)
    .enabled(java.lang.Boolean|IResolvable)
    .gcpPubsubTopicName(java.lang.String)
    .name(java.lang.String)
//  .comment(java.lang.String)
//  .id(java.lang.String)
//  .timeouts(NotificationIntegrationOutboundGcpPubsubTimeouts)
    .build();
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.connection">connection</a></code> | <code>io.cdktn.cdktn.SSHProvisionerConnection\|io.cdktn.cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.count">count</a></code> | <code>java.lang.Number\|io.cdktn.cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.dependsOn">dependsOn</a></code> | <code>java.util.List<io.cdktn.cdktn.ITerraformDependable></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.forEach">forEach</a></code> | <code>io.cdktn.cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.lifecycle">lifecycle</a></code> | <code>io.cdktn.cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provider">provider</a></code> | <code>io.cdktn.cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provisioners">provisioners</a></code> | <code>java.util.List<io.cdktn.cdktn.FileProvisioner\|io.cdktn.cdktn.LocalExecProvisioner\|io.cdktn.cdktn.RemoteExecProvisioner></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.enabled">enabled</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.gcpPubsubTopicName">gcpPubsubTopicName</a></code> | <code>java.lang.String</code> | Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.name">name</a></code> | <code>java.lang.String</code> | Specifies the identifier for the notification integration outbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.comment">comment</a></code> | <code>java.lang.String</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.id">id</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id \| NotificationIntegrationOutboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.connection"></a>

```java
public SSHProvisionerConnection|WinrmProvisionerConnection getConnection();
```

- *Type:* io.cdktn.cdktn.SSHProvisionerConnection|io.cdktn.cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.count"></a>

```java
public java.lang.Number|TerraformCount getCount();
```

- *Type:* java.lang.Number|io.cdktn.cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.dependsOn"></a>

```java
public java.util.List<ITerraformDependable> getDependsOn();
```

- *Type:* java.util.List<io.cdktn.cdktn.ITerraformDependable>

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.forEach"></a>

```java
public ITerraformIterator getForEach();
```

- *Type:* io.cdktn.cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.lifecycle"></a>

```java
public TerraformResourceLifecycle getLifecycle();
```

- *Type:* io.cdktn.cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provider"></a>

```java
public TerraformProvider getProvider();
```

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provisioners"></a>

```java
public java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner> getProvisioners();
```

- *Type:* java.util.List<io.cdktn.cdktn.FileProvisioner|io.cdktn.cdktn.LocalExecProvisioner|io.cdktn.cdktn.RemoteExecProvisioner>

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.enabled"></a>

```java
public java.lang.Boolean|IResolvable getEnabled();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#enabled | NotificationIntegrationOutboundGcpPubsub#enabled}

---

##### `gcpPubsubTopicName`<sup>Required</sup> <a name="gcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.gcpPubsubTopicName"></a>

```java
public java.lang.String getGcpPubsubTopicName();
```

- *Type:* java.lang.String

Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#gcp_pubsub_topic_name | NotificationIntegrationOutboundGcpPubsub#gcp_pubsub_topic_name}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

Specifies the identifier for the notification integration outbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#name | NotificationIntegrationOutboundGcpPubsub#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#comment | NotificationIntegrationOutboundGcpPubsub#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id | NotificationIntegrationOutboundGcpPubsub#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.timeouts"></a>

```java
public NotificationIntegrationOutboundGcpPubsubTimeouts getTimeouts();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#timeouts | NotificationIntegrationOutboundGcpPubsub#timeouts}

---

### NotificationIntegrationOutboundGcpPubsubDescribeOutput <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput;

NotificationIntegrationOutboundGcpPubsubDescribeOutput.builder()
    .build();
```


### NotificationIntegrationOutboundGcpPubsubShowOutput <a name="NotificationIntegrationOutboundGcpPubsubShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsubShowOutput;

NotificationIntegrationOutboundGcpPubsubShowOutput.builder()
    .build();
```


### NotificationIntegrationOutboundGcpPubsubTimeouts <a name="NotificationIntegrationOutboundGcpPubsubTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsubTimeouts;

NotificationIntegrationOutboundGcpPubsubTimeouts.builder()
//  .create(java.lang.String)
//  .delete(java.lang.String)
//  .read(java.lang.String)
//  .update(java.lang.String)
    .build();
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.create">create</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#create \| NotificationIntegrationOutboundGcpPubsub#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.delete">delete</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#delete \| NotificationIntegrationOutboundGcpPubsub#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.read">read</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#read \| NotificationIntegrationOutboundGcpPubsub#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.update">update</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#update \| NotificationIntegrationOutboundGcpPubsub#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.create"></a>

```java
public java.lang.String getCreate();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#create | NotificationIntegrationOutboundGcpPubsub#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.delete"></a>

```java
public java.lang.String getDelete();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#delete | NotificationIntegrationOutboundGcpPubsub#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.read"></a>

```java
public java.lang.String getRead();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#read | NotificationIntegrationOutboundGcpPubsub#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.update"></a>

```java
public java.lang.String getUpdate();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#update | NotificationIntegrationOutboundGcpPubsub#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationOutboundGcpPubsubDescribeOutputList <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList;

new NotificationIntegrationOutboundGcpPubsubDescribeOutputList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey"></a>

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get"></a>

```java
public NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---


### NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference;

new NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.comment">comment</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.direction">direction</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount">gcpPubsubServiceAccount</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubTopicName">gcpPubsubTopicName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.id">id</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider">notificationProvider</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput">NotificationIntegrationOutboundGcpPubsubDescribeOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.direction"></a>

```java
public java.lang.String getDirection();
```

- *Type:* java.lang.String

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.enabled"></a>

```java
public IResolvable getEnabled();
```

- *Type:* io.cdktn.cdktn.IResolvable

---

##### `gcpPubsubServiceAccount`<sup>Required</sup> <a name="gcpPubsubServiceAccount" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```java
public java.lang.String getGcpPubsubServiceAccount();
```

- *Type:* java.lang.String

---

##### `gcpPubsubTopicName`<sup>Required</sup> <a name="gcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubTopicName"></a>

```java
public java.lang.String getGcpPubsubTopicName();
```

- *Type:* java.lang.String

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider"></a>

```java
public java.lang.String getNotificationProvider();
```

- *Type:* java.lang.String

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.internalValue"></a>

```java
public NotificationIntegrationOutboundGcpPubsubDescribeOutput getInternalValue();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput">NotificationIntegrationOutboundGcpPubsubDescribeOutput</a>

---


### NotificationIntegrationOutboundGcpPubsubShowOutputList <a name="NotificationIntegrationOutboundGcpPubsubShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList;

new NotificationIntegrationOutboundGcpPubsubShowOutputList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey"></a>

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get"></a>

```java
public NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---


### NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference <a name="NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference;

new NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.category">category</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.comment">comment</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.createdOn">createdOn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.direction">direction</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.enabled">enabled</a></code> | <code>io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.name">name</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.type">type</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput">NotificationIntegrationOutboundGcpPubsubShowOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.category"></a>

```java
public java.lang.String getCategory();
```

- *Type:* java.lang.String

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

---

##### `createdOn`<sup>Required</sup> <a name="createdOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.createdOn"></a>

```java
public java.lang.String getCreatedOn();
```

- *Type:* java.lang.String

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.direction"></a>

```java
public java.lang.String getDirection();
```

- *Type:* java.lang.String

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.enabled"></a>

```java
public IResolvable getEnabled();
```

- *Type:* io.cdktn.cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.type"></a>

```java
public java.lang.String getType();
```

- *Type:* java.lang.String

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.internalValue"></a>

```java
public NotificationIntegrationOutboundGcpPubsubShowOutput getInternalValue();
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput">NotificationIntegrationOutboundGcpPubsubShowOutput</a>

---


### NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference <a name="NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.notification_integration_outbound_gcp_pubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference;

new NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetCreate">resetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetDelete">resetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetRead">resetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetUpdate">resetUpdate</a></code> | *No description.* |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `resetCreate` <a name="resetCreate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetCreate"></a>

```java
public void resetCreate()
```

##### `resetDelete` <a name="resetDelete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetDelete"></a>

```java
public void resetDelete()
```

##### `resetRead` <a name="resetRead" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetRead"></a>

```java
public void resetRead()
```

##### `resetUpdate` <a name="resetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetUpdate"></a>

```java
public void resetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.createInput">createInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.deleteInput">deleteInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.readInput">readInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.updateInput">updateInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.create">create</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.delete">delete</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.read">read</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.update">update</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.internalValue">internalValue</a></code> | <code>io.cdktn.cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `createInput`<sup>Optional</sup> <a name="createInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.createInput"></a>

```java
public java.lang.String getCreateInput();
```

- *Type:* java.lang.String

---

##### `deleteInput`<sup>Optional</sup> <a name="deleteInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.deleteInput"></a>

```java
public java.lang.String getDeleteInput();
```

- *Type:* java.lang.String

---

##### `readInput`<sup>Optional</sup> <a name="readInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.readInput"></a>

```java
public java.lang.String getReadInput();
```

- *Type:* java.lang.String

---

##### `updateInput`<sup>Optional</sup> <a name="updateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.updateInput"></a>

```java
public java.lang.String getUpdateInput();
```

- *Type:* java.lang.String

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.create"></a>

```java
public java.lang.String getCreate();
```

- *Type:* java.lang.String

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.delete"></a>

```java
public java.lang.String getDelete();
```

- *Type:* java.lang.String

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.read"></a>

```java
public java.lang.String getRead();
```

- *Type:* java.lang.String

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.update"></a>

```java
public java.lang.String getUpdate();
```

- *Type:* java.lang.String

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.internalValue"></a>

```java
public IResolvable|NotificationIntegrationOutboundGcpPubsubTimeouts getInternalValue();
```

- *Type:* io.cdktn.cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

---



