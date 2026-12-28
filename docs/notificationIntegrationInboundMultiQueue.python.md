# `notificationIntegrationInboundMultiQueue` Submodule <a name="`notificationIntegrationInboundMultiQueue` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationInboundMultiQueue <a name="NotificationIntegrationInboundMultiQueue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue | snowflake_notification_integration_inbound_multi_queue}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue(
  scope: Construct,
  id: str,
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  active: str,
  enabled: bool | IResolvable,
  name: str,
  queues: IResolvable | typing.List[NotificationIntegrationInboundMultiQueueQueues],
  comment: str = None,
  id: str = None,
  timeouts: NotificationIntegrationInboundMultiQueueTimeouts = None
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id">id</a></code> | <code>str</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.active">active</a></code> | <code>str</code> | Specifies the name of the queue that is active in the current account. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.name">name</a></code> | <code>str</code> | Specifies the identifier for the notification integration inbound multi queue; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.queues">queues</a></code> | <code>cdktn.IResolvable \| typing.List[<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>]</code> | queues block. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.comment">comment</a></code> | <code>str</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#id \| NotificationIntegrationInboundMultiQueue#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | timeouts block. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id"></a>

- *Type:* str

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.connection"></a>

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.count"></a>

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.dependsOn"></a>

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.forEach"></a>

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.lifecycle"></a>

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.provisioners"></a>

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.active"></a>

- *Type:* str

Specifies the name of the queue that is active in the current account.

It has to match the name of one of the `queues`, including the case. Changing it rebinds every auto-ingest pipe that uses the integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#active | NotificationIntegrationInboundMultiQueue#active}

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.enabled"></a>

- *Type:* bool | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#enabled | NotificationIntegrationInboundMultiQueue#enabled}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.name"></a>

- *Type:* str

Specifies the identifier for the notification integration inbound multi queue;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#name | NotificationIntegrationInboundMultiQueue#name}

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.queues"></a>

- *Type:* cdktn.IResolvable | typing.List[<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>]

queues block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#queues | NotificationIntegrationInboundMultiQueue#queues}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.comment"></a>

- *Type:* str

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#comment | NotificationIntegrationInboundMultiQueue#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id"></a>

- *Type:* str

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
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toString">to_string</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride">add_override</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.overrideLogicalId">override_logical_id</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetOverrideLogicalId">reset_override_logical_id</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toHclTerraform">to_hcl_terraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toMetadata">to_metadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toTerraform">to_terraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addDependsOn">add_depends_on</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addMoveTarget">add_move_target</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.hasResourceMove">has_resource_move</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom">import_from</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.instanceFqn">instance_fqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveFromId">move_from_id</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo">move_to</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveToId">move_to_id</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putQueues">put_queues</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts">put_timeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetComment">reset_comment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetId">reset_id</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetTimeouts">reset_timeouts</a></code> | *No description.* |

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toString"></a>

```python
def to_string() -> str
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.with"></a>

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

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.with.parameter.mixins"></a>

- *Type:* *constructs.IMixin

The mixins to apply.

---

##### `add_override` <a name="add_override" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride"></a>

```python
def add_override(
  path: str,
  value: typing.Any
) -> None
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride.parameter.path"></a>

- *Type:* str

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride.parameter.value"></a>

- *Type:* typing.Any

---

##### `override_logical_id` <a name="override_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.overrideLogicalId"></a>

```python
def override_logical_id(
  new_logical_id: str
) -> None
```

Overrides the auto-generated logical ID with a specific ID.

###### `new_logical_id`<sup>Required</sup> <a name="new_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* str

The new logical ID to use for this stack element.

---

##### `reset_override_logical_id` <a name="reset_override_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetOverrideLogicalId"></a>

