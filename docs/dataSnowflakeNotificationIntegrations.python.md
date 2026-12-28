# `dataSnowflakeNotificationIntegrations` Submodule <a name="`dataSnowflakeNotificationIntegrations` Submodule" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### DataSnowflakeNotificationIntegrations <a name="DataSnowflakeNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations | snowflake_notification_integrations}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations(
  scope: Construct,
  id: str,
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  id: str = None,
  like: str = None,
  with_describe: bool | IResolvable = None
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id">id</a></code> | <code>str</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id \| DataSnowflakeNotificationIntegrations#id}. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.like">like</a></code> | <code>str</code> | Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`). |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.withDescribe">with_describe</a></code> | <code>bool \| cdktn.IResolvable</code> | (Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id"></a>

- *Type:* str

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.connection"></a>

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.count"></a>

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.dependsOn"></a>

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.forEach"></a>

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.lifecycle"></a>

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.provisioners"></a>

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id | DataSnowflakeNotificationIntegrations#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `like`<sup>Optional</sup> <a name="like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.like"></a>

- *Type:* str

Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#like | DataSnowflakeNotificationIntegrations#like}

---

##### `with_describe`<sup>Optional</sup> <a name="with_describe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.withDescribe"></a>

- *Type:* bool | cdktn.IResolvable

(Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS.

The output of describe is saved to the describe_output field. By default this value is set to true.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#with_describe | DataSnowflakeNotificationIntegrations#with_describe}

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toString">to_string</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride">add_override</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId">override_logical_id</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetOverrideLogicalId">reset_override_logical_id</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toHclTerraform">to_hcl_terraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toMetadata">to_metadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toTerraform">to_terraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn">add_depends_on</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn">instance_fqn</a></code> | Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetId">reset_id</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetLike">reset_like</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetWithDescribe">reset_with_describe</a></code> | *No description.* |

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toString"></a>

```python
def to_string() -> str
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with"></a>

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

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with.parameter.mixins"></a>

- *Type:* *constructs.IMixin

The mixins to apply.

---

##### `add_override` <a name="add_override" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride"></a>

```python
def add_override(
  path: str,
  value: typing.Any
) -> None
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.path"></a>

- *Type:* str

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.value"></a>

- *Type:* typing.Any

---

##### `override_logical_id` <a name="override_logical_id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId"></a>

```python
def override_logical_id(
  new_logical_id: str
) -> None
```

Overrides the auto-generated logical ID with a specific ID.

###### `new_logical_id`<sup>Required</sup> <a name="new_logical_id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* str

The new logical ID to use for this stack element.

---

##### `reset_override_logical_id` <a name="reset_override_logical_id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetOverrideLogicalId"></a>

```python
def reset_override_logical_id() -> None
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `to_hcl_terraform` <a name="to_hcl_terraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toHclTerraform"></a>

```python
def to_hcl_terraform() -> typing.Any
```

Adds this resource to the terraform JSON output.

##### `to_metadata` <a name="to_metadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toMetadata"></a>

```python
def to_metadata() -> typing.Any
```

##### `to_terraform` <a name="to_terraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toTerraform"></a>

```python
def to_terraform() -> typing.Any
```

Adds this resource to the terraform JSON output.

##### `add_depends_on` <a name="add_depends_on" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn"></a>

```python
def add_depends_on(
  dependency: ITerraformDependable
) -> None
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `instance_fqn` <a name="instance_fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn"></a>

```python
def instance_fqn(
  key: str | typing.Union[int, float]
) -> str
```

Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn.parameter.key"></a>

- *Type:* str | typing.Union[int, float]

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `data.type.id[<expression>]`

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `reset_id` <a name="reset_id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetId"></a>

```python
def reset_id() -> None
```

##### `reset_like` <a name="reset_like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetLike"></a>

```python
def reset_like() -> None
```

##### `reset_with_describe` <a name="reset_with_describe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetWithDescribe"></a>

```python
def reset_with_describe() -> None
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct">is_construct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement">is_terraform_element</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource">is_terraform_data_source</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport">generate_config_for_import</a></code> | Generates CDKTN code for importing a DataSnowflakeNotificationIntegrations resource upon running "cdktn plan <stack-name>". |

---

##### `is_construct` <a name="is_construct" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.is_construct(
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct.parameter.x"></a>

- *Type:* typing.Any

Any object.

---

##### `is_terraform_element` <a name="is_terraform_element" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.is_terraform_element(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement.parameter.x"></a>

- *Type:* typing.Any

---

##### `is_terraform_data_source` <a name="is_terraform_data_source" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.is_terraform_data_source(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource.parameter.x"></a>

- *Type:* typing.Any

---

