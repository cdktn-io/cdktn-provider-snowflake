# `notificationIntegrationInboundAzureStorageQueue` Submodule <a name="`notificationIntegrationInboundAzureStorageQueue` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationInboundAzureStorageQueue <a name="NotificationIntegrationInboundAzureStorageQueue" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue | snowflake_notification_integration_inbound_azure_storage_queue}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue(
  scope: Construct,
  id: str,
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  azure_storage_queue_primary_uri: str,
  azure_tenant_id: str,
  enabled: bool | IResolvable,
  name: str,
  comment: str = None,
  id: str = None,
  timeouts: NotificationIntegrationInboundAzureStorageQueueTimeouts = None,
  use_privatelink_endpoint: str = None
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.id">id</a></code> | <code>str</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.azureStorageQueuePrimaryUri">azure_storage_queue_primary_uri</a></code> | <code>str</code> | Specifies the URL of the Azure Queue Storage queue that receives the Event Grid notifications, in the format `https://<storage_queue_account>.queue.core.windows.net/<storage_queue_name>`. One integration supports one queue. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.azureTenantId">azure_tenant_id</a></code> | <code>str</code> | Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the Event Grid subscription. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.name">name</a></code> | <code>str</code> | Specifies the identifier for the notification integration inbound azure storage queue; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.comment">comment</a></code> | <code>str</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#id \| NotificationIntegrationInboundAzureStorageQueue#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | timeouts block. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.usePrivatelinkEndpoint">use_privatelink_endpoint</a></code> | <code>str</code> | (Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether to use private connectivity to the queue. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.id"></a>

- *Type:* str

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.connection"></a>

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.count"></a>

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.dependsOn"></a>

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.forEach"></a>

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.lifecycle"></a>

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.provisioners"></a>

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `azure_storage_queue_primary_uri`<sup>Required</sup> <a name="azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.azureStorageQueuePrimaryUri"></a>

- *Type:* str

Specifies the URL of the Azure Queue Storage queue that receives the Event Grid notifications, in the format `https://<storage_queue_account>.queue.core.windows.net/<storage_queue_name>`. One integration supports one queue.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#azure_storage_queue_primary_uri | NotificationIntegrationInboundAzureStorageQueue#azure_storage_queue_primary_uri}

---

##### `azure_tenant_id`<sup>Required</sup> <a name="azure_tenant_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.azureTenantId"></a>

- *Type:* str

Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the Event Grid subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#azure_tenant_id | NotificationIntegrationInboundAzureStorageQueue#azure_tenant_id}

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.enabled"></a>

- *Type:* bool | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#enabled | NotificationIntegrationInboundAzureStorageQueue#enabled}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.name"></a>

- *Type:* str

Specifies the identifier for the notification integration inbound azure storage queue;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#name | NotificationIntegrationInboundAzureStorageQueue#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.comment"></a>

- *Type:* str

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#comment | NotificationIntegrationInboundAzureStorageQueue#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.id"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#id | NotificationIntegrationInboundAzureStorageQueue#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.timeouts"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#timeouts | NotificationIntegrationInboundAzureStorageQueue#timeouts}

---

##### `use_privatelink_endpoint`<sup>Optional</sup> <a name="use_privatelink_endpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.usePrivatelinkEndpoint"></a>

- *Type:* str

(Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether to use private connectivity to the queue.

Available options are: "true" or "false". When the value is not set in the configuration the provider will put "default" there which means to use the Snowflake default for this value.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#use_privatelink_endpoint | NotificationIntegrationInboundAzureStorageQueue#use_privatelink_endpoint}

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toString">to_string</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride">add_override</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.overrideLogicalId">override_logical_id</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetOverrideLogicalId">reset_override_logical_id</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toHclTerraform">to_hcl_terraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toMetadata">to_metadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toTerraform">to_terraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addDependsOn">add_depends_on</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addMoveTarget">add_move_target</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.hasResourceMove">has_resource_move</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom">import_from</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.instanceFqn">instance_fqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveFromId">move_from_id</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo">move_to</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveToId">move_to_id</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts">put_timeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetComment">reset_comment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetId">reset_id</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetTimeouts">reset_timeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetUsePrivatelinkEndpoint">reset_use_privatelink_endpoint</a></code> | *No description.* |

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toString"></a>

```python
def to_string() -> str
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.with"></a>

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

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.with.parameter.mixins"></a>

- *Type:* *constructs.IMixin

The mixins to apply.

---

##### `add_override` <a name="add_override" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride"></a>

```python
def add_override(
  path: str,
  value: typing.Any
) -> None
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride.parameter.path"></a>

- *Type:* str

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride.parameter.value"></a>

- *Type:* typing.Any

---

##### `override_logical_id` <a name="override_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.overrideLogicalId"></a>

```python
def override_logical_id(
  new_logical_id: str
) -> None
```

Overrides the auto-generated logical ID with a specific ID.

###### `new_logical_id`<sup>Required</sup> <a name="new_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* str

The new logical ID to use for this stack element.

---

##### `reset_override_logical_id` <a name="reset_override_logical_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetOverrideLogicalId"></a>

```python
def reset_override_logical_id() -> None
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `to_hcl_terraform` <a name="to_hcl_terraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toHclTerraform"></a>

```python
def to_hcl_terraform() -> typing.Any
```

##### `to_metadata` <a name="to_metadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toMetadata"></a>

```python
def to_metadata() -> typing.Any
```

##### `to_terraform` <a name="to_terraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toTerraform"></a>

```python
def to_terraform() -> typing.Any
```

Adds this resource to the terraform JSON output.

##### `add_depends_on` <a name="add_depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addDependsOn"></a>

```python
def add_depends_on(
  dependency: ITerraformDependable
) -> None
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `add_move_target` <a name="add_move_target" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addMoveTarget"></a>

```python
def add_move_target(
  move_target: str
) -> None
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addMoveTarget.parameter.moveTarget"></a>

- *Type:* str

The string move target that will correspond to this resource.

---

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `has_resource_move` <a name="has_resource_move" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.hasResourceMove"></a>

```python
def has_resource_move() -> TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `import_from` <a name="import_from" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom"></a>

```python
def import_from(
  id: str,
  provider: TerraformProvider = None
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom.parameter.id"></a>

- *Type:* str

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instance_fqn` <a name="instance_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.instanceFqn"></a>

```python
def instance_fqn(
  key: str | typing.Union[int, float]
) -> str
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.instanceFqn.parameter.key"></a>

- *Type:* str | typing.Union[int, float]

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `move_from_id` <a name="move_from_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveFromId"></a>

```python
def move_from_id(
  id: str
) -> None
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveFromId.parameter.id"></a>

- *Type:* str

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `move_to` <a name="move_to" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo"></a>

```python
def move_to(
  move_target: str,
  index: str | typing.Union[int, float] = None
) -> None
```

Moves this resource to the target resource given by moveTarget.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo.parameter.moveTarget"></a>

- *Type:* str

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo.parameter.index"></a>

- *Type:* str | typing.Union[int, float]

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `move_to_id` <a name="move_to_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveToId"></a>

```python
def move_to_id(
  id: str
) -> None
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveToId.parameter.id"></a>

- *Type:* str

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `put_timeouts` <a name="put_timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts"></a>

```python
def put_timeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
) -> None
```

###### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts.parameter.create"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#create | NotificationIntegrationInboundAzureStorageQueue#create}.

---

###### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts.parameter.delete"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#delete | NotificationIntegrationInboundAzureStorageQueue#delete}.

---

###### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts.parameter.read"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#read | NotificationIntegrationInboundAzureStorageQueue#read}.

---

###### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts.parameter.update"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#update | NotificationIntegrationInboundAzureStorageQueue#update}.

---

##### `reset_comment` <a name="reset_comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetComment"></a>

```python
def reset_comment() -> None
```

##### `reset_id` <a name="reset_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetId"></a>

```python
def reset_id() -> None
```

##### `reset_timeouts` <a name="reset_timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetTimeouts"></a>

```python
def reset_timeouts() -> None
```

##### `reset_use_privatelink_endpoint` <a name="reset_use_privatelink_endpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetUsePrivatelinkEndpoint"></a>

```python
def reset_use_privatelink_endpoint() -> None
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct">is_construct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement">is_terraform_element</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource">is_terraform_resource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport">generate_config_for_import</a></code> | Generates CDKTN code for importing a NotificationIntegrationInboundAzureStorageQueue resource upon running "cdktn plan <stack-name>". |

---

##### `is_construct` <a name="is_construct" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.is_construct(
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct.parameter.x"></a>

- *Type:* typing.Any

Any object.

---

##### `is_terraform_element` <a name="is_terraform_element" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.is_terraform_element(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement.parameter.x"></a>

- *Type:* typing.Any

---

##### `is_terraform_resource` <a name="is_terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.is_terraform_resource(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource.parameter.x"></a>

- *Type:* typing.Any

---

##### `generate_config_for_import` <a name="generate_config_for_import" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generate_config_for_import(
  scope: Construct,
  import_to_id: str,
  import_from_id: str,
  provider: TerraformProvider = None
)
```

Generates CDKTN code for importing a NotificationIntegrationInboundAzureStorageQueue resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `import_to_id`<sup>Required</sup> <a name="import_to_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.importToId"></a>

- *Type:* str

The construct id used in the generated config for the NotificationIntegrationInboundAzureStorageQueue to import.

---

###### `import_from_id`<sup>Required</sup> <a name="import_from_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.importFromId"></a>

- *Type:* str

The id of the existing NotificationIntegrationInboundAzureStorageQueue that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationInboundAzureStorageQueue to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.cdktfStack">cdktf_stack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.friendlyUniqueId">friendly_unique_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformMetaArguments">terraform_meta_arguments</a></code> | <code>typing.Mapping[typing.Any]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformResourceType">terraform_resource_type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformGeneratorMetadata">terraform_generator_metadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.dependsOn">depends_on</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.describeOutput">describe_output</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList">NotificationIntegrationInboundAzureStorageQueueDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fullyQualifiedName">fully_qualified_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.notificationProvider">notification_provider</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.showOutput">show_output</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList">NotificationIntegrationInboundAzureStorageQueueShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference">NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUriInput">azure_storage_queue_primary_uri_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantIdInput">azure_tenant_id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.commentInput">comment_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabledInput">enabled_input</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.nameInput">name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeoutsInput">timeouts_input</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpointInput">use_privatelink_endpoint_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUri">azure_storage_queue_primary_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantId">azure_tenant_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpoint">use_privatelink_endpoint</a></code> | <code>str</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.node"></a>

```python
node: Node
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktf_stack`<sup>Required</sup> <a name="cdktf_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.cdktfStack"></a>

```python
cdktf_stack: TerraformStack
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `friendly_unique_id`<sup>Required</sup> <a name="friendly_unique_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.friendlyUniqueId"></a>

