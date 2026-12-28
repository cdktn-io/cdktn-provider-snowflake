# `notificationIntegrationOutboundAzureEventGrid` Submodule <a name="`notificationIntegrationOutboundAzureEventGrid` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationOutboundAzureEventGrid <a name="NotificationIntegrationOutboundAzureEventGrid" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid"></a>

- *Implements:* github.com/aws/constructs-go/constructs/v10.IConstruct, github.com/aws/constructs-go/constructs/v10.IDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformResource, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid | snowflake_notification_integration_outbound_azure_event_grid}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NewNotificationIntegrationOutboundAzureEventGrid(scope Construct, id *string, config NotificationIntegrationOutboundAzureEventGridConfig) NotificationIntegrationOutboundAzureEventGrid
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.scope">scope</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.id">id</a></code> | <code>*string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig">NotificationIntegrationOutboundAzureEventGridConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.id"></a>

- *Type:* *string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Required</sup> <a name="config" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.config"></a>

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

```go
func ToString() *string
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.with"></a>

```go
func With(mixins ...IMixin) IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.with.parameter.mixins"></a>

- *Type:* ...github.com/aws/constructs-go/constructs/v10.IMixin

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride"></a>

```go
func AddOverride(path *string, value interface{})
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride.parameter.path"></a>

- *Type:* *string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride.parameter.value"></a>

- *Type:* interface{}

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.overrideLogicalId"></a>

```go
func OverrideLogicalId(newLogicalId *string)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* *string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetOverrideLogicalId"></a>

```go
func ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toHclTerraform"></a>

```go
func ToHclTerraform() interface{}
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toMetadata"></a>

```go
func ToMetadata() interface{}
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toTerraform"></a>

```go
func ToTerraform() interface{}
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addDependsOn"></a>

```go
func AddDependsOn(dependency ITerraformDependable)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addDependsOn.parameter.dependency"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addMoveTarget"></a>

```go
func AddMoveTarget(moveTarget *string)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addMoveTarget.parameter.moveTarget"></a>

- *Type:* *string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.hasResourceMove"></a>

```go
func HasResourceMove() interface{}
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom"></a>

```go
func ImportFrom(id *string, provider TerraformProvider)
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom.parameter.id"></a>

- *Type:* *string

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.instanceFqn"></a>

```go
func InstanceFqn(key interface{}) *string
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.instanceFqn.parameter.key"></a>

- *Type:* interface{}

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveFromId"></a>

```go
func MoveFromId(id *string)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveFromId.parameter.id"></a>

- *Type:* *string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo"></a>

```go
func MoveTo(moveTarget *string, index interface{})
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo.parameter.moveTarget"></a>

- *Type:* *string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo.parameter.index"></a>

- *Type:* interface{}

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveToId"></a>

```go
func MoveToId(id *string)
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveToId.parameter.id"></a>

- *Type:* *string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `PutTimeouts` <a name="PutTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.putTimeouts"></a>

```go
func PutTimeouts(value NotificationIntegrationOutboundAzureEventGridTimeouts)
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

---

##### `ResetComment` <a name="ResetComment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetComment"></a>

```go
func ResetComment()
```

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetId"></a>

```go
func ResetId()
```

##### `ResetTimeouts` <a name="ResetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetTimeouts"></a>

```go
func ResetTimeouts()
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

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NotificationIntegrationOutboundAzureEventGrid_IsConstruct(x interface{}) *bool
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isConstruct.parameter.x"></a>

- *Type:* interface{}

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformElement"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NotificationIntegrationOutboundAzureEventGrid_IsTerraformElement(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformElement.parameter.x"></a>

- *Type:* interface{}

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformResource"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NotificationIntegrationOutboundAzureEventGrid_IsTerraformResource(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformResource.parameter.x"></a>

- *Type:* interface{}

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NotificationIntegrationOutboundAzureEventGrid_GenerateConfigForImport(scope Construct, importToId *string, importFromId *string, provider TerraformProvider) ImportableResource
```

Generates CDKTN code for importing a NotificationIntegrationOutboundAzureEventGrid resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.importToId"></a>

- *Type:* *string

The construct id used in the generated config for the NotificationIntegrationOutboundAzureEventGrid to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.importFromId"></a>

- *Type:* *string

The id of the existing NotificationIntegrationOutboundAzureEventGrid that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationOutboundAzureEventGrid to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.node">Node</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.cdktfStack">CdktfStack</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>*map[string]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformResourceType">TerraformResourceType</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.dependsOn">DependsOn</a></code> | <code>*[]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.describeOutput">DescribeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList">NotificationIntegrationOutboundAzureEventGridDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fullyQualifiedName">FullyQualifiedName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.notificationProvider">NotificationProvider</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList">NotificationIntegrationOutboundAzureEventGridShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference">NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpointInput">AzureEventGridTopicEndpointInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantIdInput">AzureTenantIdInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.commentInput">CommentInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabledInput">EnabledInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.idInput">IdInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.nameInput">NameInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeoutsInput">TimeoutsInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpoint">AzureEventGridTopicEndpoint</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantId">AzureTenantId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabled">Enabled</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.id">Id</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.name">Name</a></code> | <code>*string</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.node"></a>

```go
func Node() Node
```

- *Type:* github.com/aws/constructs-go/constructs/v10.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.cdktfStack"></a>

```go
func CdktfStack() TerraformStack
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.friendlyUniqueId"></a>

