# `notificationIntegrationOutboundGcpPubsub` Submodule <a name="`notificationIntegrationOutboundGcpPubsub` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationOutboundGcpPubsub <a name="NotificationIntegrationOutboundGcpPubsub" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub"></a>

- *Implements:* github.com/aws/constructs-go/constructs/v10.IConstruct, github.com/aws/constructs-go/constructs/v10.IDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformResource, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub | snowflake_notification_integration_outbound_gcp_pubsub}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NewNotificationIntegrationOutboundGcpPubsub(scope Construct, id *string, config NotificationIntegrationOutboundGcpPubsubConfig) NotificationIntegrationOutboundGcpPubsub
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.scope">scope</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id">id</a></code> | <code>*string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig">NotificationIntegrationOutboundGcpPubsubConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* *string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Required</sup> <a name="config" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.Initializer.parameter.config"></a>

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

```go
func ToString() *string
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with"></a>

```go
func With(mixins ...IMixin) IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.with.parameter.mixins"></a>

- *Type:* ...github.com/aws/constructs-go/constructs/v10.IMixin

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride"></a>

```go
func AddOverride(path *string, value interface{})
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride.parameter.path"></a>

- *Type:* *string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addOverride.parameter.value"></a>

- *Type:* interface{}

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId"></a>

```go
func OverrideLogicalId(newLogicalId *string)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* *string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetOverrideLogicalId"></a>

```go
func ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toHclTerraform"></a>

```go
func ToHclTerraform() interface{}
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toMetadata"></a>

```go
func ToMetadata() interface{}
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.toTerraform"></a>

```go
func ToTerraform() interface{}
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn"></a>

```go
func AddDependsOn(dependency ITerraformDependable)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addDependsOn.parameter.dependency"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget"></a>

```go
func AddMoveTarget(moveTarget *string)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.addMoveTarget.parameter.moveTarget"></a>

- *Type:* *string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.hasResourceMove"></a>

```go
func HasResourceMove() interface{}
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom"></a>

```go
func ImportFrom(id *string, provider TerraformProvider)
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom.parameter.id"></a>

- *Type:* *string

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.importFrom.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn"></a>

```go
func InstanceFqn(key interface{}) *string
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.instanceFqn.parameter.key"></a>

- *Type:* interface{}

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId"></a>

```go
func MoveFromId(id *string)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveFromId.parameter.id"></a>

- *Type:* *string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo"></a>

```go
func MoveTo(moveTarget *string, index interface{})
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo.parameter.moveTarget"></a>

- *Type:* *string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveTo.parameter.index"></a>

- *Type:* interface{}

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId"></a>

```go
func MoveToId(id *string)
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.moveToId.parameter.id"></a>

- *Type:* *string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `PutTimeouts` <a name="PutTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts"></a>

```go
func PutTimeouts(value NotificationIntegrationOutboundGcpPubsubTimeouts)
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

---

##### `ResetComment` <a name="ResetComment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetComment"></a>

```go
func ResetComment()
```

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetId"></a>

```go
func ResetId()
```

##### `ResetTimeouts` <a name="ResetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.resetTimeouts"></a>

```go
func ResetTimeouts()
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

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NotificationIntegrationOutboundGcpPubsub_IsConstruct(x interface{}) *bool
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isConstruct.parameter.x"></a>