```python
friendly_unique_id: str
```

- *Type:* str

---

##### `terraform_meta_arguments`<sup>Required</sup> <a name="terraform_meta_arguments" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformMetaArguments"></a>

```python
terraform_meta_arguments: typing.Mapping[typing.Any]
```

- *Type:* typing.Mapping[typing.Any]

---

##### `terraform_resource_type`<sup>Required</sup> <a name="terraform_resource_type" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformResourceType"></a>

```python
terraform_resource_type: str
```

- *Type:* str

---

##### `terraform_generator_metadata`<sup>Optional</sup> <a name="terraform_generator_metadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformGeneratorMetadata"></a>

```python
terraform_generator_metadata: TerraformProviderGeneratorMetadata
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.dependsOn"></a>

```python
depends_on: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `describe_output`<sup>Required</sup> <a name="describe_output" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.describeOutput"></a>

```python
describe_output: NotificationIntegrationInboundAzureStorageQueueDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList">NotificationIntegrationInboundAzureStorageQueueDescribeOutputList</a>

---

##### `fully_qualified_name`<sup>Required</sup> <a name="fully_qualified_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fullyQualifiedName"></a>

```python
fully_qualified_name: str
```

- *Type:* str

---

##### `notification_provider`<sup>Required</sup> <a name="notification_provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.notificationProvider"></a>

```python
notification_provider: str
```

- *Type:* str

---

##### `show_output`<sup>Required</sup> <a name="show_output" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.showOutput"></a>

```python
show_output: NotificationIntegrationInboundAzureStorageQueueShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList">NotificationIntegrationInboundAzureStorageQueueShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeouts"></a>

