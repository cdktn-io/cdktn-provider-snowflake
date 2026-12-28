# `notificationIntegrationOutboundAzureEventGrid` Submodule <a name="`notificationIntegrationOutboundAzureEventGrid` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationOutboundAzureEventGrid <a name="NotificationIntegrationOutboundAzureEventGrid" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid"></a>

- *Implements:* Constructs.IConstruct, Constructs.IDependable, Io.Cdktn.ITerraformResource, Io.Cdktn.ITerraformDependable, Io.Cdktn.ITerraformAddressable, Io.Cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid | snowflake_notification_integration_outbound_azure_event_grid}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGrid(Construct Scope, string Id, NotificationIntegrationOutboundAzureEventGridConfig Config);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.scope">Scope</a></code> | <code>Constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.id">Id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.config">Config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig">NotificationIntegrationOutboundAzureEventGridConfig</a></code> | *No description.* |

---

##### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `Config`<sup>Required</sup> <a name="Config" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig">NotificationIntegrationOutboundAzureEventGridConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toHclTerraform">ToHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addDependsOn">AddDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addMoveTarget">AddMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.hasResourceMove">HasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom">ImportFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.instanceFqn">InstanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveFromId">MoveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo">MoveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveToId">MoveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.putTimeouts">PutTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetComment">ResetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetId">ResetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetTimeouts">ResetTimeouts</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toString"></a>

