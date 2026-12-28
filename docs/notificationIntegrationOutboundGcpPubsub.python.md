# `notificationIntegrationOutboundGcpPubsub` Submodule <a name="`notificationIntegrationOutboundGcpPubsub` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationOutboundGcpPubsub <a name="NotificationIntegrationOutboundGcpPubsub" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub | snowflake_notification_integration_outbound_gcp_pubsub}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub(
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
  gcp_pubsub_topic_name: str,
  name: str,
  comment: str = None,
  id: str = None,
  timeouts: NotificationIntegrationOutboundGcpPubsubTimeouts = None
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id">id</a></code> | <code>str</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.gcpPubsubTopicName">gcp_pubsub_topic_name</a></code> | <code>str</code> | Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.name">name</a></code> | <code>str</code> | Specifies the identifier for the notification integration outbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.comment">comment</a></code> | <code>str</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id \| NotificationIntegrationOutboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* str

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.connection"></a>

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.count"></a>

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.dependsOn"></a>

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.forEach"></a>

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.lifecycle"></a>

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.provisioners"></a>

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.enabled"></a>

- *Type:* bool | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#enabled | NotificationIntegrationOutboundGcpPubsub#enabled}

---

##### `gcp_pubsub_topic_name`<sup>Required</sup> <a name="gcp_pubsub_topic_name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.gcpPubsubTopicName"></a>

- *Type:* str

Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#gcp_pubsub_topic_name | NotificationIntegrationOutboundGcpPubsub#gcp_pubsub_topic_name}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.name"></a>

- *Type:* str

Specifies the identifier for the notification integration outbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#name | NotificationIntegrationOutboundGcpPubsub#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.comment"></a>

- *Type:* str

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#comment | NotificationIntegrationOutboundGcpPubsub#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* str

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
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toString">to_string</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride">add_override</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId">override_logical_id</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetOverrideLogicalId">reset_override_logical_id</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toHclTerraform">to_hcl_terraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toMetadata">to_metadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toTerraform">to_terraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn">add_depends_on</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget">add_move_target</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.hasResourceMove">has_resource_move</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom">import_from</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn">instance_fqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId">move_from_id</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo">move_to</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId">move_to_id</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts">put_timeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetComment">reset_comment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetId">reset_id</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetTimeouts">reset_timeouts</a></code> | *No description.* |

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toString"></a>

```python
def to_string() -> str
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with"></a>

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

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with.parameter.mixins"></a>

- *Type:* *constructs.IMixin

The mixins to apply.

---

##### `add_override` <a name="add_override" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride"></a>

```python
def add_override(
  path: str,
  value: typing.Any
) -> None
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride.parameter.path"></a>

- *Type:* str

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride.parameter.value"></a>

- *Type:* typing.Any

---

##### `override_logical_id` <a name="override_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId"></a>

```python
def override_logical_id(
  new_logical_id: str
) -> None
```

Overrides the auto-generated logical ID with a specific ID.

###### `new_logical_id`<sup>Required</sup> <a name="new_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* str

The new logical ID to use for this stack element.

---

##### `reset_override_logical_id` <a name="reset_override_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetOverrideLogicalId"></a>

```python
def reset_override_logical_id() -> None
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `to_hcl_terraform` <a name="to_hcl_terraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toHclTerraform"></a>

```python
def to_hcl_terraform() -> typing.Any
```

##### `to_metadata` <a name="to_metadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toMetadata"></a>

```python
def to_metadata() -> typing.Any
```

##### `to_terraform` <a name="to_terraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toTerraform"></a>

```python
def to_terraform() -> typing.Any
```

Adds this resource to the terraform JSON output.

##### `add_depends_on` <a name="add_depends_on" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn"></a>

```python
def add_depends_on(
  dependency: ITerraformDependable
) -> None
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `add_move_target` <a name="add_move_target" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget"></a>

```python
def add_move_target(
  move_target: str
) -> None
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget.parameter.moveTarget"></a>

- *Type:* str

The string move target that will correspond to this resource.

---

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `has_resource_move` <a name="has_resource_move" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.hasResourceMove"></a>

```python
def has_resource_move() -> TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `import_from` <a name="import_from" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom"></a>

```python
def import_from(
  id: str,
  provider: TerraformProvider = None
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom.parameter.id"></a>

- *Type:* str

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instance_fqn` <a name="instance_fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn"></a>