```python
timeouts: NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference">NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference</a>

---

##### `azure_storage_queue_primary_uri_input`<sup>Optional</sup> <a name="azure_storage_queue_primary_uri_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUriInput"></a>

```python
azure_storage_queue_primary_uri_input: str
```

- *Type:* str

---

##### `azure_tenant_id_input`<sup>Optional</sup> <a name="azure_tenant_id_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantIdInput"></a>

```python
azure_tenant_id_input: str
```

- *Type:* str

---

##### `comment_input`<sup>Optional</sup> <a name="comment_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.commentInput"></a>

```python
comment_input: str
```

- *Type:* str

---

##### `enabled_input`<sup>Optional</sup> <a name="enabled_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabledInput"></a>

```python
enabled_input: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `name_input`<sup>Optional</sup> <a name="name_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.nameInput"></a>

```python
name_input: str
```

- *Type:* str

---

##### `timeouts_input`<sup>Optional</sup> <a name="timeouts_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeoutsInput"></a>

```python
timeouts_input: IResolvable | NotificationIntegrationInboundAzureStorageQueueTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

---

##### `use_privatelink_endpoint_input`<sup>Optional</sup> <a name="use_privatelink_endpoint_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpointInput"></a>

```python
use_privatelink_endpoint_input: str
```

- *Type:* str

---

##### `azure_storage_queue_primary_uri`<sup>Required</sup> <a name="azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUri"></a>

```python
azure_storage_queue_primary_uri: str
```

- *Type:* str

---

##### `azure_tenant_id`<sup>Required</sup> <a name="azure_tenant_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantId"></a>

```python
azure_tenant_id: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabled"></a>

