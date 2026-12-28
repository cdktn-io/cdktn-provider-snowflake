# `dataSnowflakeSystemGetSnowflakeEgressIpRanges` Submodule <a name="`dataSnowflakeSystemGetSnowflakeEgressIpRanges` Submodule" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### DataSnowflakeSystemGetSnowflakeEgressIpRanges <a name="DataSnowflakeSystemGetSnowflakeEgressIpRanges" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges"></a>

- *Implements:* github.com/aws/constructs-go/constructs/v10.IConstruct, github.com/aws/constructs-go/constructs/v10.IDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformResource, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/system_get_snowflake_egress_ip_ranges | snowflake_system_get_snowflake_egress_ip_ranges}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakesystemgetsnowflakeegressipranges"

datasnowflakesystemgetsnowflakeegressipranges.NewDataSnowflakeSystemGetSnowflakeEgressIpRanges(scope Construct, id *string, config DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig) DataSnowflakeSystemGetSnowflakeEgressIpRanges
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.scope">scope</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.id">id</a></code> | <code>*string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig">DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.id"></a>

- *Type:* *string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Optional</sup> <a name="config" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig">DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toHclTerraform">ToHclTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addDependsOn">AddDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.instanceFqn">InstanceFqn</a></code> | Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.resetId">ResetId</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toString"></a>

```go
func ToString() *string
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.with"></a>

```go
func With(mixins ...IMixin) IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.with.parameter.mixins"></a>

- *Type:* ...github.com/aws/constructs-go/constructs/v10.IMixin

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addOverride"></a>

```go
func AddOverride(path *string, value interface{})
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addOverride.parameter.path"></a>

- *Type:* *string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addOverride.parameter.value"></a>

- *Type:* interface{}

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.overrideLogicalId"></a>

```go
func OverrideLogicalId(newLogicalId *string)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* *string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.resetOverrideLogicalId"></a>

```go
func ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toHclTerraform"></a>

```go
func ToHclTerraform() interface{}
```

Adds this resource to the terraform JSON output.

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toMetadata"></a>

```go
func ToMetadata() interface{}
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toTerraform"></a>

```go
func ToTerraform() interface{}
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addDependsOn"></a>

```go
func AddDependsOn(dependency ITerraformDependable)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addDependsOn.parameter.dependency"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.instanceFqn"></a>

```go
func InstanceFqn(key interface{}) *string
```

Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.instanceFqn.parameter.key"></a>

- *Type:* interface{}

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `data.type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.resetId"></a>

```go
func ResetId()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformDataSource">IsTerraformDataSource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a DataSnowflakeSystemGetSnowflakeEgressIpRanges resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isConstruct"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakesystemgetsnowflakeegressipranges"

datasnowflakesystemgetsnowflakeegressipranges.DataSnowflakeSystemGetSnowflakeEgressIpRanges_IsConstruct(x interface{}) *bool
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isConstruct.parameter.x"></a>

- *Type:* interface{}

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformElement"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakesystemgetsnowflakeegressipranges"

