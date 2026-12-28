# `dataSnowflakeNotificationIntegrations` Submodule <a name="`dataSnowflakeNotificationIntegrations` Submodule" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### DataSnowflakeNotificationIntegrations <a name="DataSnowflakeNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations"></a>

- *Implements:* Constructs.IConstruct, Constructs.IDependable, Io.Cdktn.ITerraformResource, Io.Cdktn.ITerraformDependable, Io.Cdktn.ITerraformAddressable, Io.Cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations | snowflake_notification_integrations}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrations(Construct Scope, string Id, DataSnowflakeNotificationIntegrationsConfig Config = null);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope">Scope</a></code> | <code>Constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id">Id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.config">Config</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig">DataSnowflakeNotificationIntegrationsConfig</a></code> | *No description.* |

---

##### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `Config`<sup>Optional</sup> <a name="Config" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.config"></a>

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

```csharp
private string ToString()
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with"></a>

```csharp
private IConstruct With(params IMixin[] Mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `Mixins`<sup>Required</sup> <a name="Mixins" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with.parameter.mixins"></a>

- *Type:* params Constructs.IMixin[]

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride"></a>

```csharp
private void AddOverride(string Path, object Value)
```

###### `Path`<sup>Required</sup> <a name="Path" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.path"></a>

- *Type:* string

---

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.value"></a>

- *Type:* object

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId"></a>

```csharp
private void OverrideLogicalId(string NewLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `NewLogicalId`<sup>Required</sup> <a name="NewLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetOverrideLogicalId"></a>

```csharp
private void ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toHclTerraform"></a>

```csharp
private object ToHclTerraform()
```

Adds this resource to the terraform JSON output.

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toMetadata"></a>

```csharp
private object ToMetadata()
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toTerraform"></a>

```csharp
private object ToTerraform()
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn"></a>

```csharp
private void AddDependsOn(ITerraformDependable Dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `Dependency`<sup>Required</sup> <a name="Dependency" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn.parameter.dependency"></a>

- *Type:* Io.Cdktn.ITerraformDependable

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn"></a>

```csharp
private string InstanceFqn(string|double Key)
```

Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`.

###### `Key`<sup>Required</sup> <a name="Key" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn.parameter.key"></a>

- *Type:* string|double

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `data.type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetId"></a>

```csharp
private void ResetId()
```

##### `ResetLike` <a name="ResetLike" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetLike"></a>

```csharp
private void ResetLike()
```

##### `ResetWithDescribe` <a name="ResetWithDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetWithDescribe"></a>

```csharp
private void ResetWithDescribe()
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

```csharp
using Io.Cdktn.Providers.Snowflake;

DataSnowflakeNotificationIntegrations.IsConstruct(object X);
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

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct.parameter.x"></a>

- *Type:* object

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

DataSnowflakeNotificationIntegrations.IsTerraformElement(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement.parameter.x"></a>

- *Type:* object

---

##### `IsTerraformDataSource` <a name="IsTerraformDataSource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

DataSnowflakeNotificationIntegrations.IsTerraformDataSource(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource.parameter.x"></a>

- *Type:* object

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

DataSnowflakeNotificationIntegrations.GenerateConfigForImport(Construct Scope, string ImportToId, string ImportFromId, TerraformProvider Provider = null);
```

Generates CDKTN code for importing a DataSnowflakeNotificationIntegrations resource upon running "cdktn plan <stack-name>".

###### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

###### `ImportToId`<sup>Required</sup> <a name="ImportToId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the DataSnowflakeNotificationIntegrations to import.

---

###### `ImportFromId`<sup>Required</sup> <a name="ImportFromId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing DataSnowflakeNotificationIntegrations that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#import | import section} in the documentation of this resource for the id to use

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

? Optional instance of the provider where the DataSnowflakeNotificationIntegrations to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node">Node</a></code> | <code>Constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack">CdktfStack</a></code> | <code>Io.Cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>System.Collections.Generic.IDictionary<string, object></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType">TerraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>Io.Cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn">DependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations">NotificationIntegrations</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput">IdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput">LikeInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput">WithDescribeInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like">Like</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe">WithDescribe</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node"></a>

```csharp
public Node Node { get; }
```

- *Type:* Constructs.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack"></a>

```csharp
public TerraformStack CdktfStack { get; }
```

- *Type:* Io.Cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId"></a>

```csharp
public string FriendlyUniqueId { get; }
```

- *Type:* string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments"></a>

```csharp
public System.Collections.Generic.IDictionary<string, object> TerraformMetaArguments { get; }
```

- *Type:* System.Collections.Generic.IDictionary<string, object>

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType"></a>

```csharp
public string TerraformResourceType { get; }
```

- *Type:* string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata"></a>

```csharp
public TerraformProviderGeneratorMetadata TerraformGeneratorMetadata { get; }
```

- *Type:* Io.Cdktn.TerraformProviderGeneratorMetadata

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count"></a>

```csharp
public double|TerraformCount Count { get; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn"></a>

```csharp
public string[] DependsOn { get; }
```

- *Type:* string[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider"></a>

```csharp
public TerraformProvider Provider { get; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `NotificationIntegrations`<sup>Required</sup> <a name="NotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations"></a>

```csharp
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsList NotificationIntegrations { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a>

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput"></a>

```csharp
public string IdInput { get; }
```

- *Type:* string

---

##### `LikeInput`<sup>Optional</sup> <a name="LikeInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput"></a>

```csharp
public string LikeInput { get; }
```

- *Type:* string

---

##### `WithDescribeInput`<sup>Optional</sup> <a name="WithDescribeInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput"></a>

```csharp
public bool|IResolvable WithDescribeInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `Like`<sup>Required</sup> <a name="Like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like"></a>

```csharp
public string Like { get; }
```

- *Type:* string

---

##### `WithDescribe`<sup>Required</sup> <a name="WithDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe"></a>

```csharp
public bool|IResolvable WithDescribe { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType">TfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType"></a>

```csharp
public string TfResourceType { get; }
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### DataSnowflakeNotificationIntegrationsConfig <a name="DataSnowflakeNotificationIntegrationsConfig" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsConfig {
    SSHProvisionerConnection|WinrmProvisionerConnection Connection = null,
    double|TerraformCount Count = null,
    ITerraformDependable[] DependsOn = null,
    ITerraformIterator ForEach = null,
    TerraformResourceLifecycle Lifecycle = null,
    TerraformProvider Provider = null,
    (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners = null,
    string Id = null,
    string Like = null,
    bool|IResolvable WithDescribe = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn">DependsOn</a></code> | <code>Io.Cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id">Id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id \| DataSnowflakeNotificationIntegrations#id}. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like">Like</a></code> | <code>string</code> | Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`). |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe">WithDescribe</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | (Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; set; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count"></a>

```csharp
public double|TerraformCount Count { get; set; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn"></a>

```csharp
public ITerraformDependable[] DependsOn { get; set; }
```

- *Type:* Io.Cdktn.ITerraformDependable[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; set; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; set; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider"></a>

```csharp
public TerraformProvider Provider { get; set; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; set; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id"></a>

```csharp
public string Id { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id | DataSnowflakeNotificationIntegrations#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `Like`<sup>Optional</sup> <a name="Like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like"></a>

```csharp
public string Like { get; set; }
```

- *Type:* string

Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#like | DataSnowflakeNotificationIntegrations#like}

---

##### `WithDescribe`<sup>Optional</sup> <a name="WithDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe"></a>

```csharp
public bool|IResolvable WithDescribe { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

(Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS.

The output of describe is saved to the describe_output field. By default this value is set to true.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#with_describe | DataSnowflakeNotificationIntegrations#with_describe}

---

### DataSnowflakeNotificationIntegrationsNotificationIntegrations <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrations {

};
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput {

};
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues {

};
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput {

};
```


## Classes <a name="Classes" id="Classes"></a>

### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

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

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get"></a>

```csharp
private DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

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

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active">Active</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients">AllowedRecipients</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId">AwsSnsExternalId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn">AwsSnsIamUserArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn">AwsSnsRoleArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn">AwsSnsTopicArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl">AzureConsentUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint">AzureEventGridTopicEndpoint</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName">AzureMultiTenantAppName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri">AzureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients">DefaultRecipients</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject">DefaultSubject</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount">GcpPubsubServiceAccount</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName">GcpPubsubTopicName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues">Queues</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint">UsePrivatelinkEndpoint</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate">WebhookBodyTemplate</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret">WebhookSecret</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `Active`<sup>Required</sup> <a name="Active" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active"></a>

```csharp
public string Active { get; }
```

- *Type:* string

---

##### `AllowedRecipients`<sup>Required</sup> <a name="AllowedRecipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients"></a>

```csharp
public string[] AllowedRecipients { get; }
```

- *Type:* string[]

---

##### `AwsSnsExternalId`<sup>Required</sup> <a name="AwsSnsExternalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId"></a>

```csharp
public string AwsSnsExternalId { get; }
```

- *Type:* string

---

##### `AwsSnsIamUserArn`<sup>Required</sup> <a name="AwsSnsIamUserArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn"></a>

```csharp
public string AwsSnsIamUserArn { get; }
```

- *Type:* string

---

##### `AwsSnsRoleArn`<sup>Required</sup> <a name="AwsSnsRoleArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn"></a>

```csharp
public string AwsSnsRoleArn { get; }
```

- *Type:* string

---

##### `AwsSnsTopicArn`<sup>Required</sup> <a name="AwsSnsTopicArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn"></a>

```csharp
public string AwsSnsTopicArn { get; }
```

- *Type:* string

---

##### `AzureConsentUrl`<sup>Required</sup> <a name="AzureConsentUrl" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl"></a>

```csharp
public string AzureConsentUrl { get; }
```

- *Type:* string

---

##### `AzureEventGridTopicEndpoint`<sup>Required</sup> <a name="AzureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint"></a>

```csharp
public string AzureEventGridTopicEndpoint { get; }
```

- *Type:* string

---

##### `AzureMultiTenantAppName`<sup>Required</sup> <a name="AzureMultiTenantAppName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```csharp
public string AzureMultiTenantAppName { get; }
```

- *Type:* string

---

##### `AzureStorageQueuePrimaryUri`<sup>Required</sup> <a name="AzureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri"></a>

```csharp
public string AzureStorageQueuePrimaryUri { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `DefaultRecipients`<sup>Required</sup> <a name="DefaultRecipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients"></a>

```csharp
public string[] DefaultRecipients { get; }
```

- *Type:* string[]

---

##### `DefaultSubject`<sup>Required</sup> <a name="DefaultSubject" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject"></a>

```csharp
public string DefaultSubject { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `GcpPubsubServiceAccount`<sup>Required</sup> <a name="GcpPubsubServiceAccount" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```csharp
public string GcpPubsubServiceAccount { get; }
```

- *Type:* string

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName"></a>

```csharp
public string GcpPubsubSubscriptionName { get; }
```

- *Type:* string

---

##### `GcpPubsubTopicName`<sup>Required</sup> <a name="GcpPubsubTopicName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName"></a>

```csharp
public string GcpPubsubTopicName { get; }
```

- *Type:* string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `Queues`<sup>Required</sup> <a name="Queues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues"></a>

```csharp
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList Queues { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a>

---

##### `UsePrivatelinkEndpoint`<sup>Required</sup> <a name="UsePrivatelinkEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint"></a>

```csharp
public IResolvable UsePrivatelinkEndpoint { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `WebhookBodyTemplate`<sup>Required</sup> <a name="WebhookBodyTemplate" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate"></a>

```csharp
public string WebhookBodyTemplate { get; }
```

- *Type:* string

---

##### `WebhookSecret`<sup>Required</sup> <a name="WebhookSecret" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret"></a>

```csharp
public string WebhookSecret { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue"></a>

```csharp
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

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

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get"></a>

```csharp
private DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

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

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn">AwsSnsTopicArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl">AzureConsentUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName">AzureMultiTenantAppName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri">AzureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId">AzureTenantId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount">GcpPubsubServiceAccount</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name">Name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint">UsePrivatelinkEndpoint</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `AwsSnsTopicArn`<sup>Required</sup> <a name="AwsSnsTopicArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn"></a>

```csharp
public string AwsSnsTopicArn { get; }
```

- *Type:* string

---

##### `AzureConsentUrl`<sup>Required</sup> <a name="AzureConsentUrl" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl"></a>

```csharp
public string AzureConsentUrl { get; }
```

- *Type:* string

---

##### `AzureMultiTenantAppName`<sup>Required</sup> <a name="AzureMultiTenantAppName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName"></a>

```csharp
public string AzureMultiTenantAppName { get; }
```

- *Type:* string

---

##### `AzureStorageQueuePrimaryUri`<sup>Required</sup> <a name="AzureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```csharp
public string AzureStorageQueuePrimaryUri { get; }
```

- *Type:* string

---

##### `AzureTenantId`<sup>Required</sup> <a name="AzureTenantId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId"></a>

```csharp
public string AzureTenantId { get; }
```

- *Type:* string

---

##### `GcpPubsubServiceAccount`<sup>Required</sup> <a name="GcpPubsubServiceAccount" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount"></a>

```csharp
public string GcpPubsubServiceAccount { get; }
```

- *Type:* string

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```csharp
public string GcpPubsubSubscriptionName { get; }
```

- *Type:* string

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `UsePrivatelinkEndpoint`<sup>Required</sup> <a name="UsePrivatelinkEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint"></a>

```csharp
public IResolvable UsePrivatelinkEndpoint { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue"></a>

```csharp
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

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

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get"></a>

```csharp
private DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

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

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput">DescribeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `DescribeOutput`<sup>Required</sup> <a name="DescribeOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput"></a>

```csharp
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList DescribeOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a>

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput"></a>

```csharp
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList ShowOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a>

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue"></a>

```csharp
public DataSnowflakeNotificationIntegrationsNotificationIntegrations InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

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

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get"></a>

```csharp
private DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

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

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category">Category</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name">Name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type">Type</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `Category`<sup>Required</sup> <a name="Category" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category"></a>

```csharp
public string Category { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn"></a>

```csharp
public string CreatedOn { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

##### `Type`<sup>Required</sup> <a name="Type" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type"></a>

```csharp
public string Type { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue"></a>

```csharp
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a>

---