```python
enabled: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `use_privatelink_endpoint`<sup>Required</sup> <a name="use_privatelink_endpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpoint"></a>

```python
use_privatelink_endpoint: str
```

- *Type:* str

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.tfResourceType">tfResourceType</a></code> | <code>str</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.tfResourceType"></a>

```python
tfResourceType: str
```

- *Type:* str

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationInboundAzureStorageQueueConfig <a name="NotificationIntegrationInboundAzureStorageQueueConfig" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig(
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  azure_storage_queue_primary_uri: str,
  azure_tenant_id: str,
  enabled: bool | IResolvable,
  name: str,
  comment: str = None,
  id: str = None,
  timeouts: NotificationIntegrationInboundAzureStorageQueueTimeouts = None,
  use_privatelink_endpoint: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureStorageQueuePrimaryUri">azure_storage_queue_primary_uri</a></code> | <code>str</code> | Specifies the URL of the Azure Queue Storage queue that receives the Event Grid notifications, in the format `https://<storage_queue_account>.queue.core.windows.net/<storage_queue_name>`. One integration supports one queue. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureTenantId">azure_tenant_id</a></code> | <code>str</code> | Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the Event Grid subscription. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.enabled">enabled</a></code> | <code>bool \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.name">name</a></code> | <code>str</code> | Specifies the identifier for the notification integration inbound azure storage queue; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.comment">comment</a></code> | <code>str</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#id \| NotificationIntegrationInboundAzureStorageQueue#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | timeouts block. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.usePrivatelinkEndpoint">use_privatelink_endpoint</a></code> | <code>str</code> | (Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether to use private connectivity to the queue. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.dependsOn"></a>