```python
def instance_fqn(
  key: str | typing.Union[int, float]
) -> str
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn.parameter.key"></a>

- *Type:* str | typing.Union[int, float]

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `move_from_id` <a name="move_from_id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId"></a>

```python
def move_from_id(
  id: str
) -> None
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId.parameter.id"></a>

- *Type:* str

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `move_to` <a name="move_to" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo"></a>

```python
def move_to(
  move_target: str,
  index: str | typing.Union[int, float] = None
) -> None
```

Moves this resource to the target resource given by moveTarget.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo.parameter.moveTarget"></a>

- *Type:* str

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo.parameter.index"></a>

- *Type:* str | typing.Union[int, float]

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `move_to_id` <a name="move_to_id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId"></a>

```python
def move_to_id(
  id: str
) -> None
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId.parameter.id"></a>

- *Type:* str

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `put_timeouts` <a name="put_timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts"></a>

```python
def put_timeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
) -> None
```

###### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts.parameter.create"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#create | NotificationIntegrationOutboundGcpPubsub#create}.

---

###### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts.parameter.delete"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#delete | NotificationIntegrationOutboundGcpPubsub#delete}.

---

###### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts.parameter.read"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#read | NotificationIntegrationOutboundGcpPubsub#read}.

---

###### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts.parameter.update"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#update | NotificationIntegrationOutboundGcpPubsub#update}.

---

##### `reset_comment` <a name="reset_comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetComment"></a>

```python
def reset_comment() -> None
```

##### `reset_id` <a name="reset_id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetId"></a>

```python
def reset_id() -> None
```

##### `reset_timeouts` <a name="reset_timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetTimeouts"></a>

```python
def reset_timeouts() -> None
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct">is_construct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement">is_terraform_element</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource">is_terraform_resource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport">generate_config_for_import</a></code> | Generates CDKTN code for importing a NotificationIntegrationOutboundGcpPubsub resource upon running "cdktn plan <stack-name>". |

---

##### `is_construct` <a name="is_construct" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.is_construct(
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct.parameter.x"></a>

- *Type:* typing.Any

Any object.

---

##### `is_terraform_element` <a name="is_terraform_element" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.is_terraform_element(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement.parameter.x"></a>

- *Type:* typing.Any

---

##### `is_terraform_resource` <a name="is_terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.is_terraform_resource(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource.parameter.x"></a>

- *Type:* typing.Any

---

##### `generate_config_for_import` <a name="generate_config_for_import" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generate_config_for_import(
  scope: Construct,
  import_to_id: str,
  import_from_id: str,
  provider: TerraformProvider = None
)
```

Generates CDKTN code for importing a NotificationIntegrationOutboundGcpPubsub resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `import_to_id`<sup>Required</sup> <a name="import_to_id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.importToId"></a>

- *Type:* str

The construct id used in the generated config for the NotificationIntegrationOutboundGcpPubsub to import.

---

###### `import_from_id`<sup>Required</sup> <a name="import_from_id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.importFromId"></a>

- *Type:* str

The id of the existing NotificationIntegrationOutboundGcpPubsub that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationOutboundGcpPubsub to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.cdktfStack">cdktf_stack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.friendlyUniqueId">friendly_unique_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformMetaArguments">terraform_meta_arguments</a></code> | <code>typing.Mapping[typing.Any]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformResourceType">terraform_resource_type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformGeneratorMetadata">terraform_generator_metadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.dependsOn">depends_on</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.describeOutput">describe_output</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList">NotificationIntegrationOutboundGcpPubsubDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fullyQualifiedName">fully_qualified_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.notificationProvider">notification_provider</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.showOutput">show_output</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList">NotificationIntegrationOutboundGcpPubsubShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.commentInput">comment_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabledInput">enabled_input</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicNameInput">gcp_pubsub_topic_name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.nameInput">name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeoutsInput">timeouts_input</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicName">gcp_pubsub_topic_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.name">name</a></code> | <code>str</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.node"></a>

```python
node: Node
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktf_stack`<sup>Required</sup> <a name="cdktf_stack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.cdktfStack"></a>

```python
cdktf_stack: TerraformStack
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `friendly_unique_id`<sup>Required</sup> <a name="friendly_unique_id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.friendlyUniqueId"></a>

```python
friendly_unique_id: str
```

- *Type:* str

---

##### `terraform_meta_arguments`<sup>Required</sup> <a name="terraform_meta_arguments" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformMetaArguments"></a>