```go
func FriendlyUniqueId() *string
```

- *Type:* *string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformMetaArguments"></a>

```go
func TerraformMetaArguments() *map[string]interface{}
```

- *Type:* *map[string]interface{}

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformResourceType"></a>

```go
func TerraformResourceType() *string
```

- *Type:* *string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformGeneratorMetadata"></a>

```go
func TerraformGeneratorMetadata() TerraformProviderGeneratorMetadata
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.connection"></a>

```go
func Connection() interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.count"></a>

```go
func Count() interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.dependsOn"></a>

```go
func DependsOn() *[]*string
```

- *Type:* *[]*string

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.forEach"></a>

```go
func ForEach() ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.lifecycle"></a>

```go
func Lifecycle() TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provider"></a>

```go
func Provider() TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provisioners"></a>

```go
func Provisioners() *[]interface{}
```

- *Type:* *[]interface{}

---

##### `DescribeOutput`<sup>Required</sup> <a name="DescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.describeOutput"></a>

```go
func DescribeOutput() NotificationIntegrationOutboundAzureEventGridDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList">NotificationIntegrationOutboundAzureEventGridDescribeOutputList</a>

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `FullyQualifiedName`<sup>Required</sup> <a name="FullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fullyQualifiedName"></a>

```go
func FullyQualifiedName() *string
```

- *Type:* *string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.notificationProvider"></a>

```go
func NotificationProvider() *string
```

- *Type:* *string

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.showOutput"></a>

```go
func ShowOutput() NotificationIntegrationOutboundAzureEventGridShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList">NotificationIntegrationOutboundAzureEventGridShowOutputList</a>

---

##### `Timeouts`<sup>Required</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeouts"></a>

```go
func Timeouts() NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference">NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference</a>

---

##### `AzureEventGridTopicEndpointInput`<sup>Optional</sup> <a name="AzureEventGridTopicEndpointInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpointInput"></a>

```go
func AzureEventGridTopicEndpointInput() *string
```

- *Type:* *string

---

##### `AzureTenantIdInput`<sup>Optional</sup> <a name="AzureTenantIdInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantIdInput"></a>

```go
func AzureTenantIdInput() *string
```

- *Type:* *string

---

##### `CommentInput`<sup>Optional</sup> <a name="CommentInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.commentInput"></a>

```go
func CommentInput() *string
```

- *Type:* *string

---

##### `EnabledInput`<sup>Optional</sup> <a name="EnabledInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabledInput"></a>

```go
func EnabledInput() interface{}
```

- *Type:* interface{}

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.idInput"></a>

```go
func IdInput() *string
```

- *Type:* *string

---

##### `NameInput`<sup>Optional</sup> <a name="NameInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.nameInput"></a>

```go
func NameInput() *string
```

- *Type:* *string

---

##### `TimeoutsInput`<sup>Optional</sup> <a name="TimeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeoutsInput"></a>

```go
func TimeoutsInput() interface{}
```

- *Type:* interface{}

---

##### `AzureEventGridTopicEndpoint`<sup>Required</sup> <a name="AzureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpoint"></a>

```go
func AzureEventGridTopicEndpoint() *string
```

- *Type:* *string

---

##### `AzureTenantId`<sup>Required</sup> <a name="AzureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantId"></a>

```go
func AzureTenantId() *string
```

- *Type:* *string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabled"></a>

```go
func Enabled() interface{}
```

- *Type:* interface{}

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.name"></a>

```go
func Name() *string
```

- *Type:* *string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.tfResourceType">TfResourceType</a></code> | <code>*string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.tfResourceType"></a>

```go
func TfResourceType() *string
```

- *Type:* *string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationOutboundAzureEventGridConfig <a name="NotificationIntegrationOutboundAzureEventGridConfig" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

&notificationintegrationoutboundazureeventgrid.NotificationIntegrationOutboundAzureEventGridConfig {
	Connection: interface{},
	Count: interface{},
	DependsOn: *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable,
	ForEach: github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator,
	Lifecycle: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle,
	Provider: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider,
	Provisioners: *[]interface{},
	AzureEventGridTopicEndpoint: *string,
	AzureTenantId: *string,
	Enabled: interface{},
	Name: *string,
	Comment: *string,
	Id: *string,
	Timeouts: github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts,
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.dependsOn">DependsOn</a></code> | <code>*[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureEventGridTopicEndpoint">AzureEventGridTopicEndpoint</a></code> | <code>*string</code> | Specifies the endpoint of the Event Grid topic that Snowflake sends the notifications to. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureTenantId">AzureTenantId</a></code> | <code>*string</code> | Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the topic. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.enabled">Enabled</a></code> | <code>interface{}</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.name">Name</a></code> | <code>*string</code> | Specifies the identifier for the notification integration outbound azure event grid; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.comment">Comment</a></code> | <code>*string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.id">Id</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#id \| NotificationIntegrationOutboundAzureEventGrid#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a></code> | timeouts block. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.connection"></a>

```go
Connection interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.count"></a>