##### `generate_config_for_import` <a name="generate_config_for_import" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generate_config_for_import(
  scope: Construct,
  import_to_id: str,
  import_from_id: str,
  provider: TerraformProvider = None
)
```

Generates CDKTN code for importing a DataSnowflakeNotificationIntegrations resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `import_to_id`<sup>Required</sup> <a name="import_to_id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importToId"></a>

- *Type:* str

The construct id used in the generated config for the DataSnowflakeNotificationIntegrations to import.

---

###### `import_from_id`<sup>Required</sup> <a name="import_from_id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importFromId"></a>

- *Type:* str

The id of the existing DataSnowflakeNotificationIntegrations that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the DataSnowflakeNotificationIntegrations to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack">cdktf_stack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId">friendly_unique_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments">terraform_meta_arguments</a></code> | <code>typing.Mapping[typing.Any]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType">terraform_resource_type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata">terraform_generator_metadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn">depends_on</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations">notification_integrations</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput">like_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput">with_describe_input</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like">like</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe">with_describe</a></code> | <code>bool \| cdktn.IResolvable</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node"></a>

```python
node: Node
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktf_stack`<sup>Required</sup> <a name="cdktf_stack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack"></a>

```python
cdktf_stack: TerraformStack
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `friendly_unique_id`<sup>Required</sup> <a name="friendly_unique_id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId"></a>

```python
friendly_unique_id: str
```

- *Type:* str

---

##### `terraform_meta_arguments`<sup>Required</sup> <a name="terraform_meta_arguments" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments"></a>

```python
terraform_meta_arguments: typing.Mapping[typing.Any]
```

- *Type:* typing.Mapping[typing.Any]

---

##### `terraform_resource_type`<sup>Required</sup> <a name="terraform_resource_type" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType"></a>

```python
terraform_resource_type: str
```

- *Type:* str

---

##### `terraform_generator_metadata`<sup>Optional</sup> <a name="terraform_generator_metadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata"></a>

```python
terraform_generator_metadata: TerraformProviderGeneratorMetadata
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn"></a>

```python
depends_on: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `notification_integrations`<sup>Required</sup> <a name="notification_integrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations"></a>

```python
notification_integrations: DataSnowflakeNotificationIntegrationsNotificationIntegrationsList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a>

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `like_input`<sup>Optional</sup> <a name="like_input" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput"></a>

```python
like_input: str
```

- *Type:* str

---

##### `with_describe_input`<sup>Optional</sup> <a name="with_describe_input" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput"></a>

```python
with_describe_input: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `like`<sup>Required</sup> <a name="like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like"></a>

```python
like: str
```

- *Type:* str

---

##### `with_describe`<sup>Required</sup> <a name="with_describe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe"></a>

```python
with_describe: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType">tfResourceType</a></code> | <code>str</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType"></a>

```python
tfResourceType: str
```

- *Type:* str

---

## Structs <a name="Structs" id="Structs"></a>

### DataSnowflakeNotificationIntegrationsConfig <a name="DataSnowflakeNotificationIntegrationsConfig" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig(
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  id: str = None,
  like: str = None,
  with_describe: bool | IResolvable = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id \| DataSnowflakeNotificationIntegrations#id}. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like">like</a></code> | <code>str</code> | Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`). |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe">with_describe</a></code> | <code>bool \| cdktn.IResolvable</code> | (Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn"></a>

```python
depends_on: typing.List[ITerraformDependable]
```

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id"></a>

```python
id: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id | DataSnowflakeNotificationIntegrations#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `like`<sup>Optional</sup> <a name="like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like"></a>

```python
like: str
```

- *Type:* str

Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#like | DataSnowflakeNotificationIntegrations#like}

---

##### `with_describe`<sup>Optional</sup> <a name="with_describe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe"></a>

```python
with_describe: bool | IResolvable
```

- *Type:* bool | cdktn.IResolvable

(Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS.

The output of describe is saved to the describe_output field. By default this value is set to true.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#with_describe | DataSnowflakeNotificationIntegrations#with_describe}

---

### DataSnowflakeNotificationIntegrationsNotificationIntegrations <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations()
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput()
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues()
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput()
```


## Classes <a name="Classes" id="Classes"></a>

### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active">active</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients">allowed_recipients</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId">aws_sns_external_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn">aws_sns_iam_user_arn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn">aws_sns_role_arn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn">aws_sns_topic_arn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl">azure_consent_url</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint">azure_event_grid_topic_endpoint</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName">azure_multi_tenant_app_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri">azure_storage_queue_primary_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients">default_recipients</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject">default_subject</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount">gcp_pubsub_service_account</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName">gcp_pubsub_subscription_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName">gcp_pubsub_topic_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider">notification_provider</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues">queues</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint">use_privatelink_endpoint</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate">webhook_body_template</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret">webhook_secret</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active"></a>

```python
active: str
```

- *Type:* str

---

##### `allowed_recipients`<sup>Required</sup> <a name="allowed_recipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients"></a>

