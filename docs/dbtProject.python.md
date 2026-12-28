# `dbtProject` Submodule <a name="`dbtProject` Submodule" id="@cdktn/provider-snowflake.dbtProject"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### DbtProject <a name="DbtProject" id="@cdktn/provider-snowflake.dbtProject.DbtProject"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project | snowflake_dbt_project}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProject(
  scope: Construct,
  id: str,
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  database: str,
  from: DbtProjectFrom,
  name: str,
  schema: str,
  auto_compile: str = None,
  comment: str = None,
  dbt_version: str = None,
  default_environment: str = None,
  default_target: str = None,
  default_writeback: str = None,
  external_access_integrations: typing.List[str] = None,
  id: str = None,
  timeouts: DbtProjectTimeouts = None
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.id">id</a></code> | <code>str</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.database">database</a></code> | <code>str</code> | The database in which to create the dbt project. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.from">from</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom">DbtProjectFrom</a></code> | from block. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.name">name</a></code> | <code>str</code> | Specifies the identifier for the dbt project; |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.schema">schema</a></code> | <code>str</code> | The schema in which to create the dbt project. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.autoCompile">auto_compile</a></code> | <code>str</code> | (Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether Snowflake compiles the dbt project after deployment. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.comment">comment</a></code> | <code>str</code> | Specifies a comment for the dbt project. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.dbtVersion">dbt_version</a></code> | <code>str</code> | Specifies the dbt version of the dbt project object. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.defaultEnvironment">default_environment</a></code> | <code>str</code> | Specifies the default environment from the `env.yml` file of the dbt project. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.defaultTarget">default_target</a></code> | <code>str</code> | Specifies the default target (profile) used for compilation and execution, such as `prod` or `dev`. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.defaultWriteback">default_writeback</a></code> | <code>str</code> | (Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether executions write the generated target and log files back to the live version by default. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.externalAccessIntegrations">external_access_integrations</a></code> | <code>typing.List[str]</code> | Specifies the external access integrations the dbt project is allowed to use to pull remote dependencies from the dbt package hub or GitHub. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id \| DbtProject#id}. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts">DbtProjectTimeouts</a></code> | timeouts block. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.id"></a>

- *Type:* str

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.connection"></a>

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.count"></a>

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.dependsOn"></a>

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.forEach"></a>

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.lifecycle"></a>

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.provisioners"></a>

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `database`<sup>Required</sup> <a name="database" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.database"></a>

- *Type:* str

The database in which to create the dbt project.

Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#database | DbtProject#database}

---

##### `from`<sup>Required</sup> <a name="from" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.from"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom">DbtProjectFrom</a>

from block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#from | DbtProject#from}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.name"></a>

- *Type:* str

Specifies the identifier for the dbt project;

must be unique for the schema in which the dbt project is created. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#name | DbtProject#name}

---

##### `schema`<sup>Required</sup> <a name="schema" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.schema"></a>

- *Type:* str

The schema in which to create the dbt project.

Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#schema | DbtProject#schema}

---

##### `auto_compile`<sup>Optional</sup> <a name="auto_compile" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.autoCompile"></a>

- *Type:* str

(Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether Snowflake compiles the dbt project after deployment.

Available options are: "true" or "false". When the value is not set in the configuration the provider will put "default" there which means to use the Snowflake default for this value.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#auto_compile | DbtProject#auto_compile}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.comment"></a>

- *Type:* str

Specifies a comment for the dbt project.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#comment | DbtProject#comment}

---

##### `dbt_version`<sup>Optional</sup> <a name="dbt_version" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.dbtVersion"></a>

- *Type:* str

Specifies the dbt version of the dbt project object.

When it is not set, Snowflake uses the DEFAULT_DBT_VERSION account parameter.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#dbt_version | DbtProject#dbt_version}

---

##### `default_environment`<sup>Optional</sup> <a name="default_environment" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.defaultEnvironment"></a>

- *Type:* str

Specifies the default environment from the `env.yml` file of the dbt project.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#default_environment | DbtProject#default_environment}

---

##### `default_target`<sup>Optional</sup> <a name="default_target" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.defaultTarget"></a>

- *Type:* str

Specifies the default target (profile) used for compilation and execution, such as `prod` or `dev`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#default_target | DbtProject#default_target}

---

##### `default_writeback`<sup>Optional</sup> <a name="default_writeback" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.defaultWriteback"></a>

- *Type:* str

(Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether executions write the generated target and log files back to the live version by default.

Available options are: "true" or "false". When the value is not set in the configuration the provider will put "default" there which means to use the Snowflake default for this value.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#default_writeback | DbtProject#default_writeback}

---

##### `external_access_integrations`<sup>Optional</sup> <a name="external_access_integrations" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.externalAccessIntegrations"></a>

- *Type:* typing.List[str]

Specifies the external access integrations the dbt project is allowed to use to pull remote dependencies from the dbt package hub or GitHub.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#external_access_integrations | DbtProject#external_access_integrations}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.id"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.dbtProject.DbtProject.Initializer.parameter.timeouts"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts">DbtProjectTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#timeouts | DbtProject#timeouts}

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.toString">to_string</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.addOverride">add_override</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.overrideLogicalId">override_logical_id</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetOverrideLogicalId">reset_override_logical_id</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.toHclTerraform">to_hcl_terraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.toMetadata">to_metadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.toTerraform">to_terraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.addDependsOn">add_depends_on</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.addMoveTarget">add_move_target</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.hasResourceMove">has_resource_move</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.importFrom">import_from</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.instanceFqn">instance_fqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.moveFromId">move_from_id</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.moveTo">move_to</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.moveToId">move_to_id</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.putFrom">put_from</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.putTimeouts">put_timeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetAutoCompile">reset_auto_compile</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetComment">reset_comment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetDbtVersion">reset_dbt_version</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetDefaultEnvironment">reset_default_environment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetDefaultTarget">reset_default_target</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetDefaultWriteback">reset_default_writeback</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetExternalAccessIntegrations">reset_external_access_integrations</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetId">reset_id</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.resetTimeouts">reset_timeouts</a></code> | *No description.* |

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProject.toString"></a>

```python
def to_string() -> str
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.dbtProject.DbtProject.with"></a>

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

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.dbtProject.DbtProject.with.parameter.mixins"></a>

- *Type:* *constructs.IMixin

The mixins to apply.

---

##### `add_override` <a name="add_override" id="@cdktn/provider-snowflake.dbtProject.DbtProject.addOverride"></a>

```python
def add_override(
  path: str,
  value: typing.Any
) -> None
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProject.addOverride.parameter.path"></a>

- *Type:* str

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.dbtProject.DbtProject.addOverride.parameter.value"></a>

- *Type:* typing.Any

---

##### `override_logical_id` <a name="override_logical_id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.overrideLogicalId"></a>

```python
def override_logical_id(
  new_logical_id: str
) -> None
```

Overrides the auto-generated logical ID with a specific ID.

###### `new_logical_id`<sup>Required</sup> <a name="new_logical_id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* str

The new logical ID to use for this stack element.

---

##### `reset_override_logical_id` <a name="reset_override_logical_id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetOverrideLogicalId"></a>

```python
def reset_override_logical_id() -> None
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `to_hcl_terraform` <a name="to_hcl_terraform" id="@cdktn/provider-snowflake.dbtProject.DbtProject.toHclTerraform"></a>

```python
def to_hcl_terraform() -> typing.Any
```

##### `to_metadata` <a name="to_metadata" id="@cdktn/provider-snowflake.dbtProject.DbtProject.toMetadata"></a>

```python
def to_metadata() -> typing.Any
```

##### `to_terraform` <a name="to_terraform" id="@cdktn/provider-snowflake.dbtProject.DbtProject.toTerraform"></a>

```python
def to_terraform() -> typing.Any
```

Adds this resource to the terraform JSON output.

##### `add_depends_on` <a name="add_depends_on" id="@cdktn/provider-snowflake.dbtProject.DbtProject.addDependsOn"></a>

```python
def add_depends_on(
  dependency: ITerraformDependable
) -> None
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.dbtProject.DbtProject.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `add_move_target` <a name="add_move_target" id="@cdktn/provider-snowflake.dbtProject.DbtProject.addMoveTarget"></a>

```python
def add_move_target(
  move_target: str
) -> None
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.dbtProject.DbtProject.addMoveTarget.parameter.moveTarget"></a>

- *Type:* str

The string move target that will correspond to this resource.

---

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `has_resource_move` <a name="has_resource_move" id="@cdktn/provider-snowflake.dbtProject.DbtProject.hasResourceMove"></a>

```python
def has_resource_move() -> TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `import_from` <a name="import_from" id="@cdktn/provider-snowflake.dbtProject.DbtProject.importFrom"></a>

```python
def import_from(
  id: str,
  provider: TerraformProvider = None
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.importFrom.parameter.id"></a>

- *Type:* str

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dbtProject.DbtProject.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instance_fqn` <a name="instance_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProject.instanceFqn"></a>

```python
def instance_fqn(
  key: str | typing.Union[int, float]
) -> str
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.dbtProject.DbtProject.instanceFqn.parameter.key"></a>

- *Type:* str | typing.Union[int, float]

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProject.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `move_from_id` <a name="move_from_id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.moveFromId"></a>

```python
def move_from_id(
  id: str
) -> None
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.moveFromId.parameter.id"></a>

- *Type:* str

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `move_to` <a name="move_to" id="@cdktn/provider-snowflake.dbtProject.DbtProject.moveTo"></a>

```python
def move_to(
  move_target: str,
  index: str | typing.Union[int, float] = None
) -> None
```

Moves this resource to the target resource given by moveTarget.

###### `move_target`<sup>Required</sup> <a name="move_target" id="@cdktn/provider-snowflake.dbtProject.DbtProject.moveTo.parameter.moveTarget"></a>

- *Type:* str

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.dbtProject.DbtProject.moveTo.parameter.index"></a>

- *Type:* str | typing.Union[int, float]

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `move_to_id` <a name="move_to_id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.moveToId"></a>

```python
def move_to_id(
  id: str
) -> None
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.moveToId.parameter.id"></a>

- *Type:* str

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `put_from` <a name="put_from" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putFrom"></a>

```python
def put_from(
  dbt_project: DbtProjectFromDbtProject = None,
  git_repository: DbtProjectFromGitRepository = None,
  stage: DbtProjectFromStage = None,
  workspace: DbtProjectFromWorkspace = None
) -> None
```

###### `dbt_project`<sup>Optional</sup> <a name="dbt_project" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putFrom.parameter.dbtProject"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject">DbtProjectFromDbtProject</a>

dbt_project block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#dbt_project | DbtProject#dbt_project}

---

###### `git_repository`<sup>Optional</sup> <a name="git_repository" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putFrom.parameter.gitRepository"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository">DbtProjectFromGitRepository</a>

git_repository block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#git_repository | DbtProject#git_repository}

---

###### `stage`<sup>Optional</sup> <a name="stage" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putFrom.parameter.stage"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage">DbtProjectFromStage</a>

stage block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#stage | DbtProject#stage}

---

###### `workspace`<sup>Optional</sup> <a name="workspace" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putFrom.parameter.workspace"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace">DbtProjectFromWorkspace</a>

workspace block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#workspace | DbtProject#workspace}

---

##### `put_timeouts` <a name="put_timeouts" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putTimeouts"></a>

```python
def put_timeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
) -> None
```

###### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putTimeouts.parameter.create"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#create | DbtProject#create}.

---

###### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putTimeouts.parameter.delete"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#delete | DbtProject#delete}.

---

###### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putTimeouts.parameter.read"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#read | DbtProject#read}.

---

###### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.dbtProject.DbtProject.putTimeouts.parameter.update"></a>

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#update | DbtProject#update}.

---

##### `reset_auto_compile` <a name="reset_auto_compile" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetAutoCompile"></a>

```python
def reset_auto_compile() -> None
```

##### `reset_comment` <a name="reset_comment" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetComment"></a>

```python
def reset_comment() -> None
```

##### `reset_dbt_version` <a name="reset_dbt_version" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetDbtVersion"></a>

```python
def reset_dbt_version() -> None
```

##### `reset_default_environment` <a name="reset_default_environment" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetDefaultEnvironment"></a>

```python
def reset_default_environment() -> None
```

##### `reset_default_target` <a name="reset_default_target" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetDefaultTarget"></a>

```python
def reset_default_target() -> None
```

##### `reset_default_writeback` <a name="reset_default_writeback" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetDefaultWriteback"></a>

```python
def reset_default_writeback() -> None
```

##### `reset_external_access_integrations` <a name="reset_external_access_integrations" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetExternalAccessIntegrations"></a>

```python
def reset_external_access_integrations() -> None
```

##### `reset_id` <a name="reset_id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetId"></a>

```python
def reset_id() -> None
```

##### `reset_timeouts` <a name="reset_timeouts" id="@cdktn/provider-snowflake.dbtProject.DbtProject.resetTimeouts"></a>

```python
def reset_timeouts() -> None
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.isConstruct">is_construct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.isTerraformElement">is_terraform_element</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.isTerraformResource">is_terraform_resource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.generateConfigForImport">generate_config_for_import</a></code> | Generates CDKTN code for importing a DbtProject resource upon running "cdktn plan <stack-name>". |

---

##### `is_construct` <a name="is_construct" id="@cdktn/provider-snowflake.dbtProject.DbtProject.isConstruct"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProject.is_construct(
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dbtProject.DbtProject.isConstruct.parameter.x"></a>

- *Type:* typing.Any

Any object.

---

##### `is_terraform_element` <a name="is_terraform_element" id="@cdktn/provider-snowflake.dbtProject.DbtProject.isTerraformElement"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProject.is_terraform_element(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dbtProject.DbtProject.isTerraformElement.parameter.x"></a>

- *Type:* typing.Any

---

##### `is_terraform_resource` <a name="is_terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProject.isTerraformResource"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProject.is_terraform_resource(
  x: typing.Any
)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dbtProject.DbtProject.isTerraformResource.parameter.x"></a>

- *Type:* typing.Any

---

##### `generate_config_for_import` <a name="generate_config_for_import" id="@cdktn/provider-snowflake.dbtProject.DbtProject.generateConfigForImport"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProject.generate_config_for_import(
  scope: Construct,
  import_to_id: str,
  import_from_id: str,
  provider: TerraformProvider = None
)
```

Generates CDKTN code for importing a DbtProject resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dbtProject.DbtProject.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `import_to_id`<sup>Required</sup> <a name="import_to_id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.generateConfigForImport.parameter.importToId"></a>

- *Type:* str

The construct id used in the generated config for the DbtProject to import.

---

###### `import_from_id`<sup>Required</sup> <a name="import_from_id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.generateConfigForImport.parameter.importFromId"></a>

- *Type:* str

The id of the existing DbtProject that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dbtProject.DbtProject.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the DbtProject to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.cdktfStack">cdktf_stack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.friendlyUniqueId">friendly_unique_id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.terraformMetaArguments">terraform_meta_arguments</a></code> | <code>typing.Mapping[typing.Any]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.terraformResourceType">terraform_resource_type</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.terraformGeneratorMetadata">terraform_generator_metadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.dependsOn">depends_on</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.describeOutput">describe_output</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList">DbtProjectDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.from">from</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference">DbtProjectFromOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.fullyQualifiedName">fully_qualified_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.showOutput">show_output</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList">DbtProjectShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference">DbtProjectTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.autoCompileInput">auto_compile_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.commentInput">comment_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.databaseInput">database_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.dbtVersionInput">dbt_version_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultEnvironmentInput">default_environment_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultTargetInput">default_target_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultWritebackInput">default_writeback_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.externalAccessIntegrationsInput">external_access_integrations_input</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.fromInput">from_input</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom">DbtProjectFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.nameInput">name_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.schemaInput">schema_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.timeoutsInput">timeouts_input</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts">DbtProjectTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.autoCompile">auto_compile</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.database">database</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.dbtVersion">dbt_version</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultEnvironment">default_environment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultTarget">default_target</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultWriteback">default_writeback</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.externalAccessIntegrations">external_access_integrations</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.schema">schema</a></code> | <code>str</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.node"></a>

```python
node: Node
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktf_stack`<sup>Required</sup> <a name="cdktf_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.cdktfStack"></a>

```python
cdktf_stack: TerraformStack
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `friendly_unique_id`<sup>Required</sup> <a name="friendly_unique_id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.friendlyUniqueId"></a>