```python
def reset_override_logical_id() -> None
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `to_hcl_terraform` <a name="to_hcl_terraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toHclTerraform"></a>

```python
def to_hcl_terraform() -> typing.Any
```

##### `to_metadata` <a name="to_metadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toMetadata"></a>

```python
def to_metadata() -> typing.Any
```

##### `to_terraform` <a name="to_terraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toTerraform"></a>

```python
def to_terraform() -> typing.Any
```

Adds this resource to the terraform JSON output.

##### `add_depends_on` <a name="add_depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addDependsOn"></a>

```python
def add_depends_on(
  dependency: ITerraformDependable
) -> None
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `add_move_target` <a name="add_move_target" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addMoveTarget"></a>

```python
def add_move_target(
  move_target: str
) -> None
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addMoveTarget.parameter.moveTarget"></a>

- *Type:* str

The string move target that will correspond to this resource.

---

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `has_resource_move` <a name="has_resource_move" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.hasResourceMove"></a>

```python
def has_resource_move() -> TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `import_from` <a name="import_from" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom"></a>

```python
def import_from(
  id: str,
  provider: TerraformProvider = None
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom.parameter.id"></a>

- *Type:* str

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instance_fqn` <a name="instance_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.instanceFqn"></a>

```python
def instance_fqn(
  key: str | typing.Union[int, float]
) -> str
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.instanceFqn.parameter.key"></a>

- *Type:* str | typing.Union[int, float]

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `move_from_id` <a name="move_from_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveFromId"></a>

```python
def move_from_id(
  id: str
) -> None
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveFromId.parameter.id"></a>

- *Type:* str

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `move_to` <a name="move_to" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo"></a>

```python
def move_to(
  move_target: str,
  index: str | typing.Union[int, float] = None
) -> None
```

Moves this resource to the target resource given by moveTarget.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo.parameter.moveTarget"></a>

- *Type:* str

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo.parameter.index"></a>

- *Type:* str | typing.Union[int, float]

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `move_to_id` <a name="move_to_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveToId"></a>

```python
def move_to_id(
  id: str
) -> None
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveToId.parameter.id"></a>

- *Type:* str

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `put_queues` <a name="put_queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putQueues"></a>

```python
def put_queues(
  value: IResolvable | typing.List[NotificationIntegrationInboundMultiQueueQueues]
) -> None
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putQueues.parameter.value"></a>

- *Type:* cdktn.IResolvable | typing.List[<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>]

---

##### `put_timeouts` <a name="put_timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts"></a>

```python
def put_timeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
) -> None
```

###### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts.parameter.create"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#create | NotificationIntegrationInboundMultiQueue#create}.

---

###### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts.parameter.delete"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#delete | NotificationIntegrationInboundMultiQueue#delete}.

---

###### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts.parameter.read"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#read | NotificationIntegrationInboundMultiQueue#read}.

---

###### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts.parameter.update"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#update | NotificationIntegrationInboundMultiQueue#update}.

---

##### `reset_comment` <a name="reset_comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetComment"></a>

```python
def reset_comment() -> None
```

##### `reset_id` <a name="reset_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetId"></a>

```python
def reset_id() -> None
```

##### `reset_timeouts` <a name="reset_timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetTimeouts"></a>

```python
def reset_timeouts() -> None
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct">is_construct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement">is_terraform_element</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource">is_terraform_resource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport">generate_config_for_import</a></code> | Generates CDKTN code for importing a NotificationIntegrationInboundMultiQueue resource upon running "cdktn plan <stack-name>". |

---

##### `is_construct` <a name="is_construct" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.is_construct(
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct.parameter.x"></a>

- *Type:* typing.Any

Any object.

---

##### `is_terraform_element` <a name="is_terraform_element" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.is_terraform_element(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement.parameter.x"></a>

- *Type:* typing.Any

---

##### `is_terraform_resource` <a name="is_terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.is_terraform_resource(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource.parameter.x"></a>

- *Type:* typing.Any

---

##### `generate_config_for_import` <a name="generate_config_for_import" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generate_config_for_import(
  scope: Construct,
  import_to_id: str,
  import_from_id: str,
  provider: TerraformProvider = None
)
```

Generates CDKTN code for importing a NotificationIntegrationInboundMultiQueue resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `import_to_id`<sup>Required</sup> <a name="import_to_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.importToId"></a>

