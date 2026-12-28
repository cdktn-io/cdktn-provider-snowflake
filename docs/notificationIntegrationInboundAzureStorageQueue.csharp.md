# `notificationIntegrationInboundAzureStorageQueue` Submodule <a name="`notificationIntegrationInboundAzureStorageQueue` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationInboundAzureStorageQueue <a name="NotificationIntegrationInboundAzureStorageQueue" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue"></a>

- *Implements:* Constructs.IConstruct, Constructs.IDependable, Io.Cdktn.ITerraformResource, Io.Cdktn.ITerraformDependable, Io.Cdktn.ITerraformAddressable, Io.Cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue | snowflake_notification_integration_inbound_azure_storage_queue}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueue(Construct Scope, string Id, NotificationIntegrationInboundAzureStorageQueueConfig Config);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.scope">Scope</a></code> | <code>Constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.id">Id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.config">Config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig">NotificationIntegrationInboundAzureStorageQueueConfig</a></code> | *No description.* |

---

##### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `Config`<sup>Required</sup> <a name="Config" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig">NotificationIntegrationInboundAzureStorageQueueConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toHclTerraform">ToHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addDependsOn">AddDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addMoveTarget">AddMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.hasResourceMove">HasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom">ImportFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.instanceFqn">InstanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveFromId">MoveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo">MoveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveToId">MoveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts">PutTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetComment">ResetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetId">ResetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetTimeouts">ResetTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetUsePrivatelinkEndpoint">ResetUsePrivatelinkEndpoint</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toString"></a>

