# `dataSnowflakeNotificationIntegrations` Submodule <a name="`dataSnowflakeNotificationIntegrations` Submodule" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### DataSnowflakeNotificationIntegrations <a name="DataSnowflakeNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations"></a>

- *Implements:* github.com/aws/constructs-go/constructs/v10.IConstruct, github.com/aws/constructs-go/constructs/v10.IDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformResource, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations | snowflake_notification_integrations}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.NewDataSnowflakeNotificationIntegrations(scope Construct, id *string, config DataSnowflakeNotificationIntegrationsConfig) DataSnowflakeNotificationIntegrations
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope">scope</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id">id</a></code> | <code>*string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig">DataSnowflakeNotificationIntegrationsConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id"></a>

- *Type:* *string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Optional</sup> <a name="config" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig">DataSnowflakeNotificationIntegrationsConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toHclTerraform">ToHclTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn">AddDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn">InstanceFqn</a></code> | Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetId">ResetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetLike">ResetLike</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetWithDescribe">ResetWithDescribe</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toString"></a>

```go
func ToString() *string
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with"></a>

```go
func With(mixins ...IMixin) IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with.parameter.mixins"></a>

- *Type:* ...github.com/aws/constructs-go/constructs/v10.IMixin

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride"></a>

```go
func AddOverride(path *string, value interface{})
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.path"></a>

- *Type:* *string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.value"></a>

- *Type:* interface{}

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId"></a>

```go
func OverrideLogicalId(newLogicalId *string)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* *string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetOverrideLogicalId"></a>

```go
func ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toHclTerraform"></a>

```go
func ToHclTerraform() interface{}
```

Adds this resource to the terraform JSON output.

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toMetadata"></a>

```go
func ToMetadata() interface{}
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toTerraform"></a>

```go
func ToTerraform() interface{}
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn"></a>

```go
func AddDependsOn(dependency ITerraformDependable)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn.parameter.dependency"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn"></a>

```go
func InstanceFqn(key interface{}) *string
```

Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn.parameter.key"></a>

- *Type:* interface{}

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `data.type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetId"></a>

```go
func ResetId()
```

##### `ResetLike` <a name="ResetLike" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetLike"></a>

```go
func ResetLike()
```

##### `ResetWithDescribe` <a name="ResetWithDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetWithDescribe"></a>

```go
func ResetWithDescribe()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource">IsTerraformDataSource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a DataSnowflakeNotificationIntegrations resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.DataSnowflakeNotificationIntegrations_IsConstruct(x interface{}) *bool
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