- *Type:* str

The construct id used in the generated config for the NotificationIntegrationInboundMultiQueue to import.

---

###### `import_from_id`<sup>Required</sup> <a name="import_from_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.importFromId"></a>

- *Type:* str

The id of the existing NotificationIntegrationInboundMultiQueue that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationInboundMultiQueue to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.cdktfStack">cdktf_stack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.friendlyUniqueId">friendly_unique_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformMetaArguments">terraform_meta_arguments</a></code> | <code>typing.Mapping[typing.Any]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformResourceType">terraform_resource_type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformGeneratorMetadata">terraform_generator_metadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.dependsOn">depends_on</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.describeOutput">describe_output</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList">NotificationIntegrationInboundMultiQueueDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fullyQualifiedName">fully_qualified_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queues">queues</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList">NotificationIntegrationInboundMultiQueueQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.showOutput">show_output</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList">NotificationIntegrationInboundMultiQueueShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference">NotificationIntegrationInboundMultiQueueTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.activeInput">active_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.commentInput">comment_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabledInput">enabled_input</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.nameInput">name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queuesInput">queues_input</a></code> | <code>cdktn.IResolvable \| typing.List[<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeoutsInput">timeouts_input</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.active">active</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.name">name</a></code> | <code>str</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.node"></a>

```python
node: Node
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktf_stack`<sup>Required</sup> <a name="cdktf_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.cdktfStack"></a>

```python
cdktf_stack: TerraformStack
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `friendly_unique_id`<sup>Required</sup> <a name="friendly_unique_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.friendlyUniqueId"></a>

```python
friendly_unique_id: str
```

- *Type:* str

---

##### `terraform_meta_arguments`<sup>Required</sup> <a name="terraform_meta_arguments" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformMetaArguments"></a>

```python
terraform_meta_arguments: typing.Mapping[typing.Any]
```

- *Type:* typing.Mapping[typing.Any]

---

##### `terraform_resource_type`<sup>Required</sup> <a name="terraform_resource_type" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformResourceType"></a>

```python
terraform_resource_type: str
```

- *Type:* str

---

##### `terraform_generator_metadata`<sup>Optional</sup> <a name="terraform_generator_metadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformGeneratorMetadata"></a>

```python
terraform_generator_metadata: TerraformProviderGeneratorMetadata
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.dependsOn"></a>

```python
depends_on: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `describe_output`<sup>Required</sup> <a name="describe_output" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.describeOutput"></a>

```python
describe_output: NotificationIntegrationInboundMultiQueueDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList">NotificationIntegrationInboundMultiQueueDescribeOutputList</a>

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `fully_qualified_name`<sup>Required</sup> <a name="fully_qualified_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fullyQualifiedName"></a>

```python
fully_qualified_name: str
```

- *Type:* str

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queues"></a>

```python
queues: NotificationIntegrationInboundMultiQueueQueuesList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList">NotificationIntegrationInboundMultiQueueQueuesList</a>

---

##### `show_output`<sup>Required</sup> <a name="show_output" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.showOutput"></a>

```python
show_output: NotificationIntegrationInboundMultiQueueShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList">NotificationIntegrationInboundMultiQueueShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeouts"></a>

```python
timeouts: NotificationIntegrationInboundMultiQueueTimeoutsOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference">NotificationIntegrationInboundMultiQueueTimeoutsOutputReference</a>

---

##### `active_input`<sup>Optional</sup> <a name="active_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.activeInput"></a>

```python
active_input: str
```

- *Type:* str

---

##### `comment_input`<sup>Optional</sup> <a name="comment_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.commentInput"></a>

```python
comment_input: str
```

- *Type:* str

---

##### `enabled_input`<sup>Optional</sup> <a name="enabled_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabledInput"></a>

```python
enabled_input: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `name_input`<sup>Optional</sup> <a name="name_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.nameInput"></a>

```python
name_input: str
```

- *Type:* str

---

##### `queues_input`<sup>Optional</sup> <a name="queues_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queuesInput"></a>

