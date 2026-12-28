# `notificationIntegrationInboundGcpPubsub` Submodule <a name="`notificationIntegrationInboundGcpPubsub` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationInboundGcpPubsub <a name="NotificationIntegrationInboundGcpPubsub" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub"></a>

- *Implements:* Constructs.IConstruct, Constructs.IDependable, Io.Cdktn.ITerraformResource, Io.Cdktn.ITerraformDependable, Io.Cdktn.ITerraformAddressable, Io.Cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub | snowflake_notification_integration_inbound_gcp_pubsub}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsub(Construct Scope, string Id, NotificationIntegrationInboundGcpPubsubConfig Config);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.scope">Scope</a></code> | <code>Constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.id">Id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.config">Config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig">NotificationIntegrationInboundGcpPubsubConfig</a></code> | *No description.* |

---

##### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `Config`<sup>Required</sup> <a name="Config" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig">NotificationIntegrationInboundGcpPubsubConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toHclTerraform">ToHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addDependsOn">AddDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addMoveTarget">AddMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.hasResourceMove">HasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom">ImportFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.instanceFqn">InstanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveFromId">MoveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo">MoveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveToId">MoveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts">PutTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetComment">ResetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetId">ResetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetTimeouts">ResetTimeouts</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toString"></a>