```python
terraform_meta_arguments: typing.Mapping[typing.Any]
```

- *Type:* typing.Mapping[typing.Any]

---

##### `terraform_resource_type`<sup>Required</sup> <a name="terraform_resource_type" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformResourceType"></a>

```python
terraform_resource_type: str
```

- *Type:* str

---

##### `terraform_generator_metadata`<sup>Optional</sup> <a name="terraform_generator_metadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformGeneratorMetadata"></a>

```python
terraform_generator_metadata: TerraformProviderGeneratorMetadata
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.dependsOn"></a>

```python
depends_on: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `describe_output`<sup>Required</sup> <a name="describe_output" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.describeOutput"></a>

```python
describe_output: NotificationIntegrationOutboundGcpPubsubDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList">NotificationIntegrationOutboundGcpPubsubDescribeOutputList</a>

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `fully_qualified_name`<sup>Required</sup> <a name="fully_qualified_name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fullyQualifiedName"></a>

```python
fully_qualified_name: str
```

- *Type:* str

---

##### `notification_provider`<sup>Required</sup> <a name="notification_provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.notificationProvider"></a>

```python
notification_provider: str
```

- *Type:* str

---

##### `show_output`<sup>Required</sup> <a name="show_output" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.showOutput"></a>

```python
show_output: NotificationIntegrationOutboundGcpPubsubShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList">NotificationIntegrationOutboundGcpPubsubShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeouts"></a>

```python
timeouts: NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference</a>

---

##### `comment_input`<sup>Optional</sup> <a name="comment_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.commentInput"></a>

```python
comment_input: str
```

- *Type:* str

---

##### `enabled_input`<sup>Optional</sup> <a name="enabled_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabledInput"></a>

```python
enabled_input: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `gcp_pubsub_topic_name_input`<sup>Optional</sup> <a name="gcp_pubsub_topic_name_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicNameInput"></a>

```python
gcp_pubsub_topic_name_input: str
```

- *Type:* str

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `name_input`<sup>Optional</sup> <a name="name_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.nameInput"></a>

```python
name_input: str
```

- *Type:* str

---

##### `timeouts_input`<sup>Optional</sup> <a name="timeouts_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeoutsInput"></a>

```python
timeouts_input: IResolvable | NotificationIntegrationOutboundGcpPubsubTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabled"></a>

```python
enabled: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `gcp_pubsub_topic_name`<sup>Required</sup> <a name="gcp_pubsub_topic_name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicName"></a>

```python
gcp_pubsub_topic_name: str
```

- *Type:* str

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.name"></a>

```python
name: str
```

- *Type:* str

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.tfResourceType">tfResourceType</a></code> | <code>str</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.tfResourceType"></a>

```python
tfResourceType: str
```