```python
queues_input: IResolvable | typing.List[NotificationIntegrationInboundMultiQueueQueues]
```

- *Type:* cdktn.IResolvable | typing.List[<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>]

---

##### `timeouts_input`<sup>Optional</sup> <a name="timeouts_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeoutsInput"></a>

```python
timeouts_input: IResolvable | NotificationIntegrationInboundMultiQueueTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.active"></a>

```python
active: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabled"></a>

```python
enabled: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.name"></a>

```python
name: str
```

- *Type:* str

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.tfResourceType">tfResourceType</a></code> | <code>str</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.tfResourceType"></a>

```python
tfResourceType: str
```

- *Type:* str

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationInboundMultiQueueConfig <a name="NotificationIntegrationInboundMultiQueueConfig" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig(
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  active: str,
  enabled: bool | IResolvable,
  name: str,
  queues: IResolvable | typing.List[NotificationIntegrationInboundMultiQueueQueues],
  comment: str = None,
  id: str = None,
  timeouts: NotificationIntegrationInboundMultiQueueTimeouts = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.active">active</a></code> | <code>str</code> | Specifies the name of the queue that is active in the current account. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.name">name</a></code> | <code>str</code> | Specifies the identifier for the notification integration inbound multi queue; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.queues">queues</a></code> | <code>cdktn.IResolvable \| typing.List[<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>]</code> | queues block. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.comment">comment</a></code> | <code>str</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#id \| NotificationIntegrationInboundMultiQueue#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | timeouts block. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.dependsOn"></a>

```python
depends_on: typing.List[ITerraformDependable]
```

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.active"></a>

```python
active: str
```

- *Type:* str

Specifies the name of the queue that is active in the current account.

It has to match the name of one of the `queues`, including the case. Changing it rebinds every auto-ingest pipe that uses the integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#active | NotificationIntegrationInboundMultiQueue#active}

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.enabled"></a>

```python
enabled: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#enabled | NotificationIntegrationInboundMultiQueue#enabled}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.name"></a>

```python
name: str
```

- *Type:* str

Specifies the identifier for the notification integration inbound multi queue;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#name | NotificationIntegrationInboundMultiQueue#name}

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.queues"></a>

```python
queues: IResolvable | typing.List[NotificationIntegrationInboundMultiQueueQueues]
```

- *Type:* cdktn.IResolvable | typing.List[<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>]

queues block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#queues | NotificationIntegrationInboundMultiQueue#queues}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.comment"></a>

```python
comment: str
```

- *Type:* str

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#comment | NotificationIntegrationInboundMultiQueue#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.id"></a>

```python
id: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#id | NotificationIntegrationInboundMultiQueue#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.timeouts"></a>

```python
timeouts: NotificationIntegrationInboundMultiQueueTimeouts
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#timeouts | NotificationIntegrationInboundMultiQueue#timeouts}

---

### NotificationIntegrationInboundMultiQueueDescribeOutput <a name="NotificationIntegrationInboundMultiQueueDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput()
```


### NotificationIntegrationInboundMultiQueueDescribeOutputQueues <a name="NotificationIntegrationInboundMultiQueueDescribeOutputQueues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues()
```


### NotificationIntegrationInboundMultiQueueQueues <a name="NotificationIntegrationInboundMultiQueueQueues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues(
  name: str,
  aws_sns_topic_arn: str = None,
  azure_storage_queue_primary_uri: str = None,
  azure_tenant_id: str = None,
  gcp_pubsub_subscription_name: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.name">name</a></code> | <code>str</code> | Specifies the name of the queue. `active` refers to it. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.awsSnsTopicArn">aws_sns_topic_arn</a></code> | <code>str</code> | Specifies the ARN of the Amazon SNS topic that receives the S3 event notifications. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureStorageQueuePrimaryUri">azure_storage_queue_primary_uri</a></code> | <code>str</code> | Specifies the URL of the Azure Queue Storage queue. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureTenantId">azure_tenant_id</a></code> | <code>str</code> | Specifies the ID of the Microsoft Entra ID tenant. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.gcpPubsubSubscriptionName">gcp_pubsub_subscription_name</a></code> | <code>str</code> | Specifies the ID of the Pub/Sub subscription. |

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.name"></a>