datasnowflakesystemgetsnowflakeegressipranges.DataSnowflakeSystemGetSnowflakeEgressIpRanges_IsTerraformElement(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformElement.parameter.x"></a>

- *Type:* interface{}

---

##### `IsTerraformDataSource` <a name="IsTerraformDataSource" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformDataSource"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakesystemgetsnowflakeegressipranges"

datasnowflakesystemgetsnowflakeegressipranges.DataSnowflakeSystemGetSnowflakeEgressIpRanges_IsTerraformDataSource(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformDataSource.parameter.x"></a>

- *Type:* interface{}

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakesystemgetsnowflakeegressipranges"

datasnowflakesystemgetsnowflakeegressipranges.DataSnowflakeSystemGetSnowflakeEgressIpRanges_GenerateConfigForImport(scope Construct, importToId *string, importFromId *string, provider TerraformProvider) ImportableResource
```

Generates CDKTN code for importing a DataSnowflakeSystemGetSnowflakeEgressIpRanges resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport.parameter.importToId"></a>

- *Type:* *string

The construct id used in the generated config for the DataSnowflakeSystemGetSnowflakeEgressIpRanges to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport.parameter.importFromId"></a>

- *Type:* *string

The id of the existing DataSnowflakeSystemGetSnowflakeEgressIpRanges that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/system_get_snowflake_egress_ip_ranges#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

? Optional instance of the provider where the DataSnowflakeSystemGetSnowflakeEgressIpRanges to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.node">Node</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.cdktfStack">CdktfStack</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>*map[string]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformResourceType">TerraformResourceType</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.dependsOn">DependsOn</a></code> | <code>*[]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.ipRanges">IpRanges</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList">DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.idInput">IdInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.id">Id</a></code> | <code>*string</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.node"></a>

```go
func Node() Node
```

- *Type:* github.com/aws/constructs-go/constructs/v10.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.cdktfStack"></a>

```go
func CdktfStack() TerraformStack
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.friendlyUniqueId"></a>

```go
func FriendlyUniqueId() *string
```

- *Type:* *string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformMetaArguments"></a>

```go
func TerraformMetaArguments() *map[string]interface{}
```

- *Type:* *map[string]interface{}

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformResourceType"></a>

```go
func TerraformResourceType() *string
```

- *Type:* *string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformGeneratorMetadata"></a>

```go
func TerraformGeneratorMetadata() TerraformProviderGeneratorMetadata
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.count"></a>

```go
func Count() interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.dependsOn"></a>

```go
func DependsOn() *[]*string
```

- *Type:* *[]*string

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.forEach"></a>

```go
func ForEach() ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.lifecycle"></a>

```go
func Lifecycle() TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.provider"></a>

```go
func Provider() TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `IpRanges`<sup>Required</sup> <a name="IpRanges" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.ipRanges"></a>

```go
func IpRanges() DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList">DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList</a>

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.idInput"></a>

```go
func IdInput() *string
```

- *Type:* *string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.tfResourceType">TfResourceType</a></code> | <code>*string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.tfResourceType"></a>

```go
func TfResourceType() *string
```

- *Type:* *string

---

## Structs <a name="Structs" id="Structs"></a>

### DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig <a name="DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakesystemgetsnowflakeegressipranges"

&datasnowflakesystemgetsnowflakeegressipranges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig {
	Connection: interface{},
	Count: interface{},
	DependsOn: *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable,
	ForEach: github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator,
	Lifecycle: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle,
	Provider: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider,
	Provisioners: *[]interface{},
	Id: *string,
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.dependsOn">DependsOn</a></code> | <code>*[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.id">Id</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/system_get_snowflake_egress_ip_ranges#id \| DataSnowflakeSystemGetSnowflakeEgressIpRanges#id}. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.connection"></a>

```go
Connection interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.count"></a>

```go
Count interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.dependsOn"></a>

```go
DependsOn *[]ITerraformDependable
```

- *Type:* *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.forEach"></a>

```go
ForEach ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.lifecycle"></a>

```go
Lifecycle TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.provider"></a>

```go
Provider TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.provisioners"></a>

```go
Provisioners *[]interface{}
```

- *Type:* *[]interface{}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.id"></a>

```go
Id *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/system_get_snowflake_egress_ip_ranges#id | DataSnowflakeSystemGetSnowflakeEgressIpRanges#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

### DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges <a name="DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakesystemgetsnowflakeegressipranges"

&datasnowflakesystemgetsnowflakeegressipranges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges {

}
```


## Classes <a name="Classes" id="Classes"></a>

### DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList <a name="DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakesystemgetsnowflakeegressipranges"

datasnowflakesystemgetsnowflakeegressipranges.NewDataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.allWithMapKey"></a>

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.get"></a>

```go
func Get(index *f64) DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference <a name="DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/datasnowflakesystemgetsnowflakeegressipranges"

datasnowflakesystemgetsnowflakeegressipranges.NewDataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.effective">Effective</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.expires">Expires</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.ipv4Prefix">Ipv4Prefix</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.published">Published</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.usage">Usage</a></code> | <code>*[]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges">DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `Effective`<sup>Required</sup> <a name="Effective" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.effective"></a>

```go
func Effective() *string
```

- *Type:* *string

---

##### `Expires`<sup>Required</sup> <a name="Expires" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.expires"></a>

```go
func Expires() *string
```

- *Type:* *string

---

##### `Ipv4Prefix`<sup>Required</sup> <a name="Ipv4Prefix" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.ipv4Prefix"></a>

```go
func Ipv4Prefix() *string
```

- *Type:* *string

---

##### `Published`<sup>Required</sup> <a name="Published" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.published"></a>

```go
func Published() *string
```

- *Type:* *string

---

##### `Usage`<sup>Required</sup> <a name="Usage" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.usage"></a>

```go
func Usage() *[]*string
```

- *Type:* *[]*string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.internalValue"></a>

```go
func InternalValue() DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges">DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges</a>

---