```python
depends_on: typing.List[ITerraformDependable]
```

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `azure_storage_queue_primary_uri`<sup>Required</sup> <a name="azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureStorageQueuePrimaryUri"></a>

```python
azure_storage_queue_primary_uri: str
```

- *Type:* str

Specifies the URL of the Azure Queue Storage queue that receives the Event Grid notifications, in the format `https://<storage_queue_account>.queue.core.windows.net/<storage_queue_name>`. One integration supports one queue.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#azure_storage_queue_primary_uri | NotificationIntegrationInboundAzureStorageQueue#azure_storage_queue_primary_uri}

---

##### `azure_tenant_id`<sup>Required</sup> <a name="azure_tenant_id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureTenantId"></a>

```python
azure_tenant_id: str
```

- *Type:* str

Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the Event Grid subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#azure_tenant_id | NotificationIntegrationInboundAzureStorageQueue#azure_tenant_id}

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.enabled"></a>

```python
enabled: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#enabled | NotificationIntegrationInboundAzureStorageQueue#enabled}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.name"></a>

```python
name: str
```

- *Type:* str

Specifies the identifier for the notification integration inbound azure storage queue;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#name | NotificationIntegrationInboundAzureStorageQueue#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.comment"></a>

```python
comment: str
```

- *Type:* str

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#comment | NotificationIntegrationInboundAzureStorageQueue#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.id"></a>

```python
id: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#id | NotificationIntegrationInboundAzureStorageQueue#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.timeouts"></a>

```python
timeouts: NotificationIntegrationInboundAzureStorageQueueTimeouts
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#timeouts | NotificationIntegrationInboundAzureStorageQueue#timeouts}

---

##### `use_privatelink_endpoint`<sup>Optional</sup> <a name="use_privatelink_endpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.usePrivatelinkEndpoint"></a>

```python
use_privatelink_endpoint: str
```

- *Type:* str

(Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether to use private connectivity to the queue.

Available options are: "true" or "false". When the value is not set in the configuration the provider will put "default" there which means to use the Snowflake default for this value.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#use_privatelink_endpoint | NotificationIntegrationInboundAzureStorageQueue#use_privatelink_endpoint}

---

### NotificationIntegrationInboundAzureStorageQueueDescribeOutput <a name="NotificationIntegrationInboundAzureStorageQueueDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput()
```


### NotificationIntegrationInboundAzureStorageQueueShowOutput <a name="NotificationIntegrationInboundAzureStorageQueueShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput()
```


### NotificationIntegrationInboundAzureStorageQueueTimeouts <a name="NotificationIntegrationInboundAzureStorageQueueTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.create">create</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#create \| NotificationIntegrationInboundAzureStorageQueue#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.delete">delete</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#delete \| NotificationIntegrationInboundAzureStorageQueue#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.read">read</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#read \| NotificationIntegrationInboundAzureStorageQueue#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.update">update</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#update \| NotificationIntegrationInboundAzureStorageQueue#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.create"></a>

```python
create: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#create | NotificationIntegrationInboundAzureStorageQueue#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.delete"></a>

```python
delete: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#delete | NotificationIntegrationInboundAzureStorageQueue#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.read"></a>

```python
read: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#read | NotificationIntegrationInboundAzureStorageQueue#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.update"></a>