```python
friendly_unique_id: str
```

- *Type:* str

---

##### `terraform_meta_arguments`<sup>Required</sup> <a name="terraform_meta_arguments" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.terraformMetaArguments"></a>

```python
terraform_meta_arguments: typing.Mapping[typing.Any]
```

- *Type:* typing.Mapping[typing.Any]

---

##### `terraform_resource_type`<sup>Required</sup> <a name="terraform_resource_type" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.terraformResourceType"></a>

```python
terraform_resource_type: str
```

- *Type:* str

---

##### `terraform_generator_metadata`<sup>Optional</sup> <a name="terraform_generator_metadata" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.terraformGeneratorMetadata"></a>

```python
terraform_generator_metadata: TerraformProviderGeneratorMetadata
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.dependsOn"></a>

```python
depends_on: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `describe_output`<sup>Required</sup> <a name="describe_output" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.describeOutput"></a>

```python
describe_output: DbtProjectDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList">DbtProjectDescribeOutputList</a>

---

##### `from`<sup>Required</sup> <a name="from" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.from"></a>

```python
from: DbtProjectFromOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference">DbtProjectFromOutputReference</a>

---

##### `fully_qualified_name`<sup>Required</sup> <a name="fully_qualified_name" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.fullyQualifiedName"></a>