```go
Count interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.dependsOn"></a>

```go
DependsOn *[]ITerraformDependable
```

- *Type:* *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.forEach"></a>

```go
ForEach ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.lifecycle"></a>

```go
Lifecycle TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provider"></a>

```go
Provider TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provisioners"></a>

```go
Provisioners *[]interface{}
```

- *Type:* *[]interface{}

---

##### `AzureEventGridTopicEndpoint`<sup>Required</sup> <a name="AzureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureEventGridTopicEndpoint"></a>

```go
AzureEventGridTopicEndpoint *string
```

- *Type:* *string

Specifies the endpoint of the Event Grid topic that Snowflake sends the notifications to.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#azure_event_grid_topic_endpoint | NotificationIntegrationOutboundAzureEventGrid#azure_event_grid_topic_endpoint}

---

##### `AzureTenantId`<sup>Required</sup> <a name="AzureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureTenantId"></a>

```go
AzureTenantId *string
```

- *Type:* *string

Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the topic.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#azure_tenant_id | NotificationIntegrationOutboundAzureEventGrid#azure_tenant_id}

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.enabled"></a>

```go
Enabled interface{}
```

- *Type:* interface{}

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#enabled | NotificationIntegrationOutboundAzureEventGrid#enabled}

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.name"></a>

```go
Name *string
```

- *Type:* *string

Specifies the identifier for the notification integration outbound azure event grid;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#name | NotificationIntegrationOutboundAzureEventGrid#name}

---

##### `Comment`<sup>Optional</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.comment"></a>

```go
Comment *string
```

- *Type:* *string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#comment | NotificationIntegrationOutboundAzureEventGrid#comment}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.id"></a>

```go
Id *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#id | NotificationIntegrationOutboundAzureEventGrid#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `Timeouts`<sup>Optional</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.timeouts"></a>

```go
Timeouts NotificationIntegrationOutboundAzureEventGridTimeouts
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#timeouts | NotificationIntegrationOutboundAzureEventGrid#timeouts}

---

### NotificationIntegrationOutboundAzureEventGridDescribeOutput <a name="NotificationIntegrationOutboundAzureEventGridDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

&notificationintegrationoutboundazureeventgrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput {

}
```


### NotificationIntegrationOutboundAzureEventGridShowOutput <a name="NotificationIntegrationOutboundAzureEventGridShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

&notificationintegrationoutboundazureeventgrid.NotificationIntegrationOutboundAzureEventGridShowOutput {

}
```


### NotificationIntegrationOutboundAzureEventGridTimeouts <a name="NotificationIntegrationOutboundAzureEventGridTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