```csharp
private string ToString()
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.with"></a>

```csharp
private IConstruct With(params IMixin[] Mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `Mixins`<sup>Required</sup> <a name="Mixins" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.with.parameter.mixins"></a>

- *Type:* params Constructs.IMixin[]

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride"></a>

```csharp
private void AddOverride(string Path, object Value)
```

###### `Path`<sup>Required</sup> <a name="Path" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride.parameter.path"></a>

- *Type:* string

---

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride.parameter.value"></a>

- *Type:* object

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.overrideLogicalId"></a>

```csharp
private void OverrideLogicalId(string NewLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `NewLogicalId`<sup>Required</sup> <a name="NewLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetOverrideLogicalId"></a>

```csharp
private void ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toHclTerraform"></a>

```csharp
private object ToHclTerraform()
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toMetadata"></a>

```csharp
private object ToMetadata()
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toTerraform"></a>

```csharp
private object ToTerraform()
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addDependsOn"></a>

```csharp
private void AddDependsOn(ITerraformDependable Dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `Dependency`<sup>Required</sup> <a name="Dependency" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addDependsOn.parameter.dependency"></a>

- *Type:* Io.Cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addMoveTarget"></a>

```csharp
private void AddMoveTarget(string MoveTarget)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.hasResourceMove"></a>

```csharp
private TerraformResourceMoveByTarget|TerraformResourceMoveById HasResourceMove()
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom"></a>

```csharp
private void ImportFrom(string Id, TerraformProvider Provider = null)
```

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom.parameter.id"></a>

- *Type:* string

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.instanceFqn"></a>

```csharp
private string InstanceFqn(string|double Key)
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `Key`<sup>Required</sup> <a name="Key" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.instanceFqn.parameter.key"></a>

- *Type:* string|double

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveFromId"></a>

```csharp
private void MoveFromId(string Id)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo"></a>

```csharp
private void MoveTo(string MoveTarget, string|double Index = null)
```

Moves this resource to the target resource given by moveTarget.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `Index`<sup>Optional</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo.parameter.index"></a>

- *Type:* string|double

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveToId"></a>

```csharp
private void MoveToId(string Id)
```

Moves this resource to the resource corresponding to "id".

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `PutTimeouts` <a name="PutTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.putTimeouts"></a>

```csharp
private void PutTimeouts(NotificationIntegrationOutboundAzureEventGridTimeouts Value)
```

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

---

##### `ResetComment` <a name="ResetComment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetComment"></a>

```csharp
private void ResetComment()
```

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetId"></a>

```csharp
private void ResetId()
```

##### `ResetTimeouts` <a name="ResetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetTimeouts"></a>

```csharp
private void ResetTimeouts()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformResource">IsTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a NotificationIntegrationOutboundAzureEventGrid resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isConstruct"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationOutboundAzureEventGrid.IsConstruct(object X);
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

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isConstruct.parameter.x"></a>

- *Type:* object

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformElement"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationOutboundAzureEventGrid.IsTerraformElement(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformElement.parameter.x"></a>

- *Type:* object

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformResource"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationOutboundAzureEventGrid.IsTerraformResource(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformResource.parameter.x"></a>

- *Type:* object

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationOutboundAzureEventGrid.GenerateConfigForImport(Construct Scope, string ImportToId, string ImportFromId, TerraformProvider Provider = null);
```

Generates CDKTN code for importing a NotificationIntegrationOutboundAzureEventGrid resource upon running "cdktn plan <stack-name>".

###### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

###### `ImportToId`<sup>Required</sup> <a name="ImportToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the NotificationIntegrationOutboundAzureEventGrid to import.

---

###### `ImportFromId`<sup>Required</sup> <a name="ImportFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing NotificationIntegrationOutboundAzureEventGrid that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#import | import section} in the documentation of this resource for the id to use

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationOutboundAzureEventGrid to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.node">Node</a></code> | <code>Constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.cdktfStack">CdktfStack</a></code> | <code>Io.Cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>System.Collections.Generic.IDictionary<string, object></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformResourceType">TerraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>Io.Cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.dependsOn">DependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.describeOutput">DescribeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList">NotificationIntegrationOutboundAzureEventGridDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fullyQualifiedName">FullyQualifiedName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList">NotificationIntegrationOutboundAzureEventGridShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference">NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpointInput">AzureEventGridTopicEndpointInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantIdInput">AzureTenantIdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.commentInput">CommentInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabledInput">EnabledInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.idInput">IdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.nameInput">NameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeoutsInput">TimeoutsInput</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpoint">AzureEventGridTopicEndpoint</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantId">AzureTenantId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabled">Enabled</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.name">Name</a></code> | <code>string</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.node"></a>

```csharp
public Node Node { get; }
```

- *Type:* Constructs.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.cdktfStack"></a>

```csharp
public TerraformStack CdktfStack { get; }
```

- *Type:* Io.Cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.friendlyUniqueId"></a>

```csharp
public string FriendlyUniqueId { get; }
```

- *Type:* string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformMetaArguments"></a>

```csharp
public System.Collections.Generic.IDictionary<string, object> TerraformMetaArguments { get; }
```

- *Type:* System.Collections.Generic.IDictionary<string, object>

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformResourceType"></a>

```csharp
public string TerraformResourceType { get; }
```

- *Type:* string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformGeneratorMetadata"></a>

```csharp
public TerraformProviderGeneratorMetadata TerraformGeneratorMetadata { get; }
```

- *Type:* Io.Cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.count"></a>

```csharp
public double|TerraformCount Count { get; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.dependsOn"></a>

```csharp
public string[] DependsOn { get; }
```

- *Type:* string[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provider"></a>

```csharp
public TerraformProvider Provider { get; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `DescribeOutput`<sup>Required</sup> <a name="DescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.describeOutput"></a>

```csharp
public NotificationIntegrationOutboundAzureEventGridDescribeOutputList DescribeOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList">NotificationIntegrationOutboundAzureEventGridDescribeOutputList</a>

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `FullyQualifiedName`<sup>Required</sup> <a name="FullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fullyQualifiedName"></a>

```csharp
public string FullyQualifiedName { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.showOutput"></a>

```csharp
public NotificationIntegrationOutboundAzureEventGridShowOutputList ShowOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList">NotificationIntegrationOutboundAzureEventGridShowOutputList</a>

---

##### `Timeouts`<sup>Required</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeouts"></a>

```csharp
public NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference Timeouts { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference">NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference</a>

---

##### `AzureEventGridTopicEndpointInput`<sup>Optional</sup> <a name="AzureEventGridTopicEndpointInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpointInput"></a>

```csharp
public string AzureEventGridTopicEndpointInput { get; }
```

- *Type:* string

---

##### `AzureTenantIdInput`<sup>Optional</sup> <a name="AzureTenantIdInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantIdInput"></a>

```csharp
public string AzureTenantIdInput { get; }
```

- *Type:* string

---

##### `CommentInput`<sup>Optional</sup> <a name="CommentInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.commentInput"></a>

```csharp
public string CommentInput { get; }
```

- *Type:* string

---

##### `EnabledInput`<sup>Optional</sup> <a name="EnabledInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabledInput"></a>

```csharp
public bool|IResolvable EnabledInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.idInput"></a>

```csharp
public string IdInput { get; }
```

- *Type:* string

---

##### `NameInput`<sup>Optional</sup> <a name="NameInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.nameInput"></a>

```csharp
public string NameInput { get; }
```

- *Type:* string

---

##### `TimeoutsInput`<sup>Optional</sup> <a name="TimeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeoutsInput"></a>

```csharp
public IResolvable|NotificationIntegrationOutboundAzureEventGridTimeouts TimeoutsInput { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

---

##### `AzureEventGridTopicEndpoint`<sup>Required</sup> <a name="AzureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpoint"></a>

```csharp
public string AzureEventGridTopicEndpoint { get; }
```

- *Type:* string

---

##### `AzureTenantId`<sup>Required</sup> <a name="AzureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantId"></a>

```csharp
public string AzureTenantId { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabled"></a>

```csharp
public bool|IResolvable Enabled { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.tfResourceType">TfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.tfResourceType"></a>

```csharp
public string TfResourceType { get; }
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationOutboundAzureEventGridConfig <a name="NotificationIntegrationOutboundAzureEventGridConfig" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGridConfig {
    SSHProvisionerConnection|WinrmProvisionerConnection Connection = null,
    double|TerraformCount Count = null,
    ITerraformDependable[] DependsOn = null,
    ITerraformIterator ForEach = null,
    TerraformResourceLifecycle Lifecycle = null,
    TerraformProvider Provider = null,
    (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners = null,
    string AzureEventGridTopicEndpoint,
    string AzureTenantId,
    bool|IResolvable Enabled,
    string Name,
    string Comment = null,
    string Id = null,
    NotificationIntegrationOutboundAzureEventGridTimeouts Timeouts = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.dependsOn">DependsOn</a></code> | <code>Io.Cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureEventGridTopicEndpoint">AzureEventGridTopicEndpoint</a></code> | <code>string</code> | Specifies the endpoint of the Event Grid topic that Snowflake sends the notifications to. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureTenantId">AzureTenantId</a></code> | <code>string</code> | Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the topic. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.enabled">Enabled</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.name">Name</a></code> | <code>string</code> | Specifies the identifier for the notification integration outbound azure event grid; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.comment">Comment</a></code> | <code>string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.id">Id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#id \| NotificationIntegrationOutboundAzureEventGrid#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a></code> | timeouts block. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; set; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.count"></a>

```csharp
public double|TerraformCount Count { get; set; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.dependsOn"></a>

```csharp
public ITerraformDependable[] DependsOn { get; set; }
```

- *Type:* Io.Cdktn.ITerraformDependable[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; set; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; set; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provider"></a>

```csharp
public TerraformProvider Provider { get; set; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; set; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `AzureEventGridTopicEndpoint`<sup>Required</sup> <a name="AzureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureEventGridTopicEndpoint"></a>

```csharp
public string AzureEventGridTopicEndpoint { get; set; }
```

- *Type:* string

Specifies the endpoint of the Event Grid topic that Snowflake sends the notifications to.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#azure_event_grid_topic_endpoint | NotificationIntegrationOutboundAzureEventGrid#azure_event_grid_topic_endpoint}

---

##### `AzureTenantId`<sup>Required</sup> <a name="AzureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureTenantId"></a>

```csharp
public string AzureTenantId { get; set; }
```

- *Type:* string

Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the topic.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#azure_tenant_id | NotificationIntegrationOutboundAzureEventGrid#azure_tenant_id}

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.enabled"></a>

```csharp
public bool|IResolvable Enabled { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#enabled | NotificationIntegrationOutboundAzureEventGrid#enabled}

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.name"></a>

```csharp
public string Name { get; set; }
```

- *Type:* string

Specifies the identifier for the notification integration outbound azure event grid;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#name | NotificationIntegrationOutboundAzureEventGrid#name}

---

##### `Comment`<sup>Optional</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.comment"></a>

```csharp
public string Comment { get; set; }
```

- *Type:* string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#comment | NotificationIntegrationOutboundAzureEventGrid#comment}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.id"></a>

```csharp
public string Id { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#id | NotificationIntegrationOutboundAzureEventGrid#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `Timeouts`<sup>Optional</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.timeouts"></a>

```csharp
public NotificationIntegrationOutboundAzureEventGridTimeouts Timeouts { get; set; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#timeouts | NotificationIntegrationOutboundAzureEventGrid#timeouts}

---

### NotificationIntegrationOutboundAzureEventGridDescribeOutput <a name="NotificationIntegrationOutboundAzureEventGridDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGridDescribeOutput {

};
```


### NotificationIntegrationOutboundAzureEventGridShowOutput <a name="NotificationIntegrationOutboundAzureEventGridShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGridShowOutput {

};
```


### NotificationIntegrationOutboundAzureEventGridTimeouts <a name="NotificationIntegrationOutboundAzureEventGridTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGridTimeouts {
    string Create = null,
    string Delete = null,
    string Read = null,
    string Update = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.create">Create</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#create \| NotificationIntegrationOutboundAzureEventGrid#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.delete">Delete</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#delete \| NotificationIntegrationOutboundAzureEventGrid#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.read">Read</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#read \| NotificationIntegrationOutboundAzureEventGrid#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.update">Update</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#update \| NotificationIntegrationOutboundAzureEventGrid#update}. |

---

##### `Create`<sup>Optional</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.create"></a>

```csharp
public string Create { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#create | NotificationIntegrationOutboundAzureEventGrid#create}.

---

##### `Delete`<sup>Optional</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.delete"></a>

```csharp
public string Delete { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#delete | NotificationIntegrationOutboundAzureEventGrid#delete}.

---

##### `Read`<sup>Optional</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.read"></a>

```csharp
public string Read { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#read | NotificationIntegrationOutboundAzureEventGrid#read}.

---

##### `Update`<sup>Optional</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.update"></a>

```csharp
public string Update { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#update | NotificationIntegrationOutboundAzureEventGrid#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationOutboundAzureEventGridDescribeOutputList <a name="NotificationIntegrationOutboundAzureEventGridDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGridDescribeOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.allWithMapKey"></a>

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.get"></a>

```csharp
private NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference <a name="NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureConsentUrl">AzureConsentUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureEventGridTopicEndpoint">AzureEventGridTopicEndpoint</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureMultiTenantAppName">AzureMultiTenantAppName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput">NotificationIntegrationOutboundAzureEventGridDescribeOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `AzureConsentUrl`<sup>Required</sup> <a name="AzureConsentUrl" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureConsentUrl"></a>

```csharp
public string AzureConsentUrl { get; }
```

- *Type:* string

---

##### `AzureEventGridTopicEndpoint`<sup>Required</sup> <a name="AzureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureEventGridTopicEndpoint"></a>

```csharp
public string AzureEventGridTopicEndpoint { get; }
```

- *Type:* string

---

##### `AzureMultiTenantAppName`<sup>Required</sup> <a name="AzureMultiTenantAppName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```csharp
public string AzureMultiTenantAppName { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.internalValue"></a>

```csharp
public NotificationIntegrationOutboundAzureEventGridDescribeOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput">NotificationIntegrationOutboundAzureEventGridDescribeOutput</a>

---


### NotificationIntegrationOutboundAzureEventGridShowOutputList <a name="NotificationIntegrationOutboundAzureEventGridShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGridShowOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.allWithMapKey"></a>

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.get"></a>

```csharp
private NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference <a name="NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.category">Category</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.name">Name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.type">Type</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput">NotificationIntegrationOutboundAzureEventGridShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `Category`<sup>Required</sup> <a name="Category" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.category"></a>

```csharp
public string Category { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.createdOn"></a>

```csharp
public string CreatedOn { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

##### `Type`<sup>Required</sup> <a name="Type" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.type"></a>

```csharp
public string Type { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.internalValue"></a>

```csharp
public NotificationIntegrationOutboundAzureEventGridShowOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput">NotificationIntegrationOutboundAzureEventGridShowOutput</a>

---


### NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference <a name="NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetCreate">ResetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetDelete">ResetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetRead">ResetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetUpdate">ResetUpdate</a></code> | *No description.* |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `ResetCreate` <a name="ResetCreate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetCreate"></a>

```csharp
private void ResetCreate()
```

##### `ResetDelete` <a name="ResetDelete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetDelete"></a>

```csharp
private void ResetDelete()
```

##### `ResetRead` <a name="ResetRead" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetRead"></a>

```csharp
private void ResetRead()
```

##### `ResetUpdate` <a name="ResetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetUpdate"></a>

```csharp
private void ResetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.createInput">CreateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.deleteInput">DeleteInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.readInput">ReadInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.updateInput">UpdateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.create">Create</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.delete">Delete</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.read">Read</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.update">Update</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.internalValue">InternalValue</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `CreateInput`<sup>Optional</sup> <a name="CreateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.createInput"></a>

```csharp
public string CreateInput { get; }
```

- *Type:* string

---

##### `DeleteInput`<sup>Optional</sup> <a name="DeleteInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.deleteInput"></a>

```csharp
public string DeleteInput { get; }
```

- *Type:* string

---

##### `ReadInput`<sup>Optional</sup> <a name="ReadInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.readInput"></a>

```csharp
public string ReadInput { get; }
```

- *Type:* string

---

##### `UpdateInput`<sup>Optional</sup> <a name="UpdateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.updateInput"></a>

```csharp
public string UpdateInput { get; }
```

- *Type:* string

---

##### `Create`<sup>Required</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.create"></a>

```csharp
public string Create { get; }
```

- *Type:* string

---

##### `Delete`<sup>Required</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.delete"></a>

```csharp
public string Delete { get; }
```

- *Type:* string

---

##### `Read`<sup>Required</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.read"></a>

```csharp
public string Read { get; }
```

- *Type:* string

---

##### `Update`<sup>Required</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.update"></a>

```csharp
public string Update { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.internalValue"></a>

```csharp
public IResolvable|NotificationIntegrationOutboundAzureEventGridTimeouts InternalValue { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

---