- *Type:* str

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationOutboundGcpPubsubConfig <a name="NotificationIntegrationOutboundGcpPubsubConfig" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig(
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  enabled: bool | IResolvable,
  gcp_pubsub_topic_name: str,
  name: str,
  comment: str = None,
  id: str = None,
  timeouts: NotificationIntegrationOutboundGcpPubsubTimeouts = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.gcpPubsubTopicName">gcp_pubsub_topic_name</a></code> | <code>str</code> | Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.name">name</a></code> | <code>str</code> | Specifies the identifier for the notification integration outbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.comment">comment</a></code> | <code>str</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id \| NotificationIntegrationOutboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.dependsOn"></a>

```python
depends_on: typing.List[ITerraformDependable]
```

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.enabled"></a>

```python
enabled: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#enabled | NotificationIntegrationOutboundGcpPubsub#enabled}

---

##### `gcp_pubsub_topic_name`<sup>Required</sup> <a name="gcp_pubsub_topic_name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.gcpPubsubTopicName"></a>

```python
gcp_pubsub_topic_name: str
```

- *Type:* str

Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#gcp_pubsub_topic_name | NotificationIntegrationOutboundGcpPubsub#gcp_pubsub_topic_name}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.name"></a>

```python
name: str
```

- *Type:* str

Specifies the identifier for the notification integration outbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#name | NotificationIntegrationOutboundGcpPubsub#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.comment"></a>

```python
comment: str
```

- *Type:* str

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#comment | NotificationIntegrationOutboundGcpPubsub#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.id"></a>

```python
id: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id | NotificationIntegrationOutboundGcpPubsub#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.timeouts"></a>

```python
timeouts: NotificationIntegrationOutboundGcpPubsubTimeouts
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#timeouts | NotificationIntegrationOutboundGcpPubsub#timeouts}

---

### NotificationIntegrationOutboundGcpPubsubDescribeOutput <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput()
```


### NotificationIntegrationOutboundGcpPubsubShowOutput <a name="NotificationIntegrationOutboundGcpPubsubShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput()
```


### NotificationIntegrationOutboundGcpPubsubTimeouts <a name="NotificationIntegrationOutboundGcpPubsubTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.create">create</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#create \| NotificationIntegrationOutboundGcpPubsub#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.delete">delete</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#delete \| NotificationIntegrationOutboundGcpPubsub#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.read">read</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#read \| NotificationIntegrationOutboundGcpPubsub#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.update">update</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#update \| NotificationIntegrationOutboundGcpPubsub#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.create"></a>

```python
create: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#create | NotificationIntegrationOutboundGcpPubsub#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.delete"></a>

```python
delete: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#delete | NotificationIntegrationOutboundGcpPubsub#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.read"></a>

```python
read: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#read | NotificationIntegrationOutboundGcpPubsub#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.update"></a>

```python
update: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#update | NotificationIntegrationOutboundGcpPubsub#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationOutboundGcpPubsubDescribeOutputList <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount">gcp_pubsub_service_account</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubTopicName">gcp_pubsub_topic_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider">notification_provider</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput">NotificationIntegrationOutboundGcpPubsubDescribeOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `gcp_pubsub_service_account`<sup>Required</sup> <a name="gcp_pubsub_service_account" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```python
gcp_pubsub_service_account: str
```

- *Type:* str

---

##### `gcp_pubsub_topic_name`<sup>Required</sup> <a name="gcp_pubsub_topic_name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubTopicName"></a>

```python
gcp_pubsub_topic_name: str
```

- *Type:* str

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `notification_provider`<sup>Required</sup> <a name="notification_provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider"></a>

```python
notification_provider: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.internalValue"></a>

```python
internal_value: NotificationIntegrationOutboundGcpPubsubDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput">NotificationIntegrationOutboundGcpPubsubDescribeOutput</a>

---


### NotificationIntegrationOutboundGcpPubsubShowOutputList <a name="NotificationIntegrationOutboundGcpPubsubShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference <a name="NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.category">category</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.createdOn">created_on</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.type">type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput">NotificationIntegrationOutboundGcpPubsubShowOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.category"></a>

```python
category: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `created_on`<sup>Required</sup> <a name="created_on" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.createdOn"></a>

```python
created_on: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.type"></a>

```python
type: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.internalValue"></a>

```python
internal_value: NotificationIntegrationOutboundGcpPubsubShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput">NotificationIntegrationOutboundGcpPubsubShowOutput</a>

---


### NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference <a name="NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_outbound_gcp_pubsub

notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetCreate">reset_create</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetDelete">reset_delete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetRead">reset_read</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetUpdate">reset_update</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `reset_create` <a name="reset_create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetCreate"></a>

```python
def reset_create() -> None
```

##### `reset_delete` <a name="reset_delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetDelete"></a>

```python
def reset_delete() -> None
```

##### `reset_read` <a name="reset_read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetRead"></a>

```python
def reset_read() -> None
```

##### `reset_update` <a name="reset_update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetUpdate"></a>

```python
def reset_update() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.createInput">create_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.deleteInput">delete_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.readInput">read_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.updateInput">update_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.create">create</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.delete">delete</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.read">read</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.update">update</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.internalValue">internal_value</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `create_input`<sup>Optional</sup> <a name="create_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.createInput"></a>

```python
create_input: str
```

- *Type:* str

---

##### `delete_input`<sup>Optional</sup> <a name="delete_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.deleteInput"></a>

```python
delete_input: str
```

- *Type:* str

---

##### `read_input`<sup>Optional</sup> <a name="read_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.readInput"></a>

```python
read_input: str
```

- *Type:* str

---

##### `update_input`<sup>Optional</sup> <a name="update_input" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.updateInput"></a>

```python
update_input: str
```

- *Type:* str

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.create"></a>

```python
create: str
```

- *Type:* str

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.delete"></a>

```python
delete: str
```

- *Type:* str

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.read"></a>

```python
read: str
```

- *Type:* str

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.update"></a>

```python
update: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.internalValue"></a>

```python
internal_value: IResolvable | NotificationIntegrationOutboundGcpPubsubTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

---



