# `notificationIntegrationInboundGcpPubsub` Submodule <a name="`notificationIntegrationInboundGcpPubsub` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationInboundGcpPubsub <a name="NotificationIntegrationInboundGcpPubsub" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub | snowflake_notification_integration_inbound_gcp_pubsub}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub(
  scope: Construct,
  id: str,
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  enabled: bool | IResolvable,
  gcp_pubsub_subscription_name: str,
  name: str,
  comment: str = None,
  id: str = None,
  timeouts: NotificationIntegrationInboundGcpPubsubTimeouts = None
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.id">id</a></code> | <code>str</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.gcpPubsubSubscriptionName">gcp_pubsub_subscription_name</a></code> | <code>str</code> | Specifies the ID of the Pub/Sub topic subscription that Snowflake reads the event messages from. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.name">name</a></code> | <code>str</code> | Specifies the identifier for the notification integration inbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.comment">comment</a></code> | <code>str</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#id \| NotificationIntegrationInboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* str

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.connection"></a>

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.count"></a>

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.dependsOn"></a>

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.forEach"></a>

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.lifecycle"></a>

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.provisioners"></a>

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.enabled"></a>

- *Type:* bool | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#enabled | NotificationIntegrationInboundGcpPubsub#enabled}

---

##### `gcp_pubsub_subscription_name`<sup>Required</sup> <a name="gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.gcpPubsubSubscriptionName"></a>

- *Type:* str

Specifies the ID of the Pub/Sub topic subscription that Snowflake reads the event messages from.

One integration supports one subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#gcp_pubsub_subscription_name | NotificationIntegrationInboundGcpPubsub#gcp_pubsub_subscription_name}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.name"></a>

- *Type:* str

Specifies the identifier for the notification integration inbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#name | NotificationIntegrationInboundGcpPubsub#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.comment"></a>

- *Type:* str

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#comment | NotificationIntegrationInboundGcpPubsub#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#id | NotificationIntegrationInboundGcpPubsub#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.timeouts"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#timeouts | NotificationIntegrationInboundGcpPubsub#timeouts}

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toString">to_string</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride">add_override</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.overrideLogicalId">override_logical_id</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetOverrideLogicalId">reset_override_logical_id</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toHclTerraform">to_hcl_terraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toMetadata">to_metadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toTerraform">to_terraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addDependsOn">add_depends_on</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addMoveTarget">add_move_target</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.hasResourceMove">has_resource_move</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom">import_from</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.instanceFqn">instance_fqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveFromId">move_from_id</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo">move_to</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveToId">move_to_id</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts">put_timeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetComment">reset_comment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetId">reset_id</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetTimeouts">reset_timeouts</a></code> | *No description.* |

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toString"></a>

```python
def to_string() -> str
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.with"></a>

```python
def with(
  mixins: *IMixin
) -> IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.with.parameter.mixins"></a>

- *Type:* *constructs.IMixin

The mixins to apply.

---

##### `add_override` <a name="add_override" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride"></a>

```python
def add_override(
  path: str,
  value: typing.Any
) -> None
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride.parameter.path"></a>

- *Type:* str

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride.parameter.value"></a>

- *Type:* typing.Any

---

##### `override_logical_id` <a name="override_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.overrideLogicalId"></a>

```python
def override_logical_id(
  new_logical_id: str
) -> None
```

Overrides the auto-generated logical ID with a specific ID.

###### `new_logical_id`<sup>Required</sup> <a name="new_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* str

The new logical ID to use for this stack element.

---

##### `reset_override_logical_id` <a name="reset_override_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetOverrideLogicalId"></a>

```python
def reset_override_logical_id() -> None
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `to_hcl_terraform` <a name="to_hcl_terraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toHclTerraform"></a>

```python
def to_hcl_terraform() -> typing.Any
```

##### `to_metadata` <a name="to_metadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toMetadata"></a>

```python
def to_metadata() -> typing.Any
```

##### `to_terraform` <a name="to_terraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toTerraform"></a>

```python
def to_terraform() -> typing.Any
```

Adds this resource to the terraform JSON output.

##### `add_depends_on` <a name="add_depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addDependsOn"></a>

```python
def add_depends_on(
  dependency: ITerraformDependable
) -> None
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `add_move_target` <a name="add_move_target" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addMoveTarget"></a>

```python
def add_move_target(
  move_target: str
) -> None
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addMoveTarget.parameter.moveTarget"></a>

- *Type:* str

The string move target that will correspond to this resource.

---

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `has_resource_move` <a name="has_resource_move" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.hasResourceMove"></a>