- *Type:* interface{}

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.DataSnowflakeNotificationIntegrations_IsTerraformElement(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement.parameter.x"></a>

- *Type:* interface{}

---

##### `IsTerraformDataSource` <a name="IsTerraformDataSource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.DataSnowflakeNotificationIntegrations_IsTerraformDataSource(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource.parameter.x"></a>

- *Type:* interface{}

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.DataSnowflakeNotificationIntegrations_GenerateConfigForImport(scope Construct, importToId *string, importFromId *string, provider TerraformProvider) ImportableResource
```

Generates CDKTN code for importing a DataSnowflakeNotificationIntegrations resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importToId"></a>

- *Type:* *string

The construct id used in the generated config for the DataSnowflakeNotificationIntegrations to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importFromId"></a>

- *Type:* *string

The id of the existing DataSnowflakeNotificationIntegrations that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

? Optional instance of the provider where the DataSnowflakeNotificationIntegrations to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node">Node</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack">CdktfStack</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>*map[string]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType">TerraformResourceType</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn">DependsOn</a></code> | <code>*[]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations">NotificationIntegrations</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput">IdInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput">LikeInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput">WithDescribeInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id">Id</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like">Like</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe">WithDescribe</a></code> | <code>interface{}</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node"></a>

```go
func Node() Node
```

- *Type:* github.com/aws/constructs-go/constructs/v10.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack"></a>

```go
func CdktfStack() TerraformStack
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId"></a>

```go
func FriendlyUniqueId() *string
```

- *Type:* *string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments"></a>

```go
func TerraformMetaArguments() *map[string]interface{}
```

- *Type:* *map[string]interface{}

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType"></a>

```go
func TerraformResourceType() *string
```

- *Type:* *string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata"></a>

```go
func TerraformGeneratorMetadata() TerraformProviderGeneratorMetadata
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count"></a>

```go
func Count() interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn"></a>

```go
func DependsOn() *[]*string
```

- *Type:* *[]*string

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach"></a>

```go
func ForEach() ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle"></a>

```go
func Lifecycle() TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider"></a>

```go
func Provider() TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `NotificationIntegrations`<sup>Required</sup> <a name="NotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations"></a>

```go
func NotificationIntegrations() DataSnowflakeNotificationIntegrationsNotificationIntegrationsList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a>

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput"></a>

```go
func IdInput() *string
```

- *Type:* *string

---

##### `LikeInput`<sup>Optional</sup> <a name="LikeInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput"></a>

```go
func LikeInput() *string
```

- *Type:* *string

---

##### `WithDescribeInput`<sup>Optional</sup> <a name="WithDescribeInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput"></a>

```go
func WithDescribeInput() interface{}
```

- *Type:* interface{}

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

##### `Like`<sup>Required</sup> <a name="Like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like"></a>

```go
func Like() *string
```

- *Type:* *string

---

##### `WithDescribe`<sup>Required</sup> <a name="WithDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe"></a>

```go
func WithDescribe() interface{}
```

- *Type:* interface{}

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType">TfResourceType</a></code> | <code>*string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType"></a>

```go
func TfResourceType() *string
```

- *Type:* *string

---

## Structs <a name="Structs" id="Structs"></a>

### DataSnowflakeNotificationIntegrationsConfig <a name="DataSnowflakeNotificationIntegrationsConfig" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

&datasnowflakenotificationintegrations.DataSnowflakeNotificationIntegrationsConfig {
	Connection: interface{},
	Count: interface{},
	DependsOn: *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable,
	ForEach: github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator,
	Lifecycle: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle,
	Provider: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider,
	Provisioners: *[]interface{},
	Id: *string,
	Like: *string,
	WithDescribe: interface{},
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn">DependsOn</a></code> | <code>*[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id">Id</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id \| DataSnowflakeNotificationIntegrations#id}. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like">Like</a></code> | <code>*string</code> | Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`). |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe">WithDescribe</a></code> | <code>interface{}</code> | (Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection"></a>

```go
Connection interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count"></a>

```go
Count interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn"></a>

```go
DependsOn *[]ITerraformDependable
```

- *Type:* *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach"></a>

```go
ForEach ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle"></a>

```go
Lifecycle TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider"></a>

```go
Provider TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners"></a>

```go
Provisioners *[]interface{}
```

- *Type:* *[]interface{}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id"></a>

```go
Id *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id | DataSnowflakeNotificationIntegrations#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `Like`<sup>Optional</sup> <a name="Like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like"></a>

```go
Like *string
```

- *Type:* *string

Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#like | DataSnowflakeNotificationIntegrations#like}

---

##### `WithDescribe`<sup>Optional</sup> <a name="WithDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe"></a>

```go
WithDescribe interface{}
```

- *Type:* interface{}

(Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS.

The output of describe is saved to the describe_output field. By default this value is set to true.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#with_describe | DataSnowflakeNotificationIntegrations#with_describe}

---

### DataSnowflakeNotificationIntegrationsNotificationIntegrations <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

&datasnowflakenotificationintegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations {

}
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

&datasnowflakenotificationintegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput {

}
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

&datasnowflakenotificationintegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues {

}
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

&datasnowflakenotificationintegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput {

}
```


## Classes <a name="Classes" id="Classes"></a>

### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.NewDataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey"></a>

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get"></a>

```go
func Get(index *f64) DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.NewDataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active">Active</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients">AllowedRecipients</a></code> | <code>*[]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId">AwsSnsExternalId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn">AwsSnsIamUserArn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn">AwsSnsRoleArn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn">AwsSnsTopicArn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl">AzureConsentUrl</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint">AzureEventGridTopicEndpoint</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName">AzureMultiTenantAppName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri">AzureStorageQueuePrimaryUri</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients">DefaultRecipients</a></code> | <code>*[]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject">DefaultSubject</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled">Enabled</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount">GcpPubsubServiceAccount</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName">GcpPubsubTopicName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id">Id</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues">Queues</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint">UsePrivatelinkEndpoint</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate">WebhookBodyTemplate</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret">WebhookSecret</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `Active`<sup>Required</sup> <a name="Active" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active"></a>

```go
func Active() *string
```

- *Type:* *string

---

##### `AllowedRecipients`<sup>Required</sup> <a name="AllowedRecipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients"></a>

```go
func AllowedRecipients() *[]*string
```

- *Type:* *[]*string

---

##### `AwsSnsExternalId`<sup>Required</sup> <a name="AwsSnsExternalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId"></a>

```go
func AwsSnsExternalId() *string
```

- *Type:* *string

---

##### `AwsSnsIamUserArn`<sup>Required</sup> <a name="AwsSnsIamUserArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn"></a>

```go
func AwsSnsIamUserArn() *string
```

- *Type:* *string

---

##### `AwsSnsRoleArn`<sup>Required</sup> <a name="AwsSnsRoleArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn"></a>

```go
func AwsSnsRoleArn() *string
```

- *Type:* *string

---

##### `AwsSnsTopicArn`<sup>Required</sup> <a name="AwsSnsTopicArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn"></a>

```go
func AwsSnsTopicArn() *string
```

- *Type:* *string

---

##### `AzureConsentUrl`<sup>Required</sup> <a name="AzureConsentUrl" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl"></a>

```go
func AzureConsentUrl() *string
```

- *Type:* *string

---

##### `AzureEventGridTopicEndpoint`<sup>Required</sup> <a name="AzureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint"></a>

```go
func AzureEventGridTopicEndpoint() *string
```

- *Type:* *string

---

##### `AzureMultiTenantAppName`<sup>Required</sup> <a name="AzureMultiTenantAppName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```go
func AzureMultiTenantAppName() *string
```

- *Type:* *string

---

##### `AzureStorageQueuePrimaryUri`<sup>Required</sup> <a name="AzureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri"></a>

```go
func AzureStorageQueuePrimaryUri() *string
```

- *Type:* *string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `DefaultRecipients`<sup>Required</sup> <a name="DefaultRecipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients"></a>

```go
func DefaultRecipients() *[]*string
```

- *Type:* *[]*string

---

##### `DefaultSubject`<sup>Required</sup> <a name="DefaultSubject" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject"></a>

```go
func DefaultSubject() *string
```

- *Type:* *string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled"></a>

```go
func Enabled() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `GcpPubsubServiceAccount`<sup>Required</sup> <a name="GcpPubsubServiceAccount" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```go
func GcpPubsubServiceAccount() *string
```

- *Type:* *string

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName"></a>

```go
func GcpPubsubSubscriptionName() *string
```

- *Type:* *string

---

##### `GcpPubsubTopicName`<sup>Required</sup> <a name="GcpPubsubTopicName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName"></a>

```go
func GcpPubsubTopicName() *string
```

- *Type:* *string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider"></a>

```go
func NotificationProvider() *string
```

- *Type:* *string

---

##### `Queues`<sup>Required</sup> <a name="Queues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues"></a>

```go
func Queues() DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a>

---

##### `UsePrivatelinkEndpoint`<sup>Required</sup> <a name="UsePrivatelinkEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint"></a>

```go
func UsePrivatelinkEndpoint() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `WebhookBodyTemplate`<sup>Required</sup> <a name="WebhookBodyTemplate" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate"></a>

```go
func WebhookBodyTemplate() *string
```

- *Type:* *string

---

##### `WebhookSecret`<sup>Required</sup> <a name="WebhookSecret" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret"></a>

```go
func WebhookSecret() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue"></a>

```go
func InternalValue() DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.NewDataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey"></a>

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get"></a>

```go
func Get(index *f64) DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.NewDataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn">AwsSnsTopicArn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl">AzureConsentUrl</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName">AzureMultiTenantAppName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri">AzureStorageQueuePrimaryUri</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId">AzureTenantId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount">GcpPubsubServiceAccount</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name">Name</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint">UsePrivatelinkEndpoint</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `AwsSnsTopicArn`<sup>Required</sup> <a name="AwsSnsTopicArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn"></a>

```go
func AwsSnsTopicArn() *string
```

- *Type:* *string

---

##### `AzureConsentUrl`<sup>Required</sup> <a name="AzureConsentUrl" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl"></a>

```go
func AzureConsentUrl() *string
```

- *Type:* *string

---

##### `AzureMultiTenantAppName`<sup>Required</sup> <a name="AzureMultiTenantAppName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName"></a>

```go
func AzureMultiTenantAppName() *string
```

- *Type:* *string

---

##### `AzureStorageQueuePrimaryUri`<sup>Required</sup> <a name="AzureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```go
func AzureStorageQueuePrimaryUri() *string
```

- *Type:* *string

---

##### `AzureTenantId`<sup>Required</sup> <a name="AzureTenantId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId"></a>

```go
func AzureTenantId() *string
```

- *Type:* *string

---

##### `GcpPubsubServiceAccount`<sup>Required</sup> <a name="GcpPubsubServiceAccount" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount"></a>

```go
func GcpPubsubServiceAccount() *string
```

- *Type:* *string

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```go
func GcpPubsubSubscriptionName() *string
```

- *Type:* *string

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name"></a>

```go
func Name() *string
```

- *Type:* *string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider"></a>

```go
func NotificationProvider() *string
```

- *Type:* *string

---

##### `UsePrivatelinkEndpoint`<sup>Required</sup> <a name="UsePrivatelinkEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint"></a>

```go
func UsePrivatelinkEndpoint() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue"></a>

```go
func InternalValue() DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.NewDataSnowflakeNotificationIntegrationsNotificationIntegrationsList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) DataSnowflakeNotificationIntegrationsNotificationIntegrationsList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey"></a>

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get"></a>

```go
func Get(index *f64) DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.NewDataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput">DescribeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `DescribeOutput`<sup>Required</sup> <a name="DescribeOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput"></a>

```go
func DescribeOutput() DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a>

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput"></a>

```go
func ShowOutput() DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a>

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue"></a>

```go
func InternalValue() DataSnowflakeNotificationIntegrationsNotificationIntegrations
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.NewDataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey"></a>

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get"></a>

```go
func Get(index *f64) DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakenotificationintegrations"

datasnowflakenotificationintegrations.NewDataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category">Category</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled">Enabled</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name">Name</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type">Type</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `Category`<sup>Required</sup> <a name="Category" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category"></a>

```go
func Category() *string
```

- *Type:* *string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn"></a>

```go
func CreatedOn() *string
```

- *Type:* *string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled"></a>

```go
func Enabled() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name"></a>

```go
func Name() *string
```

- *Type:* *string

---

##### `Type`<sup>Required</sup> <a name="Type" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type"></a>

```go
func Type() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue"></a>

```go
func InternalValue() DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a>

---