```python
name: str
```

- *Type:* str

Specifies the name of the queue. `active` refers to it.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#name | NotificationIntegrationInboundMultiQueue#name}

---

##### `aws_sns_topic_arn`<sup>Optional</sup> <a name="aws_sns_topic_arn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.awsSnsTopicArn"></a>

```python
aws_sns_topic_arn: str
```

- *Type:* str

Specifies the ARN of the Amazon SNS topic that receives the S3 event notifications.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#aws_sns_topic_arn | NotificationIntegrationInboundMultiQueue#aws_sns_topic_arn}

---

##### `azure_storage_queue_primary_uri`<sup>Optional</sup> <a name="azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureStorageQueuePrimaryUri"></a>

```python
azure_storage_queue_primary_uri: str
```

- *Type:* str

Specifies the URL of the Azure Queue Storage queue.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#azure_storage_queue_primary_uri | NotificationIntegrationInboundMultiQueue#azure_storage_queue_primary_uri}

---

##### `azure_tenant_id`<sup>Optional</sup> <a name="azure_tenant_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureTenantId"></a>

```python
azure_tenant_id: str
```

- *Type:* str

Specifies the ID of the Microsoft Entra ID tenant.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#azure_tenant_id | NotificationIntegrationInboundMultiQueue#azure_tenant_id}

---

##### `gcp_pubsub_subscription_name`<sup>Optional</sup> <a name="gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.gcpPubsubSubscriptionName"></a>

```python
gcp_pubsub_subscription_name: str
```

- *Type:* str

Specifies the ID of the Pub/Sub subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#gcp_pubsub_subscription_name | NotificationIntegrationInboundMultiQueue#gcp_pubsub_subscription_name}

---

### NotificationIntegrationInboundMultiQueueShowOutput <a name="NotificationIntegrationInboundMultiQueueShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput()
```


### NotificationIntegrationInboundMultiQueueTimeouts <a name="NotificationIntegrationInboundMultiQueueTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.create">create</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#create \| NotificationIntegrationInboundMultiQueue#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.delete">delete</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#delete \| NotificationIntegrationInboundMultiQueue#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.read">read</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#read \| NotificationIntegrationInboundMultiQueue#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.update">update</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#update \| NotificationIntegrationInboundMultiQueue#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.create"></a>

```python
create: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#create | NotificationIntegrationInboundMultiQueue#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.delete"></a>

```python
delete: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#delete | NotificationIntegrationInboundMultiQueue#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.read"></a>

```python
read: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#read | NotificationIntegrationInboundMultiQueue#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.update"></a>

```python
update: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#update | NotificationIntegrationInboundMultiQueue#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationInboundMultiQueueDescribeOutputList <a name="NotificationIntegrationInboundMultiQueueDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference <a name="NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.active">active</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.queues">queues</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList">NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput">NotificationIntegrationInboundMultiQueueDescribeOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.active"></a>

```python
active: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.queues"></a>

```python
queues: NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList">NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList</a>

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.internalValue"></a>

```python
internal_value: NotificationIntegrationInboundMultiQueueDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput">NotificationIntegrationInboundMultiQueueDescribeOutput</a>

---


### NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList <a name="NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference <a name="NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.awsSnsTopicArn">aws_sns_topic_arn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureConsentUrl">azure_consent_url</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName">azure_multi_tenant_app_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri">azure_storage_queue_primary_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureTenantId">azure_tenant_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount">gcp_pubsub_service_account</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName">gcp_pubsub_subscription_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.notificationProvider">notification_provider</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint">use_privatelink_endpoint</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues">NotificationIntegrationInboundMultiQueueDescribeOutputQueues</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `aws_sns_topic_arn`<sup>Required</sup> <a name="aws_sns_topic_arn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.awsSnsTopicArn"></a>