```python
def has_resource_move() -> TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `import_from` <a name="import_from" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom"></a>

```python
def import_from(
  id: str,
  provider: TerraformProvider = None
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom.parameter.id"></a>

- *Type:* str

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instance_fqn` <a name="instance_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.instanceFqn"></a>

```python
def instance_fqn(
  key: str | typing.Union[int, float]
) -> str
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.instanceFqn.parameter.key"></a>

- *Type:* str | typing.Union[int, float]

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `move_from_id` <a name="move_from_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveFromId"></a>

```python
def move_from_id(
  id: str
) -> None
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveFromId.parameter.id"></a>

- *Type:* str

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `move_to` <a name="move_to" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo"></a>

```python
def move_to(
  move_target: str,
  index: str | typing.Union[int, float] = None
) -> None
```

Moves this resource to the target resource given by moveTarget.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo.parameter.moveTarget"></a>

- *Type:* str

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo.parameter.index"></a>

- *Type:* str | typing.Union[int, float]

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `move_to_id` <a name="move_to_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveToId"></a>

```python
def move_to_id(
  id: str
) -> None
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveToId.parameter.id"></a>

- *Type:* str

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `put_timeouts` <a name="put_timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts"></a>

```python
def put_timeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
) -> None
```

###### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts.parameter.create"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#create | NotificationIntegrationInboundGcpPubsub#create}.

---

###### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts.parameter.delete"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#delete | NotificationIntegrationInboundGcpPubsub#delete}.

---

###### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts.parameter.read"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#read | NotificationIntegrationInboundGcpPubsub#read}.

---

###### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts.parameter.update"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#update | NotificationIntegrationInboundGcpPubsub#update}.

---

##### `reset_comment` <a name="reset_comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetComment"></a>

```python
def reset_comment() -> None
```

##### `reset_id` <a name="reset_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetId"></a>

```python
def reset_id() -> None
```

##### `reset_timeouts` <a name="reset_timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetTimeouts"></a>

```python
def reset_timeouts() -> None
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isConstruct">is_construct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformElement">is_terraform_element</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformResource">is_terraform_resource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport">generate_config_for_import</a></code> | Generates CDKTN code for importing a NotificationIntegrationInboundGcpPubsub resource upon running "cdktn plan <stack-name>". |

---

##### `is_construct` <a name="is_construct" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isConstruct"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.is_construct(
  x: typing.Any
)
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isConstruct.parameter.x"></a>

- *Type:* typing.Any

Any object.

---

##### `is_terraform_element` <a name="is_terraform_element" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformElement"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.is_terraform_element(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformElement.parameter.x"></a>

- *Type:* typing.Any

---

##### `is_terraform_resource` <a name="is_terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformResource"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.is_terraform_resource(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformResource.parameter.x"></a>

- *Type:* typing.Any

---

##### `generate_config_for_import` <a name="generate_config_for_import" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generate_config_for_import(
  scope: Construct,
  import_to_id: str,
  import_from_id: str,
  provider: TerraformProvider = None
)
```

Generates CDKTN code for importing a NotificationIntegrationInboundGcpPubsub resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `import_to_id`<sup>Required</sup> <a name="import_to_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.importToId"></a>

- *Type:* str

The construct id used in the generated config for the NotificationIntegrationInboundGcpPubsub to import.

---

###### `import_from_id`<sup>Required</sup> <a name="import_from_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.importFromId"></a>

- *Type:* str

The id of the existing NotificationIntegrationInboundGcpPubsub that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationInboundGcpPubsub to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.cdktfStack">cdktf_stack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.friendlyUniqueId">friendly_unique_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformMetaArguments">terraform_meta_arguments</a></code> | <code>typing.Mapping[typing.Any]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformResourceType">terraform_resource_type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformGeneratorMetadata">terraform_generator_metadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.dependsOn">depends_on</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.describeOutput">describe_output</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList">NotificationIntegrationInboundGcpPubsubDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fullyQualifiedName">fully_qualified_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.notificationProvider">notification_provider</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.showOutput">show_output</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList">NotificationIntegrationInboundGcpPubsubShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.commentInput">comment_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabledInput">enabled_input</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionNameInput">gcp_pubsub_subscription_name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.nameInput">name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeoutsInput">timeouts_input</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionName">gcp_pubsub_subscription_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.name">name</a></code> | <code>str</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.node"></a>

```python
node: Node
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktf_stack`<sup>Required</sup> <a name="cdktf_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.cdktfStack"></a>

```python
cdktf_stack: TerraformStack
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `friendly_unique_id`<sup>Required</sup> <a name="friendly_unique_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.friendlyUniqueId"></a>

```python
friendly_unique_id: str
```

- *Type:* str

---

##### `terraform_meta_arguments`<sup>Required</sup> <a name="terraform_meta_arguments" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformMetaArguments"></a>

```python
terraform_meta_arguments: typing.Mapping[typing.Any]
```

- *Type:* typing.Mapping[typing.Any]

---

##### `terraform_resource_type`<sup>Required</sup> <a name="terraform_resource_type" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformResourceType"></a>

```python
terraform_resource_type: str
```

- *Type:* str

---

##### `terraform_generator_metadata`<sup>Optional</sup> <a name="terraform_generator_metadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformGeneratorMetadata"></a>

```python
terraform_generator_metadata: TerraformProviderGeneratorMetadata
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.dependsOn"></a>

```python
depends_on: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `describe_output`<sup>Required</sup> <a name="describe_output" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.describeOutput"></a>

```python
describe_output: NotificationIntegrationInboundGcpPubsubDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList">NotificationIntegrationInboundGcpPubsubDescribeOutputList</a>

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `fully_qualified_name`<sup>Required</sup> <a name="fully_qualified_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fullyQualifiedName"></a>

```python
fully_qualified_name: str
```

- *Type:* str

---

##### `notification_provider`<sup>Required</sup> <a name="notification_provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.notificationProvider"></a>

```python
notification_provider: str
```

- *Type:* str

---

##### `show_output`<sup>Required</sup> <a name="show_output" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.showOutput"></a>

```python
show_output: NotificationIntegrationInboundGcpPubsubShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList">NotificationIntegrationInboundGcpPubsubShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeouts"></a>

```python
timeouts: NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference</a>

---

##### `comment_input`<sup>Optional</sup> <a name="comment_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.commentInput"></a>

```python
comment_input: str
```

- *Type:* str

---

##### `enabled_input`<sup>Optional</sup> <a name="enabled_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabledInput"></a>

```python
enabled_input: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `gcp_pubsub_subscription_name_input`<sup>Optional</sup> <a name="gcp_pubsub_subscription_name_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionNameInput"></a>

```python
gcp_pubsub_subscription_name_input: str
```

- *Type:* str

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `name_input`<sup>Optional</sup> <a name="name_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.nameInput"></a>

```python
name_input: str
```

- *Type:* str

---

##### `timeouts_input`<sup>Optional</sup> <a name="timeouts_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeoutsInput"></a>

```python
timeouts_input: IResolvable | NotificationIntegrationInboundGcpPubsubTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabled"></a>

```python
enabled: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `gcp_pubsub_subscription_name`<sup>Required</sup> <a name="gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionName"></a>

```python
gcp_pubsub_subscription_name: str
```

- *Type:* str

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.name"></a>

```python
name: str
```

- *Type:* str

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.tfResourceType">tfResourceType</a></code> | <code>str</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.tfResourceType"></a>

```python
tfResourceType: str
```

- *Type:* str

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationInboundGcpPubsubConfig <a name="NotificationIntegrationInboundGcpPubsubConfig" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig(
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  enabled: bool | IResolvable,
  gcp_pubsub_subscription_name: str,
  name: str,
  comment: str = None,
  id: str = None,
  timeouts: NotificationIntegrationInboundGcpPubsubTimeouts = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.gcpPubsubSubscriptionName">gcp_pubsub_subscription_name</a></code> | <code>str</code> | Specifies the ID of the Pub/Sub topic subscription that Snowflake reads the event messages from. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.name">name</a></code> | <code>str</code> | Specifies the identifier for the notification integration inbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.comment">comment</a></code> | <code>str</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#id \| NotificationIntegrationInboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.dependsOn"></a>

```python
depends_on: typing.List[ITerraformDependable]
```

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.enabled"></a>

```python
enabled: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#enabled | NotificationIntegrationInboundGcpPubsub#enabled}

---

##### `gcp_pubsub_subscription_name`<sup>Required</sup> <a name="gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.gcpPubsubSubscriptionName"></a>

```python
gcp_pubsub_subscription_name: str
```

- *Type:* str

Specifies the ID of the Pub/Sub topic subscription that Snowflake reads the event messages from.

One integration supports one subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#gcp_pubsub_subscription_name | NotificationIntegrationInboundGcpPubsub#gcp_pubsub_subscription_name}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.name"></a>

```python
name: str
```

- *Type:* str

Specifies the identifier for the notification integration inbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#name | NotificationIntegrationInboundGcpPubsub#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.comment"></a>

```python
comment: str
```

- *Type:* str

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#comment | NotificationIntegrationInboundGcpPubsub#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.id"></a>

```python
id: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#id | NotificationIntegrationInboundGcpPubsub#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.timeouts"></a>

```python
timeouts: NotificationIntegrationInboundGcpPubsubTimeouts
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#timeouts | NotificationIntegrationInboundGcpPubsub#timeouts}

---

### NotificationIntegrationInboundGcpPubsubDescribeOutput <a name="NotificationIntegrationInboundGcpPubsubDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput()
```


### NotificationIntegrationInboundGcpPubsubShowOutput <a name="NotificationIntegrationInboundGcpPubsubShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput()
```


### NotificationIntegrationInboundGcpPubsubTimeouts <a name="NotificationIntegrationInboundGcpPubsubTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.create">create</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#create \| NotificationIntegrationInboundGcpPubsub#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.delete">delete</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#delete \| NotificationIntegrationInboundGcpPubsub#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.read">read</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#read \| NotificationIntegrationInboundGcpPubsub#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.update">update</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#update \| NotificationIntegrationInboundGcpPubsub#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.create"></a>

```python
create: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#create | NotificationIntegrationInboundGcpPubsub#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.delete"></a>

```python
delete: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#delete | NotificationIntegrationInboundGcpPubsub#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.read"></a>

```python
read: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#read | NotificationIntegrationInboundGcpPubsub#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.update"></a>

```python
update: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#update | NotificationIntegrationInboundGcpPubsub#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationInboundGcpPubsubDescribeOutputList <a name="NotificationIntegrationInboundGcpPubsubDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference <a name="NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount">gcp_pubsub_service_account</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubSubscriptionName">gcp_pubsub_subscription_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider">notification_provider</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput">NotificationIntegrationInboundGcpPubsubDescribeOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `gcp_pubsub_service_account`<sup>Required</sup> <a name="gcp_pubsub_service_account" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```python
gcp_pubsub_service_account: str
```

- *Type:* str

---

##### `gcp_pubsub_subscription_name`<sup>Required</sup> <a name="gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubSubscriptionName"></a>

```python
gcp_pubsub_subscription_name: str
```

- *Type:* str

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `notification_provider`<sup>Required</sup> <a name="notification_provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider"></a>

```python
notification_provider: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.internalValue"></a>

```python
internal_value: NotificationIntegrationInboundGcpPubsubDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput">NotificationIntegrationInboundGcpPubsubDescribeOutput</a>

---


### NotificationIntegrationInboundGcpPubsubShowOutputList <a name="NotificationIntegrationInboundGcpPubsubShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationInboundGcpPubsubShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### NotificationIntegrationInboundGcpPubsubShowOutputOutputReference <a name="NotificationIntegrationInboundGcpPubsubShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.category">category</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.createdOn">created_on</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.type">type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput">NotificationIntegrationInboundGcpPubsubShowOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.category"></a>

```python
category: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `created_on`<sup>Required</sup> <a name="created_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.createdOn"></a>

```python
created_on: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.type"></a>

```python
type: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.internalValue"></a>

```python
internal_value: NotificationIntegrationInboundGcpPubsubShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput">NotificationIntegrationInboundGcpPubsubShowOutput</a>

---


### NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference <a name="NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_gcp_pubsub

notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetCreate">reset_create</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetDelete">reset_delete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetRead">reset_read</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetUpdate">reset_update</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `reset_create` <a name="reset_create" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetCreate"></a>

```python
def reset_create() -> None
```

##### `reset_delete` <a name="reset_delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetDelete"></a>

```python
def reset_delete() -> None
```

##### `reset_read` <a name="reset_read" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetRead"></a>

```python
def reset_read() -> None
```

##### `reset_update` <a name="reset_update" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetUpdate"></a>

```python
def reset_update() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.createInput">create_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.deleteInput">delete_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.readInput">read_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.updateInput">update_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.create">create</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.delete">delete</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.read">read</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.update">update</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.internalValue">internal_value</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `create_input`<sup>Optional</sup> <a name="create_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.createInput"></a>

```python
create_input: str
```

- *Type:* str

---

##### `delete_input`<sup>Optional</sup> <a name="delete_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.deleteInput"></a>

```python
delete_input: str
```

- *Type:* str

---

##### `read_input`<sup>Optional</sup> <a name="read_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.readInput"></a>

```python
read_input: str
```

- *Type:* str

---

##### `update_input`<sup>Optional</sup> <a name="update_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.updateInput"></a>

```python
update_input: str
```

- *Type:* str

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.create"></a>

```python
create: str
```

- *Type:* str

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.delete"></a>

```python
delete: str
```

- *Type:* str

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.read"></a>

```python
read: str
```

- *Type:* str

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.update"></a>

```python
update: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.internalValue"></a>

```python
internal_value: IResolvable | NotificationIntegrationInboundGcpPubsubTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

---