- *Type:* interface{}

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NotificationIntegrationOutboundGcpPubsub_IsTerraformElement(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformElement.parameter.x"></a>

- *Type:* interface{}

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NotificationIntegrationOutboundGcpPubsub_IsTerraformResource(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.isTerraformResource.parameter.x"></a>

- *Type:* interface{}

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NotificationIntegrationOutboundGcpPubsub_GenerateConfigForImport(scope Construct, importToId *string, importFromId *string, provider TerraformProvider) ImportableResource
```

Generates CDKTN code for importing a NotificationIntegrationOutboundGcpPubsub resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.importToId"></a>

- *Type:* *string

The construct id used in the generated config for the NotificationIntegrationOutboundGcpPubsub to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.importFromId"></a>

- *Type:* *string

The id of the existing NotificationIntegrationOutboundGcpPubsub that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.generateConfigForImport.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationOutboundGcpPubsub to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.node">Node</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.cdktfStack">CdktfStack</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>*map[string]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformResourceType">TerraformResourceType</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.dependsOn">DependsOn</a></code> | <code>*[]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.describeOutput">DescribeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList">NotificationIntegrationOutboundGcpPubsubDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fullyQualifiedName">FullyQualifiedName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.notificationProvider">NotificationProvider</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList">NotificationIntegrationOutboundGcpPubsubShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.commentInput">CommentInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabledInput">EnabledInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicNameInput">GcpPubsubTopicNameInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.idInput">IdInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.nameInput">NameInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeoutsInput">TimeoutsInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabled">Enabled</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicName">GcpPubsubTopicName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.id">Id</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.name">Name</a></code> | <code>*string</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.node"></a>

```go
func Node() Node
```

- *Type:* github.com/aws/constructs-go/constructs/v10.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.cdktfStack"></a>

```go
func CdktfStack() TerraformStack
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.friendlyUniqueId"></a>

```go
func FriendlyUniqueId() *string
```

- *Type:* *string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformMetaArguments"></a>

```go
func TerraformMetaArguments() *map[string]interface{}
```

- *Type:* *map[string]interface{}

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformResourceType"></a>

```go
func TerraformResourceType() *string
```

- *Type:* *string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.terraformGeneratorMetadata"></a>

```go
func TerraformGeneratorMetadata() TerraformProviderGeneratorMetadata
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.connection"></a>

```go
func Connection() interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.count"></a>

```go
func Count() interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.dependsOn"></a>

```go
func DependsOn() *[]*string
```

- *Type:* *[]*string

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.forEach"></a>

```go
func ForEach() ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.lifecycle"></a>

```go
func Lifecycle() TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provider"></a>

```go
func Provider() TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.provisioners"></a>

```go
func Provisioners() *[]interface{}
```

- *Type:* *[]interface{}

---

##### `DescribeOutput`<sup>Required</sup> <a name="DescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.describeOutput"></a>

```go
func DescribeOutput() NotificationIntegrationOutboundGcpPubsubDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList">NotificationIntegrationOutboundGcpPubsubDescribeOutputList</a>

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `FullyQualifiedName`<sup>Required</sup> <a name="FullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.fullyQualifiedName"></a>

```go
func FullyQualifiedName() *string
```

- *Type:* *string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.notificationProvider"></a>

```go
func NotificationProvider() *string
```

- *Type:* *string

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.showOutput"></a>

```go
func ShowOutput() NotificationIntegrationOutboundGcpPubsubShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList">NotificationIntegrationOutboundGcpPubsubShowOutputList</a>

---

##### `Timeouts`<sup>Required</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeouts"></a>

```go
func Timeouts() NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference</a>

---

##### `CommentInput`<sup>Optional</sup> <a name="CommentInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.commentInput"></a>

```go
func CommentInput() *string
```

- *Type:* *string

---

##### `EnabledInput`<sup>Optional</sup> <a name="EnabledInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabledInput"></a>

```go
func EnabledInput() interface{}
```

- *Type:* interface{}

---

##### `GcpPubsubTopicNameInput`<sup>Optional</sup> <a name="GcpPubsubTopicNameInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicNameInput"></a>

```go
func GcpPubsubTopicNameInput() *string
```

- *Type:* *string

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.idInput"></a>

```go
func IdInput() *string
```

- *Type:* *string

---

##### `NameInput`<sup>Optional</sup> <a name="NameInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.nameInput"></a>

```go
func NameInput() *string
```

- *Type:* *string

---

##### `TimeoutsInput`<sup>Optional</sup> <a name="TimeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.timeoutsInput"></a>

```go
func TimeoutsInput() interface{}
```

- *Type:* interface{}

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.enabled"></a>

```go
func Enabled() interface{}
```

- *Type:* interface{}

---

##### `GcpPubsubTopicName`<sup>Required</sup> <a name="GcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.gcpPubsubTopicName"></a>

```go
func GcpPubsubTopicName() *string
```

- *Type:* *string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.name"></a>

```go
func Name() *string
```

- *Type:* *string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.tfResourceType">TfResourceType</a></code> | <code>*string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsub.property.tfResourceType"></a>

```go
func TfResourceType() *string
```

- *Type:* *string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationOutboundGcpPubsubConfig <a name="NotificationIntegrationOutboundGcpPubsubConfig" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

&notificationintegrationoutboundgcppubsub.NotificationIntegrationOutboundGcpPubsubConfig {
	Connection: interface{},
	Count: interface{},
	DependsOn: *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable,
	ForEach: github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator,
	Lifecycle: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle,
	Provider: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider,
	Provisioners: *[]interface{},
	Enabled: interface{},
	GcpPubsubTopicName: *string,
	Name: *string,
	Comment: *string,
	Id: *string,
	Timeouts: github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts,
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.dependsOn">DependsOn</a></code> | <code>*[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.enabled">Enabled</a></code> | <code>interface{}</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.gcpPubsubTopicName">GcpPubsubTopicName</a></code> | <code>*string</code> | Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.name">Name</a></code> | <code>*string</code> | Specifies the identifier for the notification integration outbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.comment">Comment</a></code> | <code>*string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.id">Id</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id \| NotificationIntegrationOutboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.connection"></a>

```go
Connection interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.count"></a>

```go
Count interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.dependsOn"></a>

```go
DependsOn *[]ITerraformDependable
```

- *Type:* *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.forEach"></a>

```go
ForEach ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.lifecycle"></a>

```go
Lifecycle TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provider"></a>

```go
Provider TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.provisioners"></a>

```go
Provisioners *[]interface{}
```

- *Type:* *[]interface{}

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.enabled"></a>

```go
Enabled interface{}
```

- *Type:* interface{}

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#enabled | NotificationIntegrationOutboundGcpPubsub#enabled}

---

##### `GcpPubsubTopicName`<sup>Required</sup> <a name="GcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.gcpPubsubTopicName"></a>

```go
GcpPubsubTopicName *string
```

- *Type:* *string

Specifies the ID of the Pub/Sub topic that Snowflake sends the notifications to.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#gcp_pubsub_topic_name | NotificationIntegrationOutboundGcpPubsub#gcp_pubsub_topic_name}

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.name"></a>

```go
Name *string
```

- *Type:* *string

Specifies the identifier for the notification integration outbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#name | NotificationIntegrationOutboundGcpPubsub#name}

---

##### `Comment`<sup>Optional</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.comment"></a>

```go
Comment *string
```

- *Type:* *string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#comment | NotificationIntegrationOutboundGcpPubsub#comment}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.id"></a>

```go
Id *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#id | NotificationIntegrationOutboundGcpPubsub#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `Timeouts`<sup>Optional</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubConfig.property.timeouts"></a>

```go
Timeouts NotificationIntegrationOutboundGcpPubsubTimeouts
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts">NotificationIntegrationOutboundGcpPubsubTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#timeouts | NotificationIntegrationOutboundGcpPubsub#timeouts}

---

### NotificationIntegrationOutboundGcpPubsubDescribeOutput <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

&notificationintegrationoutboundgcppubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput {

}
```


### NotificationIntegrationOutboundGcpPubsubShowOutput <a name="NotificationIntegrationOutboundGcpPubsubShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

&notificationintegrationoutboundgcppubsub.NotificationIntegrationOutboundGcpPubsubShowOutput {

}
```


### NotificationIntegrationOutboundGcpPubsubTimeouts <a name="NotificationIntegrationOutboundGcpPubsubTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

&notificationintegrationoutboundgcppubsub.NotificationIntegrationOutboundGcpPubsubTimeouts {
	Create: *string,
	Delete: *string,
	Read: *string,
	Update: *string,
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.create">Create</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#create \| NotificationIntegrationOutboundGcpPubsub#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.delete">Delete</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#delete \| NotificationIntegrationOutboundGcpPubsub#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.read">Read</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#read \| NotificationIntegrationOutboundGcpPubsub#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.update">Update</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#update \| NotificationIntegrationOutboundGcpPubsub#update}. |

---

##### `Create`<sup>Optional</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.create"></a>

```go
Create *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#create | NotificationIntegrationOutboundGcpPubsub#create}.

---

##### `Delete`<sup>Optional</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.delete"></a>

```go
Delete *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#delete | NotificationIntegrationOutboundGcpPubsub#delete}.

---

##### `Read`<sup>Optional</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.read"></a>

```go
Read *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#read | NotificationIntegrationOutboundGcpPubsub#read}.

---

##### `Update`<sup>Optional</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeouts.property.update"></a>

```go
Update *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_gcp_pubsub#update | NotificationIntegrationOutboundGcpPubsub#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationOutboundGcpPubsubDescribeOutputList <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NewNotificationIntegrationOutboundGcpPubsubDescribeOutputList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) NotificationIntegrationOutboundGcpPubsubDescribeOutputList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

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

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get"></a>

```go
func Get(index *f64) NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference <a name="NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NewNotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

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

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.enabled">Enabled</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount">GcpPubsubServiceAccount</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubTopicName">GcpPubsubTopicName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.id">Id</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput">NotificationIntegrationOutboundGcpPubsubDescribeOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.enabled"></a>

```go
func Enabled() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `GcpPubsubServiceAccount`<sup>Required</sup> <a name="GcpPubsubServiceAccount" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```go
func GcpPubsubServiceAccount() *string
```

- *Type:* *string

---

##### `GcpPubsubTopicName`<sup>Required</sup> <a name="GcpPubsubTopicName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubTopicName"></a>

```go
func GcpPubsubTopicName() *string
```

- *Type:* *string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider"></a>

```go
func NotificationProvider() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutputOutputReference.property.internalValue"></a>

```go
func InternalValue() NotificationIntegrationOutboundGcpPubsubDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubDescribeOutput">NotificationIntegrationOutboundGcpPubsubDescribeOutput</a>

---


### NotificationIntegrationOutboundGcpPubsubShowOutputList <a name="NotificationIntegrationOutboundGcpPubsubShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NewNotificationIntegrationOutboundGcpPubsubShowOutputList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) NotificationIntegrationOutboundGcpPubsubShowOutputList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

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

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get"></a>

```go
func Get(index *f64) NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference <a name="NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NewNotificationIntegrationOutboundGcpPubsubShowOutputOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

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

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.category">Category</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.enabled">Enabled</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.name">Name</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.type">Type</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput">NotificationIntegrationOutboundGcpPubsubShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `Category`<sup>Required</sup> <a name="Category" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.category"></a>

```go
func Category() *string
```

- *Type:* *string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.createdOn"></a>

```go
func CreatedOn() *string
```

- *Type:* *string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.enabled"></a>

```go
func Enabled() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.name"></a>

```go
func Name() *string
```

- *Type:* *string

---

##### `Type`<sup>Required</sup> <a name="Type" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.type"></a>

```go
func Type() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutputOutputReference.property.internalValue"></a>

```go
func InternalValue() NotificationIntegrationOutboundGcpPubsubShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubShowOutput">NotificationIntegrationOutboundGcpPubsubShowOutput</a>

---


### NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference <a name="NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationoutboundgcppubsub"

notificationintegrationoutboundgcppubsub.NewNotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string) NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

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

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `ResetCreate` <a name="ResetCreate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetCreate"></a>

```go
func ResetCreate()
```

##### `ResetDelete` <a name="ResetDelete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetDelete"></a>

```go
func ResetDelete()
```

##### `ResetRead` <a name="ResetRead" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetRead"></a>

```go
func ResetRead()
```

##### `ResetUpdate` <a name="ResetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.resetUpdate"></a>

```go
func ResetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.createInput">CreateInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.deleteInput">DeleteInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.readInput">ReadInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.updateInput">UpdateInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.create">Create</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.delete">Delete</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.read">Read</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.update">Update</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.internalValue">InternalValue</a></code> | <code>interface{}</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `CreateInput`<sup>Optional</sup> <a name="CreateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.createInput"></a>

```go
func CreateInput() *string
```

- *Type:* *string

---

##### `DeleteInput`<sup>Optional</sup> <a name="DeleteInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.deleteInput"></a>

```go
func DeleteInput() *string
```

- *Type:* *string

---

##### `ReadInput`<sup>Optional</sup> <a name="ReadInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.readInput"></a>

```go
func ReadInput() *string
```

- *Type:* *string

---

##### `UpdateInput`<sup>Optional</sup> <a name="UpdateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.updateInput"></a>

```go
func UpdateInput() *string
```

- *Type:* *string

---

##### `Create`<sup>Required</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.create"></a>

```go
func Create() *string
```

- *Type:* *string

---

##### `Delete`<sup>Required</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.delete"></a>

```go
func Delete() *string
```

- *Type:* *string

---

##### `Read`<sup>Required</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.read"></a>

```go
func Read() *string
```

- *Type:* *string

---

##### `Update`<sup>Required</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.update"></a>

```go
func Update() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundGcpPubsub.NotificationIntegrationOutboundGcpPubsubTimeoutsOutputReference.property.internalValue"></a>

```go
func InternalValue() interface{}
```

- *Type:* interface{}

---



