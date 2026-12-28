# `notificationIntegrationOutboundGcpPubsub` Submodule <a name="`notificationIntegrationOutboundGcpPubsub` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationOutboundGcpPubsub <a name="NotificationIntegrationOutboundGcpPubsub" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub"></a>

- *Implements:* Constructs.IConstruct, Constructs.IDependable, Io.Cdktn.ITerraformResource, Io.Cdktn.ITerraformDependable, Io.Cdktn.ITerraformAddressable, Io.Cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub | snowflake_notification_integration_outbound_gcp_pubsub}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsub(Construct Scope, string Id, NotificationIntegrationOutboundGcpPubsubConfig Config);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.scope">Scope</a></code> | <code>Constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id">Id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.config">Config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig">NotificationIntegrationOutboundGcpPubsubConfig</a></code> | *No description.* |

---

##### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `Config`<sup>Required</sup> <a name="Config" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig">NotificationIntegrationOutboundGcpPubsubConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toHclTerraform">ToHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn">AddDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget">AddMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.hasResourceMove">HasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom">ImportFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn">InstanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId">MoveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo">MoveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId">MoveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts">PutTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetComment">ResetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetId">ResetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetTimeouts">ResetTimeouts</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toString"></a>

```csharp
private string ToString()
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with"></a>

```csharp
private IConstruct With(params IMixin[] Mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `Mixins`<sup>Required</sup> <a name="Mixins" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with.parameter.mixins"></a>

- *Type:* params Constructs.IMixin[]

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride"></a>

```csharp
private void AddOverride(string Path, object Value)
```

###### `Path`<sup>Required</sup> <a name="Path" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride.parameter.path"></a>

- *Type:* string

---

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride.parameter.value"></a>

- *Type:* object

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId"></a>

```csharp
private void OverrideLogicalId(string NewLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `NewLogicalId`<sup>Required</sup> <a name="NewLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetOverrideLogicalId"></a>

```csharp
private void ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toHclTerraform"></a>

```csharp
private object ToHclTerraform()
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toMetadata"></a>

```csharp
private object ToMetadata()
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toTerraform"></a>

```csharp
private object ToTerraform()
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn"></a>

```csharp
private void AddDependsOn(ITerraformDependable Dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `Dependency`<sup>Required</sup> <a name="Dependency" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn.parameter.dependency"></a>

- *Type:* Io.Cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget"></a>

```csharp
private void AddMoveTarget(string MoveTarget)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.hasResourceMove"></a>

```csharp
private TerraformResourceMoveByTarget|TerraformResourceMoveById HasResourceMove()
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom"></a>

```csharp
private void ImportFrom(string Id, TerraformProvider Provider = null)
```

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom.parameter.id"></a>

- *Type:* string

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn"></a>

```csharp
private string InstanceFqn(string|double Key)
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `Key`<sup>Required</sup> <a name="Key" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn.parameter.key"></a>

- *Type:* string|double

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId"></a>

```csharp
private void MoveFromId(string Id)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo"></a>

```csharp
private void MoveTo(string MoveTarget, string|double Index = null)
```

Moves this resource to the target resource given by moveTarget.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `Index`<sup>Optional</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo.parameter.index"></a>

- *Type:* string|double

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId"></a>

```csharp
private void MoveToId(string Id)
```

Moves this resource to the resource corresponding to "id".

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `PutTimeouts` <a name="PutTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts"></a>

```csharp
private void PutTimeouts(NotificationIntegrationOutboundGcpPubsubTimeouts Value)
```

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

---

##### `ResetComment` <a name="ResetComment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetComment"></a>

```csharp
private void ResetComment()
```

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetId"></a>

```csharp
private void ResetId()
```

##### `ResetTimeouts` <a name="ResetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetTimeouts"></a>

```csharp
private void ResetTimeouts()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource">IsTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a NotificationIntegrationOutboundGcpPubsub resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationOutboundGcpPubsub.IsConstruct(object X);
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

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct.parameter.x"></a>

- *Type:* object

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationOutboundGcpPubsub.IsTerraformElement(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement.parameter.x"></a>

- *Type:* object

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationOutboundGcpPubsub.IsTerraformResource(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource.parameter.x"></a>

- *Type:* object

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationOutboundGcpPubsub.GenerateConfigForImport(Construct Scope, string ImportToId, string ImportFromId, TerraformProvider Provider = null);
```

Generates CDKTN code for importing a NotificationIntegrationOutboundGcpPubsub resource upon running "cdktn plan <stack-name>".

###### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

###### `ImportToId`<sup>Required</sup> <a name="ImportToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the NotificationIntegrationOutboundGcpPubsub to import.

---

###### `ImportFromId`<sup>Required</sup> <a name="ImportFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing NotificationIntegrationOutboundGcpPubsub that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#import | import section} in the documentation of this resource for the id to use

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationOutboundGcpPubsub to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.node">Node</a></code> | <code>Constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.cdktfStack">CdktfStack</a></code> | <code>Io.Cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>System.Collections.Generic.IDictionary<string, object></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformResourceType">TerraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>Io.Cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.dependsOn">DependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.describeOutput">DescribeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList">NotificationIntegrationOutboundGcpPubsubDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fullyQualifiedName">FullyQualifiedName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList">NotificationIntegrationOutboundGcpPubsubShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.commentInput">CommentInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabledInput">EnabledInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicNameInput">GcpPubsubTopicNameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.idInput">IdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.nameInput">NameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeoutsInput">TimeoutsInput</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabled">Enabled</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicName">GcpPubsubTopicName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.name">Name</a></code> | <code>string</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.node"></a>

```csharp
public Node Node { get; }
```

- *Type:* Constructs.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.cdktfStack"></a>

```csharp
public TerraformStack CdktfStack { get; }
```

- *Type:* Io.Cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.friendlyUniqueId"></a>

```csharp
public string FriendlyUniqueId { get; }
```

- *Type:* string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformMetaArguments"></a>

```csharp
public System.Collections.Generic.IDictionary<string, object> TerraformMetaArguments { get; }
```

- *Type:* System.Collections.Generic.IDictionary<string, object>

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformResourceType"></a>

```csharp
public string TerraformResourceType { get; }
```

- *Type:* string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformGeneratorMetadata"></a>

```csharp
public TerraformProviderGeneratorMetadata TerraformGeneratorMetadata { get; }
```

- *Type:* Io.Cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.count"></a>

```csharp
public double|TerraformCount Count { get; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.dependsOn"></a>

```csharp
public string[] DependsOn { get; }
```

- *Type:* string[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provider"></a>

```csharp
public TerraformProvider Provider { get; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `DescribeOutput`<sup>Required</sup> <a name="DescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.describeOutput"></a>

```csharp
public NotificationIntegrationOutboundGcpPubsubDescribeOutputList DescribeOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList">NotificationIntegrationOutboundGcpPubsubDescribeOutputList</a>

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `FullyQualifiedName`<sup>Required</sup> <a name="FullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fullyQualifiedName"></a>

```csharp
public string FullyQualifiedName { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.showOutput"></a>

```csharp
public NotificationIntegrationOutboundGcpPubsubShowOutputList ShowOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList">NotificationIntegrationOutboundGcpPubsubShowOutputList</a>

---

##### `Timeouts`<sup>Required</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeouts"></a>

```csharp
public NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference Timeouts { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference</a>

---

##### `CommentInput`<sup>Optional</sup> <a name="CommentInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.commentInput"></a>

```csharp
public string CommentInput { get; }
```

- *Type:* string

---

##### `EnabledInput`<sup>Optional</sup> <a name="EnabledInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabledInput"></a>

```csharp
public bool|IResolvable EnabledInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `GcpPubsubTopicNameInput`<sup>Optional</sup> <a name="GcpPubsubTopicNameInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicNameInput"></a>

```csharp
public string GcpPubsubTopicNameInput { get; }
```

- *Type:* string

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.idInput"></a>

```csharp
public string IdInput { get; }
```

- *Type:* string

---

##### `NameInput`<sup>Optional</sup> <a name="NameInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.nameInput"></a>

```csharp
public string NameInput { get; }
```

- *Type:* string

---

##### `TimeoutsInput`<sup>Optional</sup> <a name="TimeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeoutsInput"></a>

```csharp
public IResolvable|NotificationIntegrationOutboundGcpPubsubTimeouts TimeoutsInput { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabled"></a>

```csharp
public bool|IResolvable Enabled { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `GcpPubsubTopicName`<sup>Required</sup> <a name="GcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicName"></a>

```csharp
public string GcpPubsubTopicName { get; }
```

- *Type:* string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.tfResourceType">TfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.tfResourceType"></a>

```csharp
public string TfResourceType { get; }
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationOutboundGcpPubsubConfig <a name="NotificationIntegrationOutboundGcpPubsubConfig" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsubConfig {
    SSHProvisionerConnection|WinrmProvisionerConnection Connection = null,
    double|TerraformCount Count = null,
    ITerraformDependable[] DependsOn = null,
    ITerraformIterator ForEach = null,
    TerraformResourceLifecycle Lifecycle = null,
    TerraformProvider Provider = null,
    (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners = null,
    bool|IResolvable Enabled,
    string GcpPubsubTopicName,
    string Name,
    string Comment = null,
    string Id = null,
    NotificationIntegrationOutboundGcpPubsubTimeouts Timeouts = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.dependsOn">DependsOn</a></code> | <code>Io.Cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.enabled">Enabled</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.gcpPubsubTopicName">GcpPubsubTopicName</a></code> | <code>string</code> | Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.name">Name</a></code> | <code>string</code> | Specifies the identifier for the notification integration outbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.comment">Comment</a></code> | <code>string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.id">Id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id \| NotificationIntegrationOutboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; set; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.count"></a>

```csharp
public double|TerraformCount Count { get; set; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.dependsOn"></a>

```csharp
public ITerraformDependable[] DependsOn { get; set; }
```

- *Type:* Io.Cdktn.ITerraformDependable[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; set; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; set; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provider"></a>

```csharp
public TerraformProvider Provider { get; set; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; set; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.enabled"></a>

```csharp
public bool|IResolvable Enabled { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#enabled | NotificationIntegrationOutboundGcpPubsub#enabled}

---

##### `GcpPubsubTopicName`<sup>Required</sup> <a name="GcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.gcpPubsubTopicName"></a>

```csharp
public string GcpPubsubTopicName { get; set; }
```

- *Type:* string

Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#gcp_pubsub_topic_name | NotificationIntegrationOutboundGcpPubsub#gcp_pubsub_topic_name}

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.name"></a>

```csharp
public string Name { get; set; }
```

- *Type:* string

Specifies the identifier for the notification integration outbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#name | NotificationIntegrationOutboundGcpPubsub#name}

---

##### `Comment`<sup>Optional</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.comment"></a>

```csharp
public string Comment { get; set; }
```

- *Type:* string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#comment | NotificationIntegrationOutboundGcpPubsub#comment}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.id"></a>

```csharp
public string Id { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id | NotificationIntegrationOutboundGcpPubsub#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `Timeouts`<sup>Optional</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.timeouts"></a>

```csharp
public NotificationIntegrationOutboundGcpPubsubTimeouts Timeouts { get; set; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#timeouts | NotificationIntegrationOutboundGcpPubsub#timeouts}

---

### NotificationIntegrationOutboundGcpPubsubDescribeOutput <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsubDescribeOutput {

};
```


### NotificationIntegrationOutboundGcpPubsubShowOutput <a name="NotificationIntegrationOutboundGcpPubsubShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsubShowOutput {

};
```


### NotificationIntegrationOutboundGcpPubsubTimeouts <a name="NotificationIntegrationOutboundGcpPubsubTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsubTimeouts {
    string Create = null,
    string Delete = null,
    string Read = null,
    string Update = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.create">Create</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#create \| NotificationIntegrationOutboundGcpPubsub#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.delete">Delete</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#delete \| NotificationIntegrationOutboundGcpPubsub#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.read">Read</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#read \| NotificationIntegrationOutboundGcpPubsub#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.update">Update</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#update \| NotificationIntegrationOutboundGcpPubsub#update}. |

---

##### `Create`<sup>Optional</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.create"></a>

```csharp
public string Create { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#create | NotificationIntegrationOutboundGcpPubsub#create}.

---

##### `Delete`<sup>Optional</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.delete"></a>

```csharp
public string Delete { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#delete | NotificationIntegrationOutboundGcpPubsub#delete}.

---

##### `Read`<sup>Optional</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.read"></a>

```csharp
public string Read { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#read | NotificationIntegrationOutboundGcpPubsub#read}.

---

##### `Update`<sup>Optional</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.update"></a>

```csharp
public string Update { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#update | NotificationIntegrationOutboundGcpPubsub#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationOutboundGcpPubsubDescribeOutputList <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsubDescribeOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey"></a>

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get"></a>

```csharp
private NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount">GcpPubsubServiceAccount</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubTopicName">GcpPubsubTopicName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput">NotificationIntegrationOutboundGcpPubsubDescribeOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `GcpPubsubServiceAccount`<sup>Required</sup> <a name="GcpPubsubServiceAccount" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```csharp
public string GcpPubsubServiceAccount { get; }
```

- *Type:* string

---

##### `GcpPubsubTopicName`<sup>Required</sup> <a name="GcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubTopicName"></a>

```csharp
public string GcpPubsubTopicName { get; }
```

- *Type:* string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.internalValue"></a>

```csharp
public NotificationIntegrationOutboundGcpPubsubDescribeOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput">NotificationIntegrationOutboundGcpPubsubDescribeOutput</a>

---


### NotificationIntegrationOutboundGcpPubsubShowOutputList <a name="NotificationIntegrationOutboundGcpPubsubShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsubShowOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey"></a>

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get"></a>

```csharp
private NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference <a name="NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.category">Category</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.name">Name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.type">Type</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput">NotificationIntegrationOutboundGcpPubsubShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `Category`<sup>Required</sup> <a name="Category" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.category"></a>

```csharp
public string Category { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.createdOn"></a>

```csharp
public string CreatedOn { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

##### `Type`<sup>Required</sup> <a name="Type" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.type"></a>

```csharp
public string Type { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.internalValue"></a>

```csharp
public NotificationIntegrationOutboundGcpPubsubShowOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput">NotificationIntegrationOutboundGcpPubsubShowOutput</a>

---


### NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference <a name="NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetCreate">ResetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetDelete">ResetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetRead">ResetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetUpdate">ResetUpdate</a></code> | *No description.* |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `ResetCreate` <a name="ResetCreate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetCreate"></a>

```csharp
private void ResetCreate()
```

##### `ResetDelete` <a name="ResetDelete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetDelete"></a>

```csharp
private void ResetDelete()
```

##### `ResetRead` <a name="ResetRead" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetRead"></a>

```csharp
private void ResetRead()
```

##### `ResetUpdate` <a name="ResetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetUpdate"></a>

```csharp
private void ResetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.createInput">CreateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.deleteInput">DeleteInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.readInput">ReadInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.updateInput">UpdateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.create">Create</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.delete">Delete</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.read">Read</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.update">Update</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.internalValue">InternalValue</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `CreateInput`<sup>Optional</sup> <a name="CreateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.createInput"></a>

```csharp
public string CreateInput { get; }
```

- *Type:* string

---

##### `DeleteInput`<sup>Optional</sup> <a name="DeleteInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.deleteInput"></a>

```csharp
public string DeleteInput { get; }
```

- *Type:* string

---

##### `ReadInput`<sup>Optional</sup> <a name="ReadInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.readInput"></a>

```csharp
public string ReadInput { get; }
```

- *Type:* string

---

##### `UpdateInput`<sup>Optional</sup> <a name="UpdateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.updateInput"></a>

```csharp
public string UpdateInput { get; }
```

- *Type:* string

---

##### `Create`<sup>Required</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.create"></a>

```csharp
public string Create { get; }
```

- *Type:* string

---

##### `Delete`<sup>Required</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.delete"></a>

```csharp
public string Delete { get; }
```

- *Type:* string

---

##### `Read`<sup>Required</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.read"></a>

```csharp
public string Read { get; }
```

- *Type:* string

---

##### `Update`<sup>Required</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.update"></a>

```csharp
public string Update { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.internalValue"></a>

```csharp
public IResolvable|NotificationIntegrationOutboundGcpPubsubTimeouts InternalValue { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

---