```csharp
private string ToString()
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.with"></a>

```csharp
private IConstruct With(params IMixin[] Mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `Mixins`<sup>Required</sup> <a name="Mixins" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.with.parameter.mixins"></a>

- *Type:* params Constructs.IMixin[]

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride"></a>

```csharp
private void AddOverride(string Path, object Value)
```

###### `Path`<sup>Required</sup> <a name="Path" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride.parameter.path"></a>

- *Type:* string

---

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride.parameter.value"></a>

- *Type:* object

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.overrideLogicalId"></a>

```csharp
private void OverrideLogicalId(string NewLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `NewLogicalId`<sup>Required</sup> <a name="NewLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetOverrideLogicalId"></a>

```csharp
private void ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toHclTerraform"></a>

```csharp
private object ToHclTerraform()
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toMetadata"></a>

```csharp
private object ToMetadata()
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toTerraform"></a>

```csharp
private object ToTerraform()
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addDependsOn"></a>

```csharp
private void AddDependsOn(ITerraformDependable Dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `Dependency`<sup>Required</sup> <a name="Dependency" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addDependsOn.parameter.dependency"></a>

- *Type:* Io.Cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addMoveTarget"></a>

```csharp
private void AddMoveTarget(string MoveTarget)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.hasResourceMove"></a>

```csharp
private TerraformResourceMoveByTarget|TerraformResourceMoveById HasResourceMove()
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom"></a>

```csharp
private void ImportFrom(string Id, TerraformProvider Provider = null)
```

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom.parameter.id"></a>

- *Type:* string

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.instanceFqn"></a>

```csharp
private string InstanceFqn(string|double Key)
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `Key`<sup>Required</sup> <a name="Key" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.instanceFqn.parameter.key"></a>

- *Type:* string|double

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveFromId"></a>

```csharp
private void MoveFromId(string Id)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo"></a>

```csharp
private void MoveTo(string MoveTarget, string|double Index = null)
```

Moves this resource to the target resource given by moveTarget.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `Index`<sup>Optional</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo.parameter.index"></a>

- *Type:* string|double

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveToId"></a>

```csharp
private void MoveToId(string Id)
```

Moves this resource to the resource corresponding to "id".

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `PutTimeouts` <a name="PutTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts"></a>

```csharp
private void PutTimeouts(NotificationIntegrationInboundGcpPubsubTimeouts Value)
```

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

---

##### `ResetComment` <a name="ResetComment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetComment"></a>

```csharp
private void ResetComment()
```

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetId"></a>

```csharp
private void ResetId()
```

##### `ResetTimeouts` <a name="ResetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetTimeouts"></a>

```csharp
private void ResetTimeouts()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformResource">IsTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a NotificationIntegrationInboundGcpPubsub resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isConstruct"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationInboundGcpPubsub.IsConstruct(object X);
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

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isConstruct.parameter.x"></a>

- *Type:* object

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformElement"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationInboundGcpPubsub.IsTerraformElement(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformElement.parameter.x"></a>

- *Type:* object

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformResource"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationInboundGcpPubsub.IsTerraformResource(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformResource.parameter.x"></a>

- *Type:* object

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationInboundGcpPubsub.GenerateConfigForImport(Construct Scope, string ImportToId, string ImportFromId, TerraformProvider Provider = null);
```

Generates CDKTN code for importing a NotificationIntegrationInboundGcpPubsub resource upon running "cdktn plan <stack-name>".

###### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

###### `ImportToId`<sup>Required</sup> <a name="ImportToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the NotificationIntegrationInboundGcpPubsub to import.

---

###### `ImportFromId`<sup>Required</sup> <a name="ImportFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing NotificationIntegrationInboundGcpPubsub that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#import | import section} in the documentation of this resource for the id to use

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationInboundGcpPubsub to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.node">Node</a></code> | <code>Constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.cdktfStack">CdktfStack</a></code> | <code>Io.Cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>System.Collections.Generic.IDictionary<string, object></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformResourceType">TerraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>Io.Cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.dependsOn">DependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.describeOutput">DescribeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList">NotificationIntegrationInboundGcpPubsubDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fullyQualifiedName">FullyQualifiedName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList">NotificationIntegrationInboundGcpPubsubShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.commentInput">CommentInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabledInput">EnabledInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionNameInput">GcpPubsubSubscriptionNameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.idInput">IdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.nameInput">NameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeoutsInput">TimeoutsInput</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabled">Enabled</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.name">Name</a></code> | <code>string</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.node"></a>

```csharp
public Node Node { get; }
```

- *Type:* Constructs.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.cdktfStack"></a>

```csharp
public TerraformStack CdktfStack { get; }
```

- *Type:* Io.Cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.friendlyUniqueId"></a>

```csharp
public string FriendlyUniqueId { get; }
```

- *Type:* string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformMetaArguments"></a>

```csharp
public System.Collections.Generic.IDictionary<string, object> TerraformMetaArguments { get; }
```

- *Type:* System.Collections.Generic.IDictionary<string, object>

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformResourceType"></a>

```csharp
public string TerraformResourceType { get; }
```

- *Type:* string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformGeneratorMetadata"></a>

```csharp
public TerraformProviderGeneratorMetadata TerraformGeneratorMetadata { get; }
```

- *Type:* Io.Cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.count"></a>

```csharp
public double|TerraformCount Count { get; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.dependsOn"></a>

```csharp
public string[] DependsOn { get; }
```

- *Type:* string[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provider"></a>

```csharp
public TerraformProvider Provider { get; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `DescribeOutput`<sup>Required</sup> <a name="DescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.describeOutput"></a>

```csharp
public NotificationIntegrationInboundGcpPubsubDescribeOutputList DescribeOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList">NotificationIntegrationInboundGcpPubsubDescribeOutputList</a>

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `FullyQualifiedName`<sup>Required</sup> <a name="FullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fullyQualifiedName"></a>

```csharp
public string FullyQualifiedName { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.showOutput"></a>

```csharp
public NotificationIntegrationInboundGcpPubsubShowOutputList ShowOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList">NotificationIntegrationInboundGcpPubsubShowOutputList</a>

---

##### `Timeouts`<sup>Required</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeouts"></a>

```csharp
public NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference Timeouts { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference</a>

---

##### `CommentInput`<sup>Optional</sup> <a name="CommentInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.commentInput"></a>

```csharp
public string CommentInput { get; }
```

- *Type:* string

---

##### `EnabledInput`<sup>Optional</sup> <a name="EnabledInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabledInput"></a>

```csharp
public bool|IResolvable EnabledInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `GcpPubsubSubscriptionNameInput`<sup>Optional</sup> <a name="GcpPubsubSubscriptionNameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionNameInput"></a>

```csharp
public string GcpPubsubSubscriptionNameInput { get; }
```

- *Type:* string

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.idInput"></a>

```csharp
public string IdInput { get; }
```

- *Type:* string

---

##### `NameInput`<sup>Optional</sup> <a name="NameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.nameInput"></a>

```csharp
public string NameInput { get; }
```

- *Type:* string

---

##### `TimeoutsInput`<sup>Optional</sup> <a name="TimeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeoutsInput"></a>

```csharp
public IResolvable|NotificationIntegrationInboundGcpPubsubTimeouts TimeoutsInput { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabled"></a>

```csharp
public bool|IResolvable Enabled { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionName"></a>

```csharp
public string GcpPubsubSubscriptionName { get; }
```

- *Type:* string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.tfResourceType">TfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.tfResourceType"></a>

```csharp
public string TfResourceType { get; }
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationInboundGcpPubsubConfig <a name="NotificationIntegrationInboundGcpPubsubConfig" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsubConfig {
    SSHProvisionerConnection|WinrmProvisionerConnection Connection = null,
    double|TerraformCount Count = null,
    ITerraformDependable[] DependsOn = null,
    ITerraformIterator ForEach = null,
    TerraformResourceLifecycle Lifecycle = null,
    TerraformProvider Provider = null,
    (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners = null,
    bool|IResolvable Enabled,
    string GcpPubsubSubscriptionName,
    string Name,
    string Comment = null,
    string Id = null,
    NotificationIntegrationInboundGcpPubsubTimeouts Timeouts = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.dependsOn">DependsOn</a></code> | <code>Io.Cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.enabled">Enabled</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>string</code> | Specifies the ID of the Pub/Sub topic subscription that Snowflake reads the event messages from. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.name">Name</a></code> | <code>string</code> | Specifies the identifier for the notification integration inbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.comment">Comment</a></code> | <code>string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.id">Id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#id \| NotificationIntegrationInboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; set; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.count"></a>

```csharp
public double|TerraformCount Count { get; set; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.dependsOn"></a>

```csharp
public ITerraformDependable[] DependsOn { get; set; }
```

- *Type:* Io.Cdktn.ITerraformDependable[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; set; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; set; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provider"></a>

```csharp
public TerraformProvider Provider { get; set; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; set; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.enabled"></a>

```csharp
public bool|IResolvable Enabled { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#enabled | NotificationIntegrationInboundGcpPubsub#enabled}

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.gcpPubsubSubscriptionName"></a>

```csharp
public string GcpPubsubSubscriptionName { get; set; }
```

- *Type:* string

Specifies the ID of the Pub/Sub topic subscription that Snowflake reads the event messages from.

One integration supports one subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#gcp_pubsub_subscription_name | NotificationIntegrationInboundGcpPubsub#gcp_pubsub_subscription_name}

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.name"></a>

```csharp
public string Name { get; set; }
```

- *Type:* string

Specifies the identifier for the notification integration inbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#name | NotificationIntegrationInboundGcpPubsub#name}

---

##### `Comment`<sup>Optional</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.comment"></a>

```csharp
public string Comment { get; set; }
```

- *Type:* string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#comment | NotificationIntegrationInboundGcpPubsub#comment}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.id"></a>

```csharp
public string Id { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#id | NotificationIntegrationInboundGcpPubsub#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `Timeouts`<sup>Optional</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.timeouts"></a>

```csharp
public NotificationIntegrationInboundGcpPubsubTimeouts Timeouts { get; set; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#timeouts | NotificationIntegrationInboundGcpPubsub#timeouts}

---

### NotificationIntegrationInboundGcpPubsubDescribeOutput <a name="NotificationIntegrationInboundGcpPubsubDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsubDescribeOutput {

};
```


### NotificationIntegrationInboundGcpPubsubShowOutput <a name="NotificationIntegrationInboundGcpPubsubShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsubShowOutput {

};
```


### NotificationIntegrationInboundGcpPubsubTimeouts <a name="NotificationIntegrationInboundGcpPubsubTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsubTimeouts {
    string Create = null,
    string Delete = null,
    string Read = null,
    string Update = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.create">Create</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#create \| NotificationIntegrationInboundGcpPubsub#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.delete">Delete</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#delete \| NotificationIntegrationInboundGcpPubsub#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.read">Read</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#read \| NotificationIntegrationInboundGcpPubsub#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.update">Update</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#update \| NotificationIntegrationInboundGcpPubsub#update}. |

---

##### `Create`<sup>Optional</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.create"></a>

```csharp
public string Create { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#create | NotificationIntegrationInboundGcpPubsub#create}.

---

##### `Delete`<sup>Optional</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.delete"></a>

```csharp
public string Delete { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#delete | NotificationIntegrationInboundGcpPubsub#delete}.

---

##### `Read`<sup>Optional</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.read"></a>

```csharp
public string Read { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#read | NotificationIntegrationInboundGcpPubsub#read}.

---

##### `Update`<sup>Optional</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.update"></a>

```csharp
public string Update { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#update | NotificationIntegrationInboundGcpPubsub#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationInboundGcpPubsubDescribeOutputList <a name="NotificationIntegrationInboundGcpPubsubDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsubDescribeOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.allWithMapKey"></a>

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.get"></a>

```csharp
private NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference <a name="NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount">GcpPubsubServiceAccount</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput">NotificationIntegrationInboundGcpPubsubDescribeOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `GcpPubsubServiceAccount`<sup>Required</sup> <a name="GcpPubsubServiceAccount" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```csharp
public string GcpPubsubServiceAccount { get; }
```

- *Type:* string

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubSubscriptionName"></a>

```csharp
public string GcpPubsubSubscriptionName { get; }
```

- *Type:* string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.internalValue"></a>

```csharp
public NotificationIntegrationInboundGcpPubsubDescribeOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput">NotificationIntegrationInboundGcpPubsubDescribeOutput</a>

---


### NotificationIntegrationInboundGcpPubsubShowOutputList <a name="NotificationIntegrationInboundGcpPubsubShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsubShowOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.allWithMapKey"></a>

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.get"></a>

```csharp
private NotificationIntegrationInboundGcpPubsubShowOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### NotificationIntegrationInboundGcpPubsubShowOutputOutputReference <a name="NotificationIntegrationInboundGcpPubsubShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsubShowOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.category">Category</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.name">Name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.type">Type</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput">NotificationIntegrationInboundGcpPubsubShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `Category`<sup>Required</sup> <a name="Category" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.category"></a>

```csharp
public string Category { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.createdOn"></a>

```csharp
public string CreatedOn { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

##### `Type`<sup>Required</sup> <a name="Type" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.type"></a>

```csharp
public string Type { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.internalValue"></a>

```csharp
public NotificationIntegrationInboundGcpPubsubShowOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput">NotificationIntegrationInboundGcpPubsubShowOutput</a>

---


### NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference <a name="NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetCreate">ResetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetDelete">ResetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetRead">ResetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetUpdate">ResetUpdate</a></code> | *No description.* |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `ResetCreate` <a name="ResetCreate" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetCreate"></a>

```csharp
private void ResetCreate()
```

##### `ResetDelete` <a name="ResetDelete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetDelete"></a>

```csharp
private void ResetDelete()
```

##### `ResetRead` <a name="ResetRead" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetRead"></a>

```csharp
private void ResetRead()
```

##### `ResetUpdate` <a name="ResetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetUpdate"></a>

```csharp
private void ResetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.createInput">CreateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.deleteInput">DeleteInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.readInput">ReadInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.updateInput">UpdateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.create">Create</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.delete">Delete</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.read">Read</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.update">Update</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.internalValue">InternalValue</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `CreateInput`<sup>Optional</sup> <a name="CreateInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.createInput"></a>

```csharp
public string CreateInput { get; }
```

- *Type:* string

---

##### `DeleteInput`<sup>Optional</sup> <a name="DeleteInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.deleteInput"></a>

```csharp
public string DeleteInput { get; }
```

- *Type:* string

---

##### `ReadInput`<sup>Optional</sup> <a name="ReadInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.readInput"></a>

```csharp
public string ReadInput { get; }
```

- *Type:* string

---

##### `UpdateInput`<sup>Optional</sup> <a name="UpdateInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.updateInput"></a>

```csharp
public string UpdateInput { get; }
```

- *Type:* string

---

##### `Create`<sup>Required</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.create"></a>

```csharp
public string Create { get; }
```

- *Type:* string

---

##### `Delete`<sup>Required</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.delete"></a>

```csharp
public string Delete { get; }
```

- *Type:* string

---

##### `Read`<sup>Required</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.read"></a>

```csharp
public string Read { get; }
```

- *Type:* string

---

##### `Update`<sup>Required</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.update"></a>

```csharp
public string Update { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.internalValue"></a>

```csharp
public IResolvable|NotificationIntegrationInboundGcpPubsubTimeouts InternalValue { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

---