```python
update: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#update | NotificationIntegrationInboundAzureStorageQueue#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationInboundAzureStorageQueueDescribeOutputList <a name="NotificationIntegrationInboundAzureStorageQueueDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference <a name="NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureConsentUrl">azure_consent_url</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureMultiTenantAppName">azure_multi_tenant_app_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri">azure_storage_queue_primary_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.notificationProvider">notification_provider</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.usePrivatelinkEndpoint">use_privatelink_endpoint</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput">NotificationIntegrationInboundAzureStorageQueueDescribeOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `azure_consent_url`<sup>Required</sup> <a name="azure_consent_url" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureConsentUrl"></a>

```python
azure_consent_url: str
```

- *Type:* str

---

##### `azure_multi_tenant_app_name`<sup>Required</sup> <a name="azure_multi_tenant_app_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```python
azure_multi_tenant_app_name: str
```

- *Type:* str

---

##### `azure_storage_queue_primary_uri`<sup>Required</sup> <a name="azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri"></a>

```python
azure_storage_queue_primary_uri: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `notification_provider`<sup>Required</sup> <a name="notification_provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.notificationProvider"></a>

```python
notification_provider: str
```

- *Type:* str

---

##### `use_privatelink_endpoint`<sup>Required</sup> <a name="use_privatelink_endpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.usePrivatelinkEndpoint"></a>

```python
use_privatelink_endpoint: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.internalValue"></a>

```python
internal_value: NotificationIntegrationInboundAzureStorageQueueDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput">NotificationIntegrationInboundAzureStorageQueueDescribeOutput</a>

---


### NotificationIntegrationInboundAzureStorageQueueShowOutputList <a name="NotificationIntegrationInboundAzureStorageQueueShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference <a name="NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.category">category</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.createdOn">created_on</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.type">type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput">NotificationIntegrationInboundAzureStorageQueueShowOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.category"></a>

```python
category: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `created_on`<sup>Required</sup> <a name="created_on" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.createdOn"></a>

```python
created_on: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.type"></a>

```python
type: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.internalValue"></a>

```python
internal_value: NotificationIntegrationInboundAzureStorageQueueShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput">NotificationIntegrationInboundAzureStorageQueueShowOutput</a>

---


### NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference <a name="NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import notification_integration_inbound_azure_storage_queue

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetCreate">reset_create</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetDelete">reset_delete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetRead">reset_read</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetUpdate">reset_update</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `reset_create` <a name="reset_create" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetCreate"></a>

```python
def reset_create() -> None
```

##### `reset_delete` <a name="reset_delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetDelete"></a>

```python
def reset_delete() -> None
```

##### `reset_read` <a name="reset_read" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetRead"></a>

```python
def reset_read() -> None
```

##### `reset_update` <a name="reset_update" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetUpdate"></a>

```python
def reset_update() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.createInput">create_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.deleteInput">delete_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.readInput">read_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.updateInput">update_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.create">create</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.delete">delete</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.read">read</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.update">update</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.internalValue">internal_value</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `create_input`<sup>Optional</sup> <a name="create_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.createInput"></a>

```python
create_input: str
```

- *Type:* str

---

##### `delete_input`<sup>Optional</sup> <a name="delete_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.deleteInput"></a>

```python
delete_input: str
```

- *Type:* str

---

##### `read_input`<sup>Optional</sup> <a name="read_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.readInput"></a>

```python
read_input: str
```

- *Type:* str

---

##### `update_input`<sup>Optional</sup> <a name="update_input" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.updateInput"></a>

```python
update_input: str
```

- *Type:* str

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.create"></a>

```python
create: str
```

- *Type:* str

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.delete"></a>

```python
delete: str
```

- *Type:* str

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.read"></a>

```python
read: str
```

- *Type:* str

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.update"></a>

```python
update: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.internalValue"></a>

```python
internal_value: IResolvable | NotificationIntegrationInboundAzureStorageQueueTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

---