```python
aws_sns_topic_arn: str
```

- *Type:* str

---

##### `azure_consent_url`<sup>Required</sup> <a name="azure_consent_url" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureConsentUrl"></a>

```python
azure_consent_url: str
```

- *Type:* str

---

##### `azure_multi_tenant_app_name`<sup>Required</sup> <a name="azure_multi_tenant_app_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName"></a>

```python
azure_multi_tenant_app_name: str
```

- *Type:* str

---

##### `azure_storage_queue_primary_uri`<sup>Required</sup> <a name="azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```python
azure_storage_queue_primary_uri: str
```

- *Type:* str

---

##### `azure_tenant_id`<sup>Required</sup> <a name="azure_tenant_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureTenantId"></a>

```python
azure_tenant_id: str
```

- *Type:* str

---

##### `gcp_pubsub_service_account`<sup>Required</sup> <a name="gcp_pubsub_service_account" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount"></a>

```python
gcp_pubsub_service_account: str
```

- *Type:* str

---

##### `gcp_pubsub_subscription_name`<sup>Required</sup> <a name="gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```python
gcp_pubsub_subscription_name: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `notification_provider`<sup>Required</sup> <a name="notification_provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.notificationProvider"></a>

```python
notification_provider: str
```

- *Type:* str

---

##### `use_privatelink_endpoint`<sup>Required</sup> <a name="use_privatelink_endpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint"></a>

```python
use_privatelink_endpoint: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.internalValue"></a>

```python
internal_value: NotificationIntegrationInboundMultiQueueDescribeOutputQueues
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues">NotificationIntegrationInboundMultiQueueDescribeOutputQueues</a>

---


### NotificationIntegrationInboundMultiQueueQueuesList <a name="NotificationIntegrationInboundMultiQueueQueuesList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationInboundMultiQueueQueuesOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.internalValue">internal_value</a></code> | <code>cdktn.IResolvable \| typing.List[<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>]</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.internalValue"></a>

```python
internal_value: IResolvable | typing.List[NotificationIntegrationInboundMultiQueueQueues]
```

- *Type:* cdktn.IResolvable | typing.List[<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>]

---


### NotificationIntegrationInboundMultiQueueQueuesOutputReference <a name="NotificationIntegrationInboundMultiQueueQueuesOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAwsSnsTopicArn">reset_aws_sns_topic_arn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureStorageQueuePrimaryUri">reset_azure_storage_queue_primary_uri</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureTenantId">reset_azure_tenant_id</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetGcpPubsubSubscriptionName">reset_gcp_pubsub_subscription_name</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `reset_aws_sns_topic_arn` <a name="reset_aws_sns_topic_arn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAwsSnsTopicArn"></a>

```python
def reset_aws_sns_topic_arn() -> None
```

##### `reset_azure_storage_queue_primary_uri` <a name="reset_azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureStorageQueuePrimaryUri"></a>

```python
def reset_azure_storage_queue_primary_uri() -> None
```

##### `reset_azure_tenant_id` <a name="reset_azure_tenant_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureTenantId"></a>

```python
def reset_azure_tenant_id() -> None
```

##### `reset_gcp_pubsub_subscription_name` <a name="reset_gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetGcpPubsubSubscriptionName"></a>

```python
def reset_gcp_pubsub_subscription_name() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArnInput">aws_sns_topic_arn_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUriInput">azure_storage_queue_primary_uri_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantIdInput">azure_tenant_id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionNameInput">gcp_pubsub_subscription_name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.nameInput">name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArn">aws_sns_topic_arn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUri">azure_storage_queue_primary_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantId">azure_tenant_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionName">gcp_pubsub_subscription_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.internalValue">internal_value</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `aws_sns_topic_arn_input`<sup>Optional</sup> <a name="aws_sns_topic_arn_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArnInput"></a>

```python
aws_sns_topic_arn_input: str
```

- *Type:* str

---

##### `azure_storage_queue_primary_uri_input`<sup>Optional</sup> <a name="azure_storage_queue_primary_uri_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUriInput"></a>

```python
azure_storage_queue_primary_uri_input: str
```

- *Type:* str

---

##### `azure_tenant_id_input`<sup>Optional</sup> <a name="azure_tenant_id_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantIdInput"></a>

```python
azure_tenant_id_input: str
```

- *Type:* str

---

##### `gcp_pubsub_subscription_name_input`<sup>Optional</sup> <a name="gcp_pubsub_subscription_name_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionNameInput"></a>

```python
gcp_pubsub_subscription_name_input: str
```

- *Type:* str

---

##### `name_input`<sup>Optional</sup> <a name="name_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.nameInput"></a>

```python
name_input: str
```

- *Type:* str

---

##### `aws_sns_topic_arn`<sup>Required</sup> <a name="aws_sns_topic_arn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArn"></a>

```python
aws_sns_topic_arn: str
```

- *Type:* str

---

##### `azure_storage_queue_primary_uri`<sup>Required</sup> <a name="azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```python
azure_storage_queue_primary_uri: str
```

- *Type:* str

---

##### `azure_tenant_id`<sup>Required</sup> <a name="azure_tenant_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantId"></a>

```python
azure_tenant_id: str
```

- *Type:* str

---

##### `gcp_pubsub_subscription_name`<sup>Required</sup> <a name="gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```python
gcp_pubsub_subscription_name: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.internalValue"></a>

```python
internal_value: IResolvable | NotificationIntegrationInboundMultiQueueQueues
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>

---


### NotificationIntegrationInboundMultiQueueShowOutputList <a name="NotificationIntegrationInboundMultiQueueShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationInboundMultiQueueShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### NotificationIntegrationInboundMultiQueueShowOutputOutputReference <a name="NotificationIntegrationInboundMultiQueueShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.category">category</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.createdOn">created_on</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.type">type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput">NotificationIntegrationInboundMultiQueueShowOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.category"></a>

```python
category: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `created_on`<sup>Required</sup> <a name="created_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.createdOn"></a>

```python
created_on: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.type"></a>

```python
type: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.internalValue"></a>

```python
internal_value: NotificationIntegrationInboundMultiQueueShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput">NotificationIntegrationInboundMultiQueueShowOutput</a>

---


### NotificationIntegrationInboundMultiQueueTimeoutsOutputReference <a name="NotificationIntegrationInboundMultiQueueTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_multi_queue

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetCreate">reset_create</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetDelete">reset_delete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetRead">reset_read</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetUpdate">reset_update</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `reset_create` <a name="reset_create" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetCreate"></a>

```python
def reset_create() -> None
```

##### `reset_delete` <a name="reset_delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetDelete"></a>

```python
def reset_delete() -> None
```

##### `reset_read` <a name="reset_read" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetRead"></a>

```python
def reset_read() -> None
```

##### `reset_update` <a name="reset_update" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetUpdate"></a>

```python
def reset_update() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.createInput">create_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.deleteInput">delete_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.readInput">read_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.updateInput">update_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.create">create</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.delete">delete</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.read">read</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.update">update</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.internalValue">internal_value</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `create_input`<sup>Optional</sup> <a name="create_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.createInput"></a>

```python
create_input: str
```

- *Type:* str

---

##### `delete_input`<sup>Optional</sup> <a name="delete_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.deleteInput"></a>

```python
delete_input: str
```

- *Type:* str

---

##### `read_input`<sup>Optional</sup> <a name="read_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.readInput"></a>

```python
read_input: str
```

- *Type:* str

---

##### `update_input`<sup>Optional</sup> <a name="update_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.updateInput"></a>

```python
update_input: str
```

- *Type:* str

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.create"></a>

```python
create: str
```

- *Type:* str

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.delete"></a>

```python
delete: str
```

- *Type:* str

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.read"></a>

```python
read: str
```

- *Type:* str

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.update"></a>

```python
update: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.internalValue"></a>

```python
internal_value: IResolvable | NotificationIntegrationInboundMultiQueueTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

---