```csharp
private string ToString()
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.with"></a>

```csharp
private IConstruct With(params IMixin[] Mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `Mixins`<sup>Required</sup> <a name="Mixins" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.with.parameter.mixins"></a>

- *Type:* params Constructs.IMixin[]

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride"></a>

```csharp
private void AddOverride(string Path, object Value)
```

###### `Path`<sup>Required</sup> <a name="Path" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride.parameter.path"></a>

- *Type:* string

---

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride.parameter.value"></a>

- *Type:* object

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.overrideLogicalId"></a>

```csharp
private void OverrideLogicalId(string NewLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `NewLogicalId`<sup>Required</sup> <a name="NewLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetOverrideLogicalId"></a>

```csharp
private void ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toHclTerraform"></a>

```csharp
private object ToHclTerraform()
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toMetadata"></a>

```csharp
private object ToMetadata()
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toTerraform"></a>

```csharp
private object ToTerraform()
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addDependsOn"></a>

```csharp
private void AddDependsOn(ITerraformDependable Dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `Dependency`<sup>Required</sup> <a name="Dependency" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addDependsOn.parameter.dependency"></a>

- *Type:* Io.Cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addMoveTarget"></a>

```csharp
private void AddMoveTarget(string MoveTarget)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.hasResourceMove"></a>

```csharp
private TerraformResourceMoveByTarget|TerraformResourceMoveById HasResourceMove()
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom"></a>

```csharp
private void ImportFrom(string Id, TerraformProvider Provider = null)
```

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom.parameter.id"></a>

- *Type:* string

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.instanceFqn"></a>

```csharp
private string InstanceFqn(string|double Key)
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `Key`<sup>Required</sup> <a name="Key" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.instanceFqn.parameter.key"></a>

- *Type:* string|double

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveFromId"></a>

```csharp
private void MoveFromId(string Id)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo"></a>

```csharp
private void MoveTo(string MoveTarget, string|double Index = null)
```

Moves this resource to the target resource given by moveTarget.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `Index`<sup>Optional</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo.parameter.index"></a>

- *Type:* string|double

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveToId"></a>

```csharp
private void MoveToId(string Id)
```

Moves this resource to the resource corresponding to "id".

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `PutTimeouts` <a name="PutTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts"></a>

```csharp
private void PutTimeouts(NotificationIntegrationInboundAzureStorageQueueTimeouts Value)
```

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

---

##### `ResetComment` <a name="ResetComment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetComment"></a>

```csharp
private void ResetComment()
```

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetId"></a>

```csharp
private void ResetId()
```

##### `ResetTimeouts` <a name="ResetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetTimeouts"></a>

```csharp
private void ResetTimeouts()
```

##### `ResetUsePrivatelinkEndpoint` <a name="ResetUsePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetUsePrivatelinkEndpoint"></a>

```csharp
private void ResetUsePrivatelinkEndpoint()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource">IsTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a NotificationIntegrationInboundAzureStorageQueue resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationInboundAzureStorageQueue.IsConstruct(object X);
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

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct.parameter.x"></a>

- *Type:* object

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationInboundAzureStorageQueue.IsTerraformElement(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement.parameter.x"></a>

- *Type:* object

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationInboundAzureStorageQueue.IsTerraformResource(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource.parameter.x"></a>

- *Type:* object

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

NotificationIntegrationInboundAzureStorageQueue.GenerateConfigForImport(Construct Scope, string ImportToId, string ImportFromId, TerraformProvider Provider = null);
```

Generates CDKTN code for importing a NotificationIntegrationInboundAzureStorageQueue resource upon running "cdktn plan <stack-name>".

###### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

###### `ImportToId`<sup>Required</sup> <a name="ImportToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the NotificationIntegrationInboundAzureStorageQueue to import.

---

###### `ImportFromId`<sup>Required</sup> <a name="ImportFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing NotificationIntegrationInboundAzureStorageQueue that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#import | import section} in the documentation of this resource for the id to use

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationInboundAzureStorageQueue to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.node">Node</a></code> | <code>Constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.cdktfStack">CdktfStack</a></code> | <code>Io.Cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>System.Collections.Generic.IDictionary<string, object></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformResourceType">TerraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>Io.Cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.dependsOn">DependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.describeOutput">DescribeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList">NotificationIntegrationInboundAzureStorageQueueDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fullyQualifiedName">FullyQualifiedName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList">NotificationIntegrationInboundAzureStorageQueueShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference">NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUriInput">AzureStorageQueuePrimaryUriInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantIdInput">AzureTenantIdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.commentInput">CommentInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabledInput">EnabledInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.idInput">IdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.nameInput">NameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeoutsInput">TimeoutsInput</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpointInput">UsePrivatelinkEndpointInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUri">AzureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantId">AzureTenantId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabled">Enabled</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.name">Name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpoint">UsePrivatelinkEndpoint</a></code> | <code>string</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.node"></a>

```csharp
public Node Node { get; }
```

- *Type:* Constructs.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.cdktfStack"></a>

```csharp
public TerraformStack CdktfStack { get; }
```

- *Type:* Io.Cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.friendlyUniqueId"></a>

```csharp
public string FriendlyUniqueId { get; }
```

- *Type:* string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformMetaArguments"></a>

```csharp
public System.Collections.Generic.IDictionary<string, object> TerraformMetaArguments { get; }
```

- *Type:* System.Collections.Generic.IDictionary<string, object>

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformResourceType"></a>

```csharp
public string TerraformResourceType { get; }
```

- *Type:* string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformGeneratorMetadata"></a>

```csharp
public TerraformProviderGeneratorMetadata TerraformGeneratorMetadata { get; }
```

- *Type:* Io.Cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.count"></a>

```csharp
public double|TerraformCount Count { get; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.dependsOn"></a>

```csharp
public string[] DependsOn { get; }
```

- *Type:* string[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provider"></a>

```csharp
public TerraformProvider Provider { get; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `DescribeOutput`<sup>Required</sup> <a name="DescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.describeOutput"></a>

```csharp
public NotificationIntegrationInboundAzureStorageQueueDescribeOutputList DescribeOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList">NotificationIntegrationInboundAzureStorageQueueDescribeOutputList</a>

---

##### `FullyQualifiedName`<sup>Required</sup> <a name="FullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fullyQualifiedName"></a>

```csharp
public string FullyQualifiedName { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.showOutput"></a>

```csharp
public NotificationIntegrationInboundAzureStorageQueueShowOutputList ShowOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList">NotificationIntegrationInboundAzureStorageQueueShowOutputList</a>

---

##### `Timeouts`<sup>Required</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeouts"></a>

```csharp
public NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference Timeouts { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference">NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference</a>

---

##### `AzureStorageQueuePrimaryUriInput`<sup>Optional</sup> <a name="AzureStorageQueuePrimaryUriInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUriInput"></a>

```csharp
public string AzureStorageQueuePrimaryUriInput { get; }
```

- *Type:* string

---

##### `AzureTenantIdInput`<sup>Optional</sup> <a name="AzureTenantIdInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantIdInput"></a>

```csharp
public string AzureTenantIdInput { get; }
```

- *Type:* string

---

##### `CommentInput`<sup>Optional</sup> <a name="CommentInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.commentInput"></a>

```csharp
public string CommentInput { get; }
```

- *Type:* string

---

##### `EnabledInput`<sup>Optional</sup> <a name="EnabledInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabledInput"></a>

```csharp
public bool|IResolvable EnabledInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.idInput"></a>

```csharp
public string IdInput { get; }
```

- *Type:* string

---

##### `NameInput`<sup>Optional</sup> <a name="NameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.nameInput"></a>

```csharp
public string NameInput { get; }
```

- *Type:* string

---

##### `TimeoutsInput`<sup>Optional</sup> <a name="TimeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeoutsInput"></a>

```csharp
public IResolvable|NotificationIntegrationInboundAzureStorageQueueTimeouts TimeoutsInput { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

---

##### `UsePrivatelinkEndpointInput`<sup>Optional</sup> <a name="UsePrivatelinkEndpointInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpointInput"></a>

```csharp
public string UsePrivatelinkEndpointInput { get; }
```

- *Type:* string

---

##### `AzureStorageQueuePrimaryUri`<sup>Required</sup> <a name="AzureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUri"></a>

```csharp
public string AzureStorageQueuePrimaryUri { get; }
```

- *Type:* string

---

##### `AzureTenantId`<sup>Required</sup> <a name="AzureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantId"></a>

```csharp
public string AzureTenantId { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabled"></a>

```csharp
public bool|IResolvable Enabled { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

##### `UsePrivatelinkEndpoint`<sup>Required</sup> <a name="UsePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpoint"></a>

```csharp
public string UsePrivatelinkEndpoint { get; }
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.tfResourceType">TfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.tfResourceType"></a>

```csharp
public string TfResourceType { get; }
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationInboundAzureStorageQueueConfig <a name="NotificationIntegrationInboundAzureStorageQueueConfig" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueueConfig {
    SSHProvisionerConnection|WinrmProvisionerConnection Connection = null,
    double|TerraformCount Count = null,
    ITerraformDependable[] DependsOn = null,
    ITerraformIterator ForEach = null,
    TerraformResourceLifecycle Lifecycle = null,
    TerraformProvider Provider = null,
    (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners = null,
    string AzureStorageQueuePrimaryUri,
    string AzureTenantId,
    bool|IResolvable Enabled,
    string Name,
    string Comment = null,
    string Id = null,
    NotificationIntegrationInboundAzureStorageQueueTimeouts Timeouts = null,
    string UsePrivatelinkEndpoint = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.dependsOn">DependsOn</a></code> | <code>Io.Cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureStorageQueuePrimaryUri">AzureStorageQueuePrimaryUri</a></code> | <code>string</code> | Specifies the URL of the Azure Queue Storage queue that receives the Event Grid notifications, in the format `https://<storage_queue_account>.queue.core.windows.net/<storage_queue_name>`. One integration supports one queue. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureTenantId">AzureTenantId</a></code> | <code>string</code> | Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the Event Grid subscription. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.enabled">Enabled</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.name">Name</a></code> | <code>string</code> | Specifies the identifier for the notification integration inbound azure storage queue; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.comment">Comment</a></code> | <code>string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.id">Id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#id \| NotificationIntegrationInboundAzureStorageQueue#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | timeouts block. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.usePrivatelinkEndpoint">UsePrivatelinkEndpoint</a></code> | <code>string</code> | (Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether to use private connectivity to the queue. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; set; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.count"></a>

```csharp
public double|TerraformCount Count { get; set; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.dependsOn"></a>

```csharp
public ITerraformDependable[] DependsOn { get; set; }
```

- *Type:* Io.Cdktn.ITerraformDependable[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; set; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; set; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provider"></a>

```csharp
public TerraformProvider Provider { get; set; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; set; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `AzureStorageQueuePrimaryUri`<sup>Required</sup> <a name="AzureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureStorageQueuePrimaryUri"></a>

```csharp
public string AzureStorageQueuePrimaryUri { get; set; }
```

- *Type:* string

Specifies the URL of the Azure Queue Storage queue that receives the Event Grid notifications, in the format `https://<storage_queue_account>.queue.core.windows.net/<storage_queue_name>`. One integration supports one queue.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#azure_storage_queue_primary_uri | NotificationIntegrationInboundAzureStorageQueue#azure_storage_queue_primary_uri}

---

##### `AzureTenantId`<sup>Required</sup> <a name="AzureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureTenantId"></a>

```csharp
public string AzureTenantId { get; set; }
```

- *Type:* string

Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the Event Grid subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#azure_tenant_id | NotificationIntegrationInboundAzureStorageQueue#azure_tenant_id}

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.enabled"></a>

```csharp
public bool|IResolvable Enabled { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#enabled | NotificationIntegrationInboundAzureStorageQueue#enabled}

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.name"></a>

```csharp
public string Name { get; set; }
```

- *Type:* string

Specifies the identifier for the notification integration inbound azure storage queue;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#name | NotificationIntegrationInboundAzureStorageQueue#name}

---

##### `Comment`<sup>Optional</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.comment"></a>

```csharp
public string Comment { get; set; }
```

- *Type:* string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#comment | NotificationIntegrationInboundAzureStorageQueue#comment}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.id"></a>

```csharp
public string Id { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#id | NotificationIntegrationInboundAzureStorageQueue#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `Timeouts`<sup>Optional</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.timeouts"></a>

```csharp
public NotificationIntegrationInboundAzureStorageQueueTimeouts Timeouts { get; set; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#timeouts | NotificationIntegrationInboundAzureStorageQueue#timeouts}

---

##### `UsePrivatelinkEndpoint`<sup>Optional</sup> <a name="UsePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.usePrivatelinkEndpoint"></a>

```csharp
public string UsePrivatelinkEndpoint { get; set; }
```

- *Type:* string

(Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether to use private connectivity to the queue.

Available options are: "true" or "false". When the value is not set in the configuration the provider will put "default" there which means to use the Snowflake default for this value.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#use_privatelink_endpoint | NotificationIntegrationInboundAzureStorageQueue#use_privatelink_endpoint}

---

### NotificationIntegrationInboundAzureStorageQueueDescribeOutput <a name="NotificationIntegrationInboundAzureStorageQueueDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueueDescribeOutput {

};
```


### NotificationIntegrationInboundAzureStorageQueueShowOutput <a name="NotificationIntegrationInboundAzureStorageQueueShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueueShowOutput {

};
```


### NotificationIntegrationInboundAzureStorageQueueTimeouts <a name="NotificationIntegrationInboundAzureStorageQueueTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueueTimeouts {
    string Create = null,
    string Delete = null,
    string Read = null,
    string Update = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.create">Create</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#create \| NotificationIntegrationInboundAzureStorageQueue#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.delete">Delete</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#delete \| NotificationIntegrationInboundAzureStorageQueue#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.read">Read</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#read \| NotificationIntegrationInboundAzureStorageQueue#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.update">Update</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#update \| NotificationIntegrationInboundAzureStorageQueue#update}. |

---

##### `Create`<sup>Optional</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.create"></a>

```csharp
public string Create { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#create | NotificationIntegrationInboundAzureStorageQueue#create}.

---

##### `Delete`<sup>Optional</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.delete"></a>

```csharp
public string Delete { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#delete | NotificationIntegrationInboundAzureStorageQueue#delete}.

---

##### `Read`<sup>Optional</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.read"></a>

```csharp
public string Read { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#read | NotificationIntegrationInboundAzureStorageQueue#read}.

---

##### `Update`<sup>Optional</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.update"></a>

```csharp
public string Update { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#update | NotificationIntegrationInboundAzureStorageQueue#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationInboundAzureStorageQueueDescribeOutputList <a name="NotificationIntegrationInboundAzureStorageQueueDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueueDescribeOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.allWithMapKey"></a>

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.get"></a>

```csharp
private NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference <a name="NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureConsentUrl">AzureConsentUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureMultiTenantAppName">AzureMultiTenantAppName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri">AzureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.usePrivatelinkEndpoint">UsePrivatelinkEndpoint</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput">NotificationIntegrationInboundAzureStorageQueueDescribeOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `AzureConsentUrl`<sup>Required</sup> <a name="AzureConsentUrl" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureConsentUrl"></a>

```csharp
public string AzureConsentUrl { get; }
```

- *Type:* string

---

##### `AzureMultiTenantAppName`<sup>Required</sup> <a name="AzureMultiTenantAppName" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```csharp
public string AzureMultiTenantAppName { get; }
```

- *Type:* string

---

##### `AzureStorageQueuePrimaryUri`<sup>Required</sup> <a name="AzureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri"></a>

```csharp
public string AzureStorageQueuePrimaryUri { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.notificationProvider"></a>

```csharp
public string NotificationProvider { get; }
```

- *Type:* string

---

##### `UsePrivatelinkEndpoint`<sup>Required</sup> <a name="UsePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.usePrivatelinkEndpoint"></a>

```csharp
public IResolvable UsePrivatelinkEndpoint { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.internalValue"></a>

```csharp
public NotificationIntegrationInboundAzureStorageQueueDescribeOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput">NotificationIntegrationInboundAzureStorageQueueDescribeOutput</a>

---


### NotificationIntegrationInboundAzureStorageQueueShowOutputList <a name="NotificationIntegrationInboundAzureStorageQueueShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueueShowOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.allWithMapKey"></a>

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.get"></a>

```csharp
private NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference <a name="NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.category">Category</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.direction">Direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.enabled">Enabled</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.name">Name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.type">Type</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput">NotificationIntegrationInboundAzureStorageQueueShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `Category`<sup>Required</sup> <a name="Category" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.category"></a>

```csharp
public string Category { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.createdOn"></a>

```csharp
public string CreatedOn { get; }
```

- *Type:* string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.direction"></a>

```csharp
public string Direction { get; }
```

- *Type:* string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.enabled"></a>

```csharp
public IResolvable Enabled { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

##### `Type`<sup>Required</sup> <a name="Type" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.type"></a>

```csharp
public string Type { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.internalValue"></a>

```csharp
public NotificationIntegrationInboundAzureStorageQueueShowOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput">NotificationIntegrationInboundAzureStorageQueueShowOutput</a>

---


### NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference <a name="NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetCreate">ResetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetDelete">ResetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetRead">ResetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetUpdate">ResetUpdate</a></code> | *No description.* |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `ResetCreate` <a name="ResetCreate" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetCreate"></a>

```csharp
private void ResetCreate()
```

##### `ResetDelete` <a name="ResetDelete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetDelete"></a>

```csharp
private void ResetDelete()
```

##### `ResetRead` <a name="ResetRead" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetRead"></a>

```csharp
private void ResetRead()
```

##### `ResetUpdate` <a name="ResetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetUpdate"></a>

```csharp
private void ResetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.createInput">CreateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.deleteInput">DeleteInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.readInput">ReadInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.updateInput">UpdateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.create">Create</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.delete">Delete</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.read">Read</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.update">Update</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.internalValue">InternalValue</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `CreateInput`<sup>Optional</sup> <a name="CreateInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.createInput"></a>

```csharp
public string CreateInput { get; }
```

- *Type:* string

---

##### `DeleteInput`<sup>Optional</sup> <a name="DeleteInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.deleteInput"></a>

```csharp
public string DeleteInput { get; }
```

- *Type:* string

---

##### `ReadInput`<sup>Optional</sup> <a name="ReadInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.readInput"></a>

```csharp
public string ReadInput { get; }
```

- *Type:* string

---

##### `UpdateInput`<sup>Optional</sup> <a name="UpdateInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.updateInput"></a>

```csharp
public string UpdateInput { get; }
```

- *Type:* string

---

##### `Create`<sup>Required</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.create"></a>

```csharp
public string Create { get; }
```

- *Type:* string

---

##### `Delete`<sup>Required</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.delete"></a>

```csharp
public string Delete { get; }
```

- *Type:* string

---

##### `Read`<sup>Required</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.read"></a>

```csharp
public string Read { get; }
```

- *Type:* string

---

##### `Update`<sup>Required</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.update"></a>

```csharp
public string Update { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.internalValue"></a>

```csharp
public IResolvable|NotificationIntegrationInboundAzureStorageQueueTimeouts InternalValue { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

---