```python
fully_qualified_name: str
```

- *Type:* str

---

##### `show_output`<sup>Required</sup> <a name="show_output" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.showOutput"></a>

```python
show_output: DbtProjectShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList">DbtProjectShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.timeouts"></a>

```python
timeouts: DbtProjectTimeoutsOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference">DbtProjectTimeoutsOutputReference</a>

---

##### `auto_compile_input`<sup>Optional</sup> <a name="auto_compile_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.autoCompileInput"></a>

```python
auto_compile_input: str
```

- *Type:* str

---

##### `comment_input`<sup>Optional</sup> <a name="comment_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.commentInput"></a>

```python
comment_input: str
```

- *Type:* str

---

##### `database_input`<sup>Optional</sup> <a name="database_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.databaseInput"></a>

```python
database_input: str
```

- *Type:* str

---

##### `dbt_version_input`<sup>Optional</sup> <a name="dbt_version_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.dbtVersionInput"></a>

```python
dbt_version_input: str
```

- *Type:* str

---

##### `default_environment_input`<sup>Optional</sup> <a name="default_environment_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultEnvironmentInput"></a>

```python
default_environment_input: str
```

- *Type:* str

---

##### `default_target_input`<sup>Optional</sup> <a name="default_target_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultTargetInput"></a>

```python
default_target_input: str
```

- *Type:* str

---

##### `default_writeback_input`<sup>Optional</sup> <a name="default_writeback_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultWritebackInput"></a>

```python
default_writeback_input: str
```

- *Type:* str

---

##### `external_access_integrations_input`<sup>Optional</sup> <a name="external_access_integrations_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.externalAccessIntegrationsInput"></a>

```python
external_access_integrations_input: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `from_input`<sup>Optional</sup> <a name="from_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.fromInput"></a>

```python
from_input: DbtProjectFrom
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom">DbtProjectFrom</a>

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `name_input`<sup>Optional</sup> <a name="name_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.nameInput"></a>

```python
name_input: str
```

- *Type:* str

---

##### `schema_input`<sup>Optional</sup> <a name="schema_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.schemaInput"></a>

```python
schema_input: str
```

- *Type:* str

---

##### `timeouts_input`<sup>Optional</sup> <a name="timeouts_input" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.timeoutsInput"></a>

```python
timeouts_input: IResolvable | DbtProjectTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts">DbtProjectTimeouts</a>

---

##### `auto_compile`<sup>Required</sup> <a name="auto_compile" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.autoCompile"></a>

```python
auto_compile: str
```

- *Type:* str

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `database`<sup>Required</sup> <a name="database" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.database"></a>

```python
database: str
```

- *Type:* str

---

##### `dbt_version`<sup>Required</sup> <a name="dbt_version" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.dbtVersion"></a>

```python
dbt_version: str
```

- *Type:* str

---

##### `default_environment`<sup>Required</sup> <a name="default_environment" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultEnvironment"></a>

```python
default_environment: str
```

- *Type:* str

---

##### `default_target`<sup>Required</sup> <a name="default_target" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultTarget"></a>

```python
default_target: str
```

- *Type:* str

---

##### `default_writeback`<sup>Required</sup> <a name="default_writeback" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.defaultWriteback"></a>

```python
default_writeback: str
```

- *Type:* str

---

##### `external_access_integrations`<sup>Required</sup> <a name="external_access_integrations" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.externalAccessIntegrations"></a>

```python
external_access_integrations: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `schema`<sup>Required</sup> <a name="schema" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.schema"></a>

```python
schema: str
```

- *Type:* str

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProject.property.tfResourceType">tfResourceType</a></code> | <code>str</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.dbtProject.DbtProject.property.tfResourceType"></a>

```python
tfResourceType: str
```

- *Type:* str

---

## Structs <a name="Structs" id="Structs"></a>