```python
allowed_recipients: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `aws_sns_external_id`<sup>Required</sup> <a name="aws_sns_external_id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId"></a>

```python
aws_sns_external_id: str
```

- *Type:* str

---

##### `aws_sns_iam_user_arn`<sup>Required</sup> <a name="aws_sns_iam_user_arn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn"></a>

```python
aws_sns_iam_user_arn: str
```

- *Type:* str

---

##### `aws_sns_role_arn`<sup>Required</sup> <a name="aws_sns_role_arn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn"></a>

```python
aws_sns_role_arn: str
```

- *Type:* str

---

##### `aws_sns_topic_arn`<sup>Required</sup> <a name="aws_sns_topic_arn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn"></a>

```python
aws_sns_topic_arn: str
```

- *Type:* str

---

##### `azure_consent_url`<sup>Required</sup> <a name="azure_consent_url" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl"></a>

```python
azure_consent_url: str
```

- *Type:* str

---

##### `azure_event_grid_topic_endpoint`<sup>Required</sup> <a name="azure_event_grid_topic_endpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint"></a>

```python
azure_event_grid_topic_endpoint: str
```

- *Type:* str

---

##### `azure_multi_tenant_app_name`<sup>Required</sup> <a name="azure_multi_tenant_app_name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```python
azure_multi_tenant_app_name: str
```

- *Type:* str

---

##### `azure_storage_queue_primary_uri`<sup>Required</sup> <a name="azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri"></a>

```python
azure_storage_queue_primary_uri: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `default_recipients`<sup>Required</sup> <a name="default_recipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients"></a>

```python
default_recipients: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `default_subject`<sup>Required</sup> <a name="default_subject" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject"></a>

```python
default_subject: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `gcp_pubsub_service_account`<sup>Required</sup> <a name="gcp_pubsub_service_account" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```python
gcp_pubsub_service_account: str
```

- *Type:* str

---

##### `gcp_pubsub_subscription_name`<sup>Required</sup> <a name="gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName"></a>

```python
gcp_pubsub_subscription_name: str
```

- *Type:* str

---

##### `gcp_pubsub_topic_name`<sup>Required</sup> <a name="gcp_pubsub_topic_name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName"></a>

```python
gcp_pubsub_topic_name: str
```

- *Type:* str

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `notification_provider`<sup>Required</sup> <a name="notification_provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider"></a>

```python
notification_provider: str
```

- *Type:* str

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues"></a>

```python
queues: DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a>

---

##### `use_privatelink_endpoint`<sup>Required</sup> <a name="use_privatelink_endpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint"></a>

```python
use_privatelink_endpoint: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `webhook_body_template`<sup>Required</sup> <a name="webhook_body_template" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate"></a>

```python
webhook_body_template: str
```

- *Type:* str

---

##### `webhook_secret`<sup>Required</sup> <a name="webhook_secret" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret"></a>

```python
webhook_secret: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue"></a>

```python
internal_value: DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn">aws_sns_topic_arn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl">azure_consent_url</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName">azure_multi_tenant_app_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri">azure_storage_queue_primary_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId">azure_tenant_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount">gcp_pubsub_service_account</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName">gcp_pubsub_subscription_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider">notification_provider</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint">use_privatelink_endpoint</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `aws_sns_topic_arn`<sup>Required</sup> <a name="aws_sns_topic_arn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn"></a>

```python
aws_sns_topic_arn: str
```

- *Type:* str

---

##### `azure_consent_url`<sup>Required</sup> <a name="azure_consent_url" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl"></a>

```python
azure_consent_url: str
```

- *Type:* str

---

##### `azure_multi_tenant_app_name`<sup>Required</sup> <a name="azure_multi_tenant_app_name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName"></a>

```python
azure_multi_tenant_app_name: str
```

- *Type:* str

---

##### `azure_storage_queue_primary_uri`<sup>Required</sup> <a name="azure_storage_queue_primary_uri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```python
azure_storage_queue_primary_uri: str
```

- *Type:* str

---

##### `azure_tenant_id`<sup>Required</sup> <a name="azure_tenant_id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId"></a>

```python
azure_tenant_id: str
```

- *Type:* str

---

##### `gcp_pubsub_service_account`<sup>Required</sup> <a name="gcp_pubsub_service_account" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount"></a>

```python
gcp_pubsub_service_account: str
```

- *Type:* str

---

##### `gcp_pubsub_subscription_name`<sup>Required</sup> <a name="gcp_pubsub_subscription_name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```python
gcp_pubsub_subscription_name: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `notification_provider`<sup>Required</sup> <a name="notification_provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider"></a>

```python
notification_provider: str
```

- *Type:* str

---

##### `use_privatelink_endpoint`<sup>Required</sup> <a name="use_privatelink_endpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint"></a>

```python
use_privatelink_endpoint: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue"></a>

```python
internal_value: DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput">describe_output</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput">show_output</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `describe_output`<sup>Required</sup> <a name="describe_output" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput"></a>

```python
describe_output: DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a>

---

##### `show_output`<sup>Required</sup> <a name="show_output" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput"></a>

```python
show_output: DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a>

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue"></a>

```python
internal_value: DataSnowflakeNotificationIntegrationsNotificationIntegrations
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import data_snowflake_notification_integrations

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category">category</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn">created_on</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction">direction</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type">type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category"></a>

```python
category: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `created_on`<sup>Required</sup> <a name="created_on" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn"></a>

```python
created_on: str
```

- *Type:* str

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction"></a>

```python
direction: str
```

- *Type:* str

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled"></a>

```python
enabled: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type"></a>

```python
type: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue"></a>

```python
internal_value: DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a>

---