&notificationintegrationoutboundazureeventgrid.NotificationIntegrationOutboundAzureEventGridTimeouts {
	Create: *string,
	Delete: *string,
	Read: *string,
	Update: *string,
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.create">Create</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#create \| NotificationIntegrationOutboundAzureEventGrid#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.delete">Delete</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#delete \| NotificationIntegrationOutboundAzureEventGrid#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.read">Read</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#read \| NotificationIntegrationOutboundAzureEventGrid#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.update">Update</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#update \| NotificationIntegrationOutboundAzureEventGrid#update}. |

---

##### `Create`<sup>Optional</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.create"></a>

```go
Create *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#create | NotificationIntegrationOutboundAzureEventGrid#create}.

---

##### `Delete`<sup>Optional</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.delete"></a>

```go
Delete *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#delete | NotificationIntegrationOutboundAzureEventGrid#delete}.

---

##### `Read`<sup>Optional</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.read"></a>

```go
Read *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#read | NotificationIntegrationOutboundAzureEventGrid#read}.

---

##### `Update`<sup>Optional</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.update"></a>

```go
Update *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#update | NotificationIntegrationOutboundAzureEventGrid#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationOutboundAzureEventGridDescribeOutputList <a name="NotificationIntegrationOutboundAzureEventGridDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NewNotificationIntegrationOutboundAzureEventGridDescribeOutputList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) NotificationIntegrationOutboundAzureEventGridDescribeOutputList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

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

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.get"></a>

```go
func Get(index *f64) NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference <a name="NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NewNotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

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

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureConsentUrl">AzureConsentUrl</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureEventGridTopicEndpoint">AzureEventGridTopicEndpoint</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureMultiTenantAppName">AzureMultiTenantAppName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.enabled">Enabled</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.id">Id</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput">NotificationIntegrationOutboundAzureEventGridDescribeOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `AzureConsentUrl`<sup>Required</sup> <a name="AzureConsentUrl" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureConsentUrl"></a>

```go
func AzureConsentUrl() *string
```

- *Type:* *string

---

##### `AzureEventGridTopicEndpoint`<sup>Required</sup> <a name="AzureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureEventGridTopicEndpoint"></a>

```go
func AzureEventGridTopicEndpoint() *string
```

- *Type:* *string

---

##### `AzureMultiTenantAppName`<sup>Required</sup> <a name="AzureMultiTenantAppName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```go
func AzureMultiTenantAppName() *string
```

- *Type:* *string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.enabled"></a>

```go
func Enabled() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.notificationProvider"></a>

```go
func NotificationProvider() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.internalValue"></a>

```go
func InternalValue() NotificationIntegrationOutboundAzureEventGridDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput">NotificationIntegrationOutboundAzureEventGridDescribeOutput</a>

---


### NotificationIntegrationOutboundAzureEventGridShowOutputList <a name="NotificationIntegrationOutboundAzureEventGridShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NewNotificationIntegrationOutboundAzureEventGridShowOutputList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) NotificationIntegrationOutboundAzureEventGridShowOutputList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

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

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.get"></a>

```go
func Get(index *f64) NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference <a name="NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NewNotificationIntegrationOutboundAzureEventGridShowOutputOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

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

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.category">Category</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.enabled">Enabled</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.name">Name</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.type">Type</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput">NotificationIntegrationOutboundAzureEventGridShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `Category`<sup>Required</sup> <a name="Category" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.category"></a>

```go
func Category() *string
```

- *Type:* *string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.createdOn"></a>

```go
func CreatedOn() *string
```

- *Type:* *string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.enabled"></a>

```go
func Enabled() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.name"></a>

```go
func Name() *string
```

- *Type:* *string

---

##### `Type`<sup>Required</sup> <a name="Type" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.type"></a>

```go
func Type() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.internalValue"></a>

```go
func InternalValue() NotificationIntegrationOutboundAzureEventGridShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput">NotificationIntegrationOutboundAzureEventGridShowOutput</a>

---


### NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference <a name="NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundazureeventgrid"

notificationintegrationoutboundazureeventgrid.NewNotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string) NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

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

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `ResetCreate` <a name="ResetCreate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetCreate"></a>

```go
func ResetCreate()
```

##### `ResetDelete` <a name="ResetDelete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetDelete"></a>

```go
func ResetDelete()
```

##### `ResetRead` <a name="ResetRead" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetRead"></a>

```go
func ResetRead()
```

##### `ResetUpdate` <a name="ResetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetUpdate"></a>

```go
func ResetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.createInput">CreateInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.deleteInput">DeleteInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.readInput">ReadInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.updateInput">UpdateInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.create">Create</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.delete">Delete</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.read">Read</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.update">Update</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.internalValue">InternalValue</a></code> | <code>interface{}</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `CreateInput`<sup>Optional</sup> <a name="CreateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.createInput"></a>

```go
func CreateInput() *string
```

- *Type:* *string

---

##### `DeleteInput`<sup>Optional</sup> <a name="DeleteInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.deleteInput"></a>

```go
func DeleteInput() *string
```

- *Type:* *string

---

##### `ReadInput`<sup>Optional</sup> <a name="ReadInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.readInput"></a>

```go
func ReadInput() *string
```

- *Type:* *string

---

##### `UpdateInput`<sup>Optional</sup> <a name="UpdateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.updateInput"></a>

```go
func UpdateInput() *string
```

- *Type:* *string

---

##### `Create`<sup>Required</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.create"></a>

```go
func Create() *string
```

- *Type:* *string

---

##### `Delete`<sup>Required</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.delete"></a>

```go
func Delete() *string
```

- *Type:* *string

---

##### `Read`<sup>Required</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.read"></a>

```go
func Read() *string
```

- *Type:* *string

---

##### `Update`<sup>Required</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.update"></a>

```go
func Update() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.internalValue"></a>

```go
func InternalValue() interface{}
```

- *Type:* interface{}

---