### DbtProjectConfig <a name="DbtProjectConfig" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectConfig(
  connection: SSHProvisionerConnection | WinrmProvisionerConnection = None,
  count: typing.Union[int, float] | TerraformCount = None,
  depends_on: typing.List[ITerraformDependable] = None,
  for_each: ITerraformIterator = None,
  lifecycle: TerraformResourceLifecycle = None,
  provider: TerraformProvider = None,
  provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner] = None,
  database: str,
  from: DbtProjectFrom,
  name: str,
  schema: str,
  auto_compile: str = None,
  comment: str = None,
  dbt_version: str = None,
  default_environment: str = None,
  default_target: str = None,
  default_writeback: str = None,
  external_access_integrations: typing.List[str] = None,
  id: str = None,
  timeouts: DbtProjectTimeouts = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.count">count</a></code> | <code>typing.Union[int, float] \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.dependsOn">depends_on</a></code> | <code>typing.List[cdktn.ITerraformDependable]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.forEach">for_each</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.provisioners">provisioners</a></code> | <code>typing.List[cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.database">database</a></code> | <code>str</code> | The database in which to create the dbt project. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.from">from</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom">DbtProjectFrom</a></code> | from block. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.name">name</a></code> | <code>str</code> | Specifies the identifier for the dbt project; |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.schema">schema</a></code> | <code>str</code> | The schema in which to create the dbt project. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.autoCompile">auto_compile</a></code> | <code>str</code> | (Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether Snowflake compiles the dbt project after deployment. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.comment">comment</a></code> | <code>str</code> | Specifies a comment for the dbt project. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.dbtVersion">dbt_version</a></code> | <code>str</code> | Specifies the dbt version of the dbt project object. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.defaultEnvironment">default_environment</a></code> | <code>str</code> | Specifies the default environment from the `env.yml` file of the dbt project. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.defaultTarget">default_target</a></code> | <code>str</code> | Specifies the default target (profile) used for compilation and execution, such as `prod` or `dev`. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.defaultWriteback">default_writeback</a></code> | <code>str</code> | (Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether executions write the generated target and log files back to the live version by default. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.externalAccessIntegrations">external_access_integrations</a></code> | <code>typing.List[str]</code> | Specifies the external access integrations the dbt project is allowed to use to pull remote dependencies from the dbt package hub or GitHub. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.id">id</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id \| DbtProject#id}. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts">DbtProjectTimeouts</a></code> | timeouts block. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.connection"></a>

```python
connection: SSHProvisionerConnection | WinrmProvisionerConnection
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.count"></a>

```python
count: typing.Union[int, float] | TerraformCount
```

- *Type:* typing.Union[int, float] | cdktn.TerraformCount

---

##### `depends_on`<sup>Optional</sup> <a name="depends_on" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.dependsOn"></a>

```python
depends_on: typing.List[ITerraformDependable]
```

- *Type:* typing.List[cdktn.ITerraformDependable]

---

##### `for_each`<sup>Optional</sup> <a name="for_each" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.forEach"></a>

```python
for_each: ITerraformIterator
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.lifecycle"></a>

```python
lifecycle: TerraformResourceLifecycle
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.provider"></a>

```python
provider: TerraformProvider
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.provisioners"></a>

```python
provisioners: typing.List[FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner]
```

- *Type:* typing.List[cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner]

---

##### `database`<sup>Required</sup> <a name="database" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.database"></a>

```python
database: str
```

- *Type:* str

The database in which to create the dbt project.

Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#database | DbtProject#database}

---

##### `from`<sup>Required</sup> <a name="from" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.from"></a>

```python
from: DbtProjectFrom
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom">DbtProjectFrom</a>

from block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#from | DbtProject#from}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.name"></a>

```python
name: str
```

- *Type:* str

Specifies the identifier for the dbt project;

must be unique for the schema in which the dbt project is created. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#name | DbtProject#name}

---

##### `schema`<sup>Required</sup> <a name="schema" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.schema"></a>

```python
schema: str
```

- *Type:* str

The schema in which to create the dbt project.

Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#schema | DbtProject#schema}

---

##### `auto_compile`<sup>Optional</sup> <a name="auto_compile" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.autoCompile"></a>

```python
auto_compile: str
```

- *Type:* str

(Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether Snowflake compiles the dbt project after deployment.

Available options are: "true" or "false". When the value is not set in the configuration the provider will put "default" there which means to use the Snowflake default for this value.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#auto_compile | DbtProject#auto_compile}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.comment"></a>

```python
comment: str
```

- *Type:* str

Specifies a comment for the dbt project.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#comment | DbtProject#comment}

---

##### `dbt_version`<sup>Optional</sup> <a name="dbt_version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.dbtVersion"></a>

```python
dbt_version: str
```

- *Type:* str

Specifies the dbt version of the dbt project object.

When it is not set, Snowflake uses the DEFAULT_DBT_VERSION account parameter.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#dbt_version | DbtProject#dbt_version}

---

##### `default_environment`<sup>Optional</sup> <a name="default_environment" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.defaultEnvironment"></a>

```python
default_environment: str
```

- *Type:* str

Specifies the default environment from the `env.yml` file of the dbt project.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#default_environment | DbtProject#default_environment}

---

##### `default_target`<sup>Optional</sup> <a name="default_target" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.defaultTarget"></a>

```python
default_target: str
```

- *Type:* str

Specifies the default target (profile) used for compilation and execution, such as `prod` or `dev`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#default_target | DbtProject#default_target}

---

##### `default_writeback`<sup>Optional</sup> <a name="default_writeback" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.defaultWriteback"></a>

```python
default_writeback: str
```

- *Type:* str

(Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether executions write the generated target and log files back to the live version by default.

Available options are: "true" or "false". When the value is not set in the configuration the provider will put "default" there which means to use the Snowflake default for this value.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#default_writeback | DbtProject#default_writeback}

---

##### `external_access_integrations`<sup>Optional</sup> <a name="external_access_integrations" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.externalAccessIntegrations"></a>

```python
external_access_integrations: typing.List[str]
```

- *Type:* typing.List[str]

Specifies the external access integrations the dbt project is allowed to use to pull remote dependencies from the dbt package hub or GitHub.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#external_access_integrations | DbtProject#external_access_integrations}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.id"></a>

```python
id: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.dbtProject.DbtProjectConfig.property.timeouts"></a>

```python
timeouts: DbtProjectTimeouts
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts">DbtProjectTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#timeouts | DbtProject#timeouts}

---

### DbtProjectDescribeOutput <a name="DbtProjectDescribeOutput" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectDescribeOutput()
```


### DbtProjectFrom <a name="DbtProjectFrom" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFrom"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFrom.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFrom(
  dbt_project: DbtProjectFromDbtProject = None,
  git_repository: DbtProjectFromGitRepository = None,
  stage: DbtProjectFromStage = None,
  workspace: DbtProjectFromWorkspace = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom.property.dbtProject">dbt_project</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject">DbtProjectFromDbtProject</a></code> | dbt_project block. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom.property.gitRepository">git_repository</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository">DbtProjectFromGitRepository</a></code> | git_repository block. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom.property.stage">stage</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage">DbtProjectFromStage</a></code> | stage block. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom.property.workspace">workspace</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace">DbtProjectFromWorkspace</a></code> | workspace block. |

---

##### `dbt_project`<sup>Optional</sup> <a name="dbt_project" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFrom.property.dbtProject"></a>

```python
dbt_project: DbtProjectFromDbtProject
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject">DbtProjectFromDbtProject</a>

dbt_project block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#dbt_project | DbtProject#dbt_project}

---

##### `git_repository`<sup>Optional</sup> <a name="git_repository" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFrom.property.gitRepository"></a>

```python
git_repository: DbtProjectFromGitRepository
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository">DbtProjectFromGitRepository</a>

git_repository block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#git_repository | DbtProject#git_repository}

---

##### `stage`<sup>Optional</sup> <a name="stage" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFrom.property.stage"></a>

```python
stage: DbtProjectFromStage
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage">DbtProjectFromStage</a>

stage block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#stage | DbtProject#stage}

---

##### `workspace`<sup>Optional</sup> <a name="workspace" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFrom.property.workspace"></a>

```python
workspace: DbtProjectFromWorkspace
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace">DbtProjectFromWorkspace</a>

workspace block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#workspace | DbtProject#workspace}

---

### DbtProjectFromDbtProject <a name="DbtProjectFromDbtProject" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFromDbtProject(
  id: str,
  version: str,
  path: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject.property.id">id</a></code> | <code>str</code> | Identifier of the dbt project. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject.property.version">version</a></code> | <code>str</code> | Specifies the version of the dbt project: `live`, `last`, `head`, or a committed version like `version$1`. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject.property.path">path</a></code> | <code>str</code> | Specifies the path to the dbt project in the version, without a slash at the beginning or at the end. |

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject.property.id"></a>

```python
id: str
```

- *Type:* str

Identifier of the dbt project.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `version`<sup>Required</sup> <a name="version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject.property.version"></a>

```python
version: str
```

- *Type:* str

Specifies the version of the dbt project: `live`, `last`, `head`, or a committed version like `version$1`.

Snowflake replaces `head` with `live` and `last` with the last version at the time of the deployment, and the project does not follow later versions, so the plan stays empty until the configuration changes. To deploy a newer version, set its number, or change `head` to `last` or the other way.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#version | DbtProject#version}

---

##### `path`<sup>Optional</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject.property.path"></a>

```python
path: str
```

- *Type:* str

Specifies the path to the dbt project in the version, without a slash at the beginning or at the end.

When it is not set, the project is at the root.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#path | DbtProject#path}

---

### DbtProjectFromGitRepository <a name="DbtProjectFromGitRepository" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFromGitRepository(
  id: str,
  path: str
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository.property.id">id</a></code> | <code>str</code> | Identifier of the Git repository. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository.property.path">path</a></code> | <code>str</code> | Specifies the branch and the path to the dbt project in the repository, without a slash at the beginning or at the end, for example `branches/main/dbt`. |

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository.property.id"></a>

```python
id: str
```

- *Type:* str

Identifier of the Git repository.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository.property.path"></a>

```python
path: str
```

- *Type:* str

Specifies the branch and the path to the dbt project in the repository, without a slash at the beginning or at the end, for example `branches/main/dbt`.

Snowflake accepts only a branch. A branch name with a slash has to be quoted: `branches/"feat/x"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#path | DbtProject#path}

---

### DbtProjectFromStage <a name="DbtProjectFromStage" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFromStage(
  id: str,
  path: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage.property.id">id</a></code> | <code>str</code> | Identifier of the stage. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage.property.path">path</a></code> | <code>str</code> | Specifies the path to the dbt project in the stage, without a slash at the beginning or at the end. |

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage.property.id"></a>

```python
id: str
```

- *Type:* str

Identifier of the stage.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `path`<sup>Optional</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage.property.path"></a>

```python
path: str
```

- *Type:* str

Specifies the path to the dbt project in the stage, without a slash at the beginning or at the end.

When it is not set, the project is at the root of the stage.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#path | DbtProject#path}

---

### DbtProjectFromWorkspace <a name="DbtProjectFromWorkspace" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFromWorkspace(
  id: str,
  version: str,
  path: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace.property.id">id</a></code> | <code>str</code> | Identifier of the workspace. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace.property.version">version</a></code> | <code>str</code> | Specifies the version of the workspace: `head`, `last`, `live`, or a committed version like `version$2`. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace.property.path">path</a></code> | <code>str</code> | Specifies the path to the dbt project in the workspace, without a slash at the beginning or at the end. |

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace.property.id"></a>

```python
id: str
```

- *Type:* str

Identifier of the workspace.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `version`<sup>Required</sup> <a name="version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace.property.version"></a>

```python
version: str
```

- *Type:* str

Specifies the version of the workspace: `head`, `last`, `live`, or a committed version like `version$2`.

`head` is the live version when the workspace has one, and the last committed version otherwise. `last` is the last committed version. Snowflake deploys the project from the version that `head` or `last` resolves to at that moment, and the project does not follow later commits, so the plan stays empty until the configuration changes. To deploy a newer version, set its number, or change `head` to `last` or the other way. `live` is the version that is being edited, and it has no number: the project keeps the location `live` after the live version is committed or aborted, so it does not show whether the project matches the live version now.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#version | DbtProject#version}

---

##### `path`<sup>Optional</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace.property.path"></a>

```python
path: str
```

- *Type:* str

Specifies the path to the dbt project in the workspace, without a slash at the beginning or at the end.

When it is not set, the project is at the root of the workspace.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#path | DbtProject#path}

---

### DbtProjectShowOutput <a name="DbtProjectShowOutput" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutput.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectShowOutput()
```


### DbtProjectTimeouts <a name="DbtProjectTimeouts" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectTimeouts(
  create: str = None,
  delete: str = None,
  read: str = None,
  update: str = None
)
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts.property.create">create</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#create \| DbtProject#create}. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts.property.delete">delete</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#delete \| DbtProject#delete}. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts.property.read">read</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#read \| DbtProject#read}. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts.property.update">update</a></code> | <code>str</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#update \| DbtProject#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts.property.create"></a>

```python
create: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#create | DbtProject#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts.property.delete"></a>

```python
delete: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#delete | DbtProject#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts.property.read"></a>

```python
read: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#read | DbtProject#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts.property.update"></a>

```python
update: str
```

- *Type:* str

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#update | DbtProject#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### DbtProjectDescribeOutputList <a name="DbtProjectDescribeOutputList" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectDescribeOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> DbtProjectDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### DbtProjectDescribeOutputOutputReference <a name="DbtProjectDescribeOutputOutputReference" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectDescribeOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.autoCompile">auto_compile</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.dbtSnowflakeVersion">dbt_snowflake_version</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.dbtVersion">dbt_version</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultEnvironment">default_environment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultTarget">default_target</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersion">default_version</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersionAlias">default_version_alias</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersionLocationUri">default_version_location_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersionName">default_version_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersionSourceLocationUri">default_version_source_location_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultWriteback">default_writeback</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.externalAccessIntegrations">external_access_integrations</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.lastDeployedFrom">last_deployed_from</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.owner">owner</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutput">DbtProjectDescribeOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `auto_compile`<sup>Required</sup> <a name="auto_compile" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.autoCompile"></a>

```python
auto_compile: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `dbt_snowflake_version`<sup>Required</sup> <a name="dbt_snowflake_version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.dbtSnowflakeVersion"></a>

```python
dbt_snowflake_version: str
```

- *Type:* str

---

##### `dbt_version`<sup>Required</sup> <a name="dbt_version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.dbtVersion"></a>

```python
dbt_version: str
```

- *Type:* str

---

##### `default_environment`<sup>Required</sup> <a name="default_environment" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultEnvironment"></a>

```python
default_environment: str
```

- *Type:* str

---

##### `default_target`<sup>Required</sup> <a name="default_target" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultTarget"></a>

```python
default_target: str
```

- *Type:* str

---

##### `default_version`<sup>Required</sup> <a name="default_version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersion"></a>

```python
default_version: str
```

- *Type:* str

---

##### `default_version_alias`<sup>Required</sup> <a name="default_version_alias" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersionAlias"></a>

```python
default_version_alias: str
```

- *Type:* str

---

##### `default_version_location_uri`<sup>Required</sup> <a name="default_version_location_uri" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersionLocationUri"></a>

```python
default_version_location_uri: str
```

- *Type:* str

---

##### `default_version_name`<sup>Required</sup> <a name="default_version_name" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersionName"></a>

```python
default_version_name: str
```

- *Type:* str

---

##### `default_version_source_location_uri`<sup>Required</sup> <a name="default_version_source_location_uri" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultVersionSourceLocationUri"></a>

```python
default_version_source_location_uri: str
```

- *Type:* str

---

##### `default_writeback`<sup>Required</sup> <a name="default_writeback" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.defaultWriteback"></a>

```python
default_writeback: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `external_access_integrations`<sup>Required</sup> <a name="external_access_integrations" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.externalAccessIntegrations"></a>

```python
external_access_integrations: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `last_deployed_from`<sup>Required</sup> <a name="last_deployed_from" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.lastDeployedFrom"></a>

```python
last_deployed_from: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `owner`<sup>Required</sup> <a name="owner" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.owner"></a>

```python
owner: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutputOutputReference.property.internalValue"></a>

```python
internal_value: DbtProjectDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectDescribeOutput">DbtProjectDescribeOutput</a>

---


### DbtProjectFromDbtProjectOutputReference <a name="DbtProjectFromDbtProjectOutputReference" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFromDbtProjectOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.resetPath">reset_path</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `reset_path` <a name="reset_path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.resetPath"></a>

```python
def reset_path() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.pathInput">path_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.versionInput">version_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.path">path</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.version">version</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject">DbtProjectFromDbtProject</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `path_input`<sup>Optional</sup> <a name="path_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.pathInput"></a>

```python
path_input: str
```

- *Type:* str

---

##### `version_input`<sup>Optional</sup> <a name="version_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.versionInput"></a>

```python
version_input: str
```

- *Type:* str

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.path"></a>

```python
path: str
```

- *Type:* str

---

##### `version`<sup>Required</sup> <a name="version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.version"></a>

```python
version: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference.property.internalValue"></a>

```python
internal_value: DbtProjectFromDbtProject
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject">DbtProjectFromDbtProject</a>

---


### DbtProjectFromGitRepositoryOutputReference <a name="DbtProjectFromGitRepositoryOutputReference" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFromGitRepositoryOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.pathInput">path_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.path">path</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository">DbtProjectFromGitRepository</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `path_input`<sup>Optional</sup> <a name="path_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.pathInput"></a>

```python
path_input: str
```

- *Type:* str

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.path"></a>

```python
path: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference.property.internalValue"></a>

```python
internal_value: DbtProjectFromGitRepository
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository">DbtProjectFromGitRepository</a>

---


### DbtProjectFromOutputReference <a name="DbtProjectFromOutputReference" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFromOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putDbtProject">put_dbt_project</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putGitRepository">put_git_repository</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putStage">put_stage</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putWorkspace">put_workspace</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resetDbtProject">reset_dbt_project</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resetGitRepository">reset_git_repository</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resetStage">reset_stage</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resetWorkspace">reset_workspace</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `put_dbt_project` <a name="put_dbt_project" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putDbtProject"></a>

```python
def put_dbt_project(
  id: str,
  version: str,
  path: str = None
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putDbtProject.parameter.id"></a>

- *Type:* str

Identifier of the dbt project.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

###### `version`<sup>Required</sup> <a name="version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putDbtProject.parameter.version"></a>

- *Type:* str

Specifies the version of the dbt project: `live`, `last`, `head`, or a committed version like `version$1`.

Snowflake replaces `head` with `live` and `last` with the last version at the time of the deployment, and the project does not follow later versions, so the plan stays empty until the configuration changes. To deploy a newer version, set its number, or change `head` to `last` or the other way.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#version | DbtProject#version}

---

###### `path`<sup>Optional</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putDbtProject.parameter.path"></a>

- *Type:* str

Specifies the path to the dbt project in the version, without a slash at the beginning or at the end.

When it is not set, the project is at the root.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#path | DbtProject#path}

---

##### `put_git_repository` <a name="put_git_repository" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putGitRepository"></a>

```python
def put_git_repository(
  id: str,
  path: str
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putGitRepository.parameter.id"></a>

- *Type:* str

Identifier of the Git repository.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putGitRepository.parameter.path"></a>

- *Type:* str

Specifies the branch and the path to the dbt project in the repository, without a slash at the beginning or at the end, for example `branches/main/dbt`.

Snowflake accepts only a branch. A branch name with a slash has to be quoted: `branches/"feat/x"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#path | DbtProject#path}

---

##### `put_stage` <a name="put_stage" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putStage"></a>

```python
def put_stage(
  id: str,
  path: str = None
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putStage.parameter.id"></a>

- *Type:* str

Identifier of the stage.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

###### `path`<sup>Optional</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putStage.parameter.path"></a>

- *Type:* str

Specifies the path to the dbt project in the stage, without a slash at the beginning or at the end.

When it is not set, the project is at the root of the stage.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#path | DbtProject#path}

---

##### `put_workspace` <a name="put_workspace" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putWorkspace"></a>

```python
def put_workspace(
  id: str,
  version: str,
  path: str = None
) -> None
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putWorkspace.parameter.id"></a>

- *Type:* str

Identifier of the workspace.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#id | DbtProject#id}

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

###### `version`<sup>Required</sup> <a name="version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putWorkspace.parameter.version"></a>

- *Type:* str

Specifies the version of the workspace: `head`, `last`, `live`, or a committed version like `version$2`.

`head` is the live version when the workspace has one, and the last committed version otherwise. `last` is the last committed version. Snowflake deploys the project from the version that `head` or `last` resolves to at that moment, and the project does not follow later commits, so the plan stays empty until the configuration changes. To deploy a newer version, set its number, or change `head` to `last` or the other way. `live` is the version that is being edited, and it has no number: the project keeps the location `live` after the live version is committed or aborted, so it does not show whether the project matches the live version now.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#version | DbtProject#version}

---

###### `path`<sup>Optional</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.putWorkspace.parameter.path"></a>

- *Type:* str

Specifies the path to the dbt project in the workspace, without a slash at the beginning or at the end.

When it is not set, the project is at the root of the workspace.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/dbt_project#path | DbtProject#path}

---

##### `reset_dbt_project` <a name="reset_dbt_project" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resetDbtProject"></a>

```python
def reset_dbt_project() -> None
```

##### `reset_git_repository` <a name="reset_git_repository" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resetGitRepository"></a>

```python
def reset_git_repository() -> None
```

##### `reset_stage` <a name="reset_stage" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resetStage"></a>

```python
def reset_stage() -> None
```

##### `reset_workspace` <a name="reset_workspace" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.resetWorkspace"></a>

```python
def reset_workspace() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.dbtProject">dbt_project</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference">DbtProjectFromDbtProjectOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.gitRepository">git_repository</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference">DbtProjectFromGitRepositoryOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.stage">stage</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference">DbtProjectFromStageOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.workspace">workspace</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference">DbtProjectFromWorkspaceOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.dbtProjectInput">dbt_project_input</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject">DbtProjectFromDbtProject</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.gitRepositoryInput">git_repository_input</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository">DbtProjectFromGitRepository</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.stageInput">stage_input</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage">DbtProjectFromStage</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.workspaceInput">workspace_input</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace">DbtProjectFromWorkspace</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom">DbtProjectFrom</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `dbt_project`<sup>Required</sup> <a name="dbt_project" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.dbtProject"></a>

```python
dbt_project: DbtProjectFromDbtProjectOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProjectOutputReference">DbtProjectFromDbtProjectOutputReference</a>

---

##### `git_repository`<sup>Required</sup> <a name="git_repository" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.gitRepository"></a>

```python
git_repository: DbtProjectFromGitRepositoryOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepositoryOutputReference">DbtProjectFromGitRepositoryOutputReference</a>

---

##### `stage`<sup>Required</sup> <a name="stage" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.stage"></a>

```python
stage: DbtProjectFromStageOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference">DbtProjectFromStageOutputReference</a>

---

##### `workspace`<sup>Required</sup> <a name="workspace" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.workspace"></a>

```python
workspace: DbtProjectFromWorkspaceOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference">DbtProjectFromWorkspaceOutputReference</a>

---

##### `dbt_project_input`<sup>Optional</sup> <a name="dbt_project_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.dbtProjectInput"></a>

```python
dbt_project_input: DbtProjectFromDbtProject
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromDbtProject">DbtProjectFromDbtProject</a>

---

##### `git_repository_input`<sup>Optional</sup> <a name="git_repository_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.gitRepositoryInput"></a>

```python
git_repository_input: DbtProjectFromGitRepository
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromGitRepository">DbtProjectFromGitRepository</a>

---

##### `stage_input`<sup>Optional</sup> <a name="stage_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.stageInput"></a>

```python
stage_input: DbtProjectFromStage
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage">DbtProjectFromStage</a>

---

##### `workspace_input`<sup>Optional</sup> <a name="workspace_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.workspaceInput"></a>

```python
workspace_input: DbtProjectFromWorkspace
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace">DbtProjectFromWorkspace</a>

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromOutputReference.property.internalValue"></a>

```python
internal_value: DbtProjectFrom
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFrom">DbtProjectFrom</a>

---


### DbtProjectFromStageOutputReference <a name="DbtProjectFromStageOutputReference" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFromStageOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.resetPath">reset_path</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `reset_path` <a name="reset_path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.resetPath"></a>

```python
def reset_path() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.pathInput">path_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.path">path</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage">DbtProjectFromStage</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `path_input`<sup>Optional</sup> <a name="path_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.pathInput"></a>

```python
path_input: str
```

- *Type:* str

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.path"></a>

```python
path: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromStageOutputReference.property.internalValue"></a>

```python
internal_value: DbtProjectFromStage
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromStage">DbtProjectFromStage</a>

---


### DbtProjectFromWorkspaceOutputReference <a name="DbtProjectFromWorkspaceOutputReference" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectFromWorkspaceOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.resetPath">reset_path</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `reset_path` <a name="reset_path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.resetPath"></a>

```python
def reset_path() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.idInput">id_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.pathInput">path_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.versionInput">version_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.id">id</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.path">path</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.version">version</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace">DbtProjectFromWorkspace</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `id_input`<sup>Optional</sup> <a name="id_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.idInput"></a>

```python
id_input: str
```

- *Type:* str

---

##### `path_input`<sup>Optional</sup> <a name="path_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.pathInput"></a>

```python
path_input: str
```

- *Type:* str

---

##### `version_input`<sup>Optional</sup> <a name="version_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.versionInput"></a>

```python
version_input: str
```

- *Type:* str

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.id"></a>

```python
id: str
```

- *Type:* str

---

##### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.path"></a>

```python
path: str
```

- *Type:* str

---

##### `version`<sup>Required</sup> <a name="version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.version"></a>

```python
version: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspaceOutputReference.property.internalValue"></a>

```python
internal_value: DbtProjectFromWorkspace
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectFromWorkspace">DbtProjectFromWorkspace</a>

---


### DbtProjectShowOutputList <a name="DbtProjectShowOutputList" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectShowOutputList(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  wraps_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.Initializer.parameter.wrapsSet">wraps_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `wraps_set`<sup>Required</sup> <a name="wraps_set" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.allWithMapKey">all_with_map_key</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.get">get</a></code> | *No description.* |

---

##### `all_with_map_key` <a name="all_with_map_key" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.allWithMapKey"></a>

```python
def all_with_map_key(
  map_key_attribute_name: str
) -> DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `map_key_attribute_name`<sup>Required</sup> <a name="map_key_attribute_name" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* str

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.get"></a>

```python
def get(
  index: typing.Union[int, float]
) -> DbtProjectShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.get.parameter.index"></a>

- *Type:* typing.Union[int, float]

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputList.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---


### DbtProjectShowOutputOutputReference <a name="DbtProjectShowOutputOutputReference" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectShowOutputOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str,
  complex_object_index: typing.Union[int, float],
  complex_object_is_from_set: bool
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complex_object_index</a></code> | <code>typing.Union[int, float]</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complex_object_is_from_set</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

##### `complex_object_index`<sup>Required</sup> <a name="complex_object_index" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* typing.Union[int, float]

the index of this item in the list.

---

##### `complex_object_is_from_set`<sup>Required</sup> <a name="complex_object_is_from_set" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.autoCompile">auto_compile</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.comment">comment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.createdOn">created_on</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.databaseName">database_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.dbtSnowflakeVersion">dbt_snowflake_version</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.dbtVersion">dbt_version</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultEnvironment">default_environment</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultTarget">default_target</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersion">default_version</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersionAlias">default_version_alias</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersionLocationUri">default_version_location_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersionName">default_version_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersionSourceLocationUri">default_version_source_location_uri</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultWriteback">default_writeback</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.externalAccessIntegrations">external_access_integrations</a></code> | <code>typing.List[str]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.lastDeployedFrom">last_deployed_from</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.name">name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.owner">owner</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.schemaName">schema_name</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.updatedOn">updated_on</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.internalValue">internal_value</a></code> | <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutput">DbtProjectShowOutput</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `auto_compile`<sup>Required</sup> <a name="auto_compile" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.autoCompile"></a>

```python
auto_compile: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.comment"></a>

```python
comment: str
```

- *Type:* str

---

##### `created_on`<sup>Required</sup> <a name="created_on" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.createdOn"></a>

```python
created_on: str
```

- *Type:* str

---

##### `database_name`<sup>Required</sup> <a name="database_name" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.databaseName"></a>

```python
database_name: str
```

- *Type:* str

---

##### `dbt_snowflake_version`<sup>Required</sup> <a name="dbt_snowflake_version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.dbtSnowflakeVersion"></a>

```python
dbt_snowflake_version: str
```

- *Type:* str

---

##### `dbt_version`<sup>Required</sup> <a name="dbt_version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.dbtVersion"></a>

```python
dbt_version: str
```

- *Type:* str

---

##### `default_environment`<sup>Required</sup> <a name="default_environment" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultEnvironment"></a>

```python
default_environment: str
```

- *Type:* str

---

##### `default_target`<sup>Required</sup> <a name="default_target" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultTarget"></a>

```python
default_target: str
```

- *Type:* str

---

##### `default_version`<sup>Required</sup> <a name="default_version" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersion"></a>

```python
default_version: str
```

- *Type:* str

---

##### `default_version_alias`<sup>Required</sup> <a name="default_version_alias" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersionAlias"></a>

```python
default_version_alias: str
```

- *Type:* str

---

##### `default_version_location_uri`<sup>Required</sup> <a name="default_version_location_uri" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersionLocationUri"></a>

```python
default_version_location_uri: str
```

- *Type:* str

---

##### `default_version_name`<sup>Required</sup> <a name="default_version_name" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersionName"></a>

```python
default_version_name: str
```

- *Type:* str

---

##### `default_version_source_location_uri`<sup>Required</sup> <a name="default_version_source_location_uri" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultVersionSourceLocationUri"></a>

```python
default_version_source_location_uri: str
```

- *Type:* str

---

##### `default_writeback`<sup>Required</sup> <a name="default_writeback" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.defaultWriteback"></a>

```python
default_writeback: IResolvable
```

- *Type:* cdktn.IResolvable

---

##### `external_access_integrations`<sup>Required</sup> <a name="external_access_integrations" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.externalAccessIntegrations"></a>

```python
external_access_integrations: typing.List[str]
```

- *Type:* typing.List[str]

---

##### `last_deployed_from`<sup>Required</sup> <a name="last_deployed_from" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.lastDeployedFrom"></a>

```python
last_deployed_from: str
```

- *Type:* str

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.name"></a>

```python
name: str
```

- *Type:* str

---

##### `owner`<sup>Required</sup> <a name="owner" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.owner"></a>

```python
owner: str
```

- *Type:* str

---

##### `schema_name`<sup>Required</sup> <a name="schema_name" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.schemaName"></a>

```python
schema_name: str
```

- *Type:* str

---

##### `updated_on`<sup>Required</sup> <a name="updated_on" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.updatedOn"></a>

```python
updated_on: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutputOutputReference.property.internalValue"></a>

```python
internal_value: DbtProjectShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectShowOutput">DbtProjectShowOutput</a>

---


### DbtProjectTimeoutsOutputReference <a name="DbtProjectTimeoutsOutputReference" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.Initializer"></a>

```python
from cdktn_provider_snowflake import dbt_project

dbtProject.DbtProjectTimeoutsOutputReference(
  terraform_resource: IInterpolatingParent,
  terraform_attribute: str
)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.Initializer.parameter.terraformResource">terraform_resource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraform_attribute</a></code> | <code>str</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraform_resource`<sup>Required</sup> <a name="terraform_resource" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* str

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.computeFqn">compute_fqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getAnyMapAttribute">get_any_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getBooleanAttribute">get_boolean_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getBooleanMapAttribute">get_boolean_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getListAttribute">get_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getNumberAttribute">get_number_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getNumberListAttribute">get_number_list_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getNumberMapAttribute">get_number_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getStringAttribute">get_string_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getStringMapAttribute">get_string_map_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.interpolationForAttribute">interpolation_for_attribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.toString">to_string</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resetCreate">reset_create</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resetDelete">reset_delete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resetRead">reset_read</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resetUpdate">reset_update</a></code> | *No description.* |

---

##### `compute_fqn` <a name="compute_fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.computeFqn"></a>

```python
def compute_fqn() -> str
```

##### `get_any_map_attribute` <a name="get_any_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getAnyMapAttribute"></a>

```python
def get_any_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Any]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_attribute` <a name="get_boolean_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getBooleanAttribute"></a>

```python
def get_boolean_attribute(
  terraform_attribute: str
) -> IResolvable
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_boolean_map_attribute` <a name="get_boolean_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getBooleanMapAttribute"></a>

```python
def get_boolean_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[bool]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_list_attribute` <a name="get_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getListAttribute"></a>

```python
def get_list_attribute(
  terraform_attribute: str
) -> typing.List[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_attribute` <a name="get_number_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getNumberAttribute"></a>

```python
def get_number_attribute(
  terraform_attribute: str
) -> typing.Union[int, float]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_list_attribute` <a name="get_number_list_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getNumberListAttribute"></a>

```python
def get_number_list_attribute(
  terraform_attribute: str
) -> typing.List[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_number_map_attribute` <a name="get_number_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getNumberMapAttribute"></a>

```python
def get_number_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[typing.Union[int, float]]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_attribute` <a name="get_string_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getStringAttribute"></a>

```python
def get_string_attribute(
  terraform_attribute: str
) -> str
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `get_string_map_attribute` <a name="get_string_map_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getStringMapAttribute"></a>

```python
def get_string_map_attribute(
  terraform_attribute: str
) -> typing.Mapping[str]
```

###### `terraform_attribute`<sup>Required</sup> <a name="terraform_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* str

---

##### `interpolation_for_attribute` <a name="interpolation_for_attribute" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.interpolationForAttribute"></a>

```python
def interpolation_for_attribute(
  property: str
) -> IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* str

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resolve"></a>

```python
def resolve(
  _context: IResolveContext
) -> typing.Any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `to_string` <a name="to_string" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.toString"></a>

```python
def to_string() -> str
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `reset_create` <a name="reset_create" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resetCreate"></a>

```python
def reset_create() -> None
```

##### `reset_delete` <a name="reset_delete" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resetDelete"></a>

```python
def reset_delete() -> None
```

##### `reset_read` <a name="reset_read" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resetRead"></a>

```python
def reset_read() -> None
```

##### `reset_update` <a name="reset_update" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.resetUpdate"></a>

```python
def reset_update() -> None
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.creationStack">creation_stack</a></code> | <code>typing.List[str]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.createInput">create_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.deleteInput">delete_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.readInput">read_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.updateInput">update_input</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.create">create</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.delete">delete</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.read">read</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.update">update</a></code> | <code>str</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.internalValue">internal_value</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts">DbtProjectTimeouts</a></code> | *No description.* |

---

##### `creation_stack`<sup>Required</sup> <a name="creation_stack" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.creationStack"></a>

```python
creation_stack: typing.List[str]
```

- *Type:* typing.List[str]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.fqn"></a>

```python
fqn: str
```

- *Type:* str

---

##### `create_input`<sup>Optional</sup> <a name="create_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.createInput"></a>

```python
create_input: str
```

- *Type:* str

---

##### `delete_input`<sup>Optional</sup> <a name="delete_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.deleteInput"></a>

```python
delete_input: str
```

- *Type:* str

---

##### `read_input`<sup>Optional</sup> <a name="read_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.readInput"></a>

```python
read_input: str
```

- *Type:* str

---

##### `update_input`<sup>Optional</sup> <a name="update_input" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.updateInput"></a>

```python
update_input: str
```

- *Type:* str

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.create"></a>

```python
create: str
```

- *Type:* str

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.delete"></a>

```python
delete: str
```

- *Type:* str

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.read"></a>

```python
read: str
```

- *Type:* str

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.update"></a>

```python
update: str
```

- *Type:* str

---

##### `internal_value`<sup>Optional</sup> <a name="internal_value" id="@cdktn/provider-snowflake.dbtProject.DbtProjectTimeoutsOutputReference.property.internalValue"></a>

```python
internal_value: IResolvable | DbtProjectTimeouts
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.dbtProject.DbtProjectTimeouts">DbtProjectTimeouts</a>

---



