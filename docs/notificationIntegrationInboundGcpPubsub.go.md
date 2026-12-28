# `notificationIntegrationInboundGcpPubsub` Submodule <a name="`notificationIntegrationInboundGcpPubsub` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationInboundGcpPubsub <a name="NotificationIntegrationInboundGcpPubsub" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub"></a>

- *Implements:* github.com/aws/constructs-go/constructs/v10.IConstruct, github.com/aws/constructs-go/constructs/v10.IDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformResource, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub | snowflake_notification_integration_inbound_gcp_pubsub}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NewNotificationIntegrationInboundGcpPubsub(scope Construct, id *string, config NotificationIntegrationInboundGcpPubsubConfig) NotificationIntegrationInboundGcpPubsub
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.scope">scope</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.id">id</a></code> | <code>*string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig">NotificationIntegrationInboundGcpPubsubConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.id"></a>

- *Type:* *string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Required</sup> <a name="config" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.Initializer.parameter.config"></a>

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

```go
func ToString() *string
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.with"></a>

```go
func With(mixins ...IMixin) IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.with.parameter.mixins"></a>

- *Type:* ...github.com/aws/constructs-go/constructs/v10.IMixin

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride"></a>

```go
func AddOverride(path *string, value interface{})
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride.parameter.path"></a>

- *Type:* *string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addOverride.parameter.value"></a>

- *Type:* interface{}

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.overrideLogicalId"></a>

```go
func OverrideLogicalId(newLogicalId *string)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* *string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetOverrideLogicalId"></a>

```go
func ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toHclTerraform"></a>

```go
func ToHclTerraform() interface{}
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toMetadata"></a>

```go
func ToMetadata() interface{}
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.toTerraform"></a>

```go
func ToTerraform() interface{}
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addDependsOn"></a>

```go
func AddDependsOn(dependency ITerraformDependable)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addDependsOn.parameter.dependency"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addMoveTarget"></a>

```go
func AddMoveTarget(moveTarget *string)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.addMoveTarget.parameter.moveTarget"></a>

- *Type:* *string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.hasResourceMove"></a>

```go
func HasResourceMove() interface{}
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom"></a>

```go
func ImportFrom(id *string, provider TerraformProvider)
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom.parameter.id"></a>

- *Type:* *string

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.importFrom.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.instanceFqn"></a>

```go
func InstanceFqn(key interface{}) *string
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.instanceFqn.parameter.key"></a>

- *Type:* interface{}

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveFromId"></a>

```go
func MoveFromId(id *string)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveFromId.parameter.id"></a>

- *Type:* *string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo"></a>

```go
func MoveTo(moveTarget *string, index interface{})
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo.parameter.moveTarget"></a>

- *Type:* *string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveTo.parameter.index"></a>

- *Type:* interface{}

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveToId"></a>

```go
func MoveToId(id *string)
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.moveToId.parameter.id"></a>

- *Type:* *string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `PutTimeouts` <a name="PutTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts"></a>

```go
func PutTimeouts(value NotificationIntegrationInboundGcpPubsubTimeouts)
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

---

##### `ResetComment` <a name="ResetComment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetComment"></a>

```go
func ResetComment()
```

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetId"></a>

```go
func ResetId()
```

##### `ResetTimeouts` <a name="ResetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.resetTimeouts"></a>

```go
func ResetTimeouts()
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

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NotificationIntegrationInboundGcpPubsub_IsConstruct(x interface{}) *bool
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isConstruct.parameter.x"></a>

- *Type:* interface{}

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformElement"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NotificationIntegrationInboundGcpPubsub_IsTerraformElement(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformElement.parameter.x"></a>

- *Type:* interface{}

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformResource"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NotificationIntegrationInboundGcpPubsub_IsTerraformResource(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.isTerraformResource.parameter.x"></a>

- *Type:* interface{}

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NotificationIntegrationInboundGcpPubsub_GenerateConfigForImport(scope Construct, importToId *string, importFromId *string, provider TerraformProvider) ImportableResource
```

Generates CDKTN code for importing a NotificationIntegrationInboundGcpPubsub resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.importToId"></a>

- *Type:* *string

The construct id used in the generated config for the NotificationIntegrationInboundGcpPubsub to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.importFromId"></a>

- *Type:* *string

The id of the existing NotificationIntegrationInboundGcpPubsub that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.generateConfigForImport.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationInboundGcpPubsub to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.node">Node</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.cdktfStack">CdktfStack</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>*map[string]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformResourceType">TerraformResourceType</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.dependsOn">DependsOn</a></code> | <code>*[]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.describeOutput">DescribeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList">NotificationIntegrationInboundGcpPubsubDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fullyQualifiedName">FullyQualifiedName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.notificationProvider">NotificationProvider</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList">NotificationIntegrationInboundGcpPubsubShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.commentInput">CommentInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabledInput">EnabledInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionNameInput">GcpPubsubSubscriptionNameInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.idInput">IdInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.nameInput">NameInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeoutsInput">TimeoutsInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabled">Enabled</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.id">Id</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.name">Name</a></code> | <code>*string</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.node"></a>

```go
func Node() Node
```

- *Type:* github.com/aws/constructs-go/constructs/v10.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.cdktfStack"></a>

```go
func CdktfStack() TerraformStack
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.friendlyUniqueId"></a>

```go
func FriendlyUniqueId() *string
```

- *Type:* *string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformMetaArguments"></a>

```go
func TerraformMetaArguments() *map[string]interface{}
```

- *Type:* *map[string]interface{}

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformResourceType"></a>

```go
func TerraformResourceType() *string
```

- *Type:* *string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.terraformGeneratorMetadata"></a>

```go
func TerraformGeneratorMetadata() TerraformProviderGeneratorMetadata
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.connection"></a>

```go
func Connection() interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.count"></a>

```go
func Count() interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.dependsOn"></a>

```go
func DependsOn() *[]*string
```

- *Type:* *[]*string

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.forEach"></a>

```go
func ForEach() ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.lifecycle"></a>

```go
func Lifecycle() TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provider"></a>

```go
func Provider() TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.provisioners"></a>

```go
func Provisioners() *[]interface{}
```

- *Type:* *[]interface{}

---

##### `DescribeOutput`<sup>Required</sup> <a name="DescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.describeOutput"></a>

```go
func DescribeOutput() NotificationIntegrationInboundGcpPubsubDescribeOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList">NotificationIntegrationInboundGcpPubsubDescribeOutputList</a>

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `FullyQualifiedName`<sup>Required</sup> <a name="FullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.fullyQualifiedName"></a>

```go
func FullyQualifiedName() *string
```

- *Type:* *string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.notificationProvider"></a>

```go
func NotificationProvider() *string
```

- *Type:* *string

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.showOutput"></a>

```go
func ShowOutput() NotificationIntegrationInboundGcpPubsubShowOutputList
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList">NotificationIntegrationInboundGcpPubsubShowOutputList</a>

---

##### `Timeouts`<sup>Required</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeouts"></a>

```go
func Timeouts() NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference">NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference</a>

---

##### `CommentInput`<sup>Optional</sup> <a name="CommentInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.commentInput"></a>

```go
func CommentInput() *string
```

- *Type:* *string

---

##### `EnabledInput`<sup>Optional</sup> <a name="EnabledInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabledInput"></a>

```go
func EnabledInput() interface{}
```

- *Type:* interface{}

---

##### `GcpPubsubSubscriptionNameInput`<sup>Optional</sup> <a name="GcpPubsubSubscriptionNameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionNameInput"></a>

```go
func GcpPubsubSubscriptionNameInput() *string
```

- *Type:* *string

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.idInput"></a>

```go
func IdInput() *string
```

- *Type:* *string

---

##### `NameInput`<sup>Optional</sup> <a name="NameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.nameInput"></a>

```go
func NameInput() *string
```

- *Type:* *string

---

##### `TimeoutsInput`<sup>Optional</sup> <a name="TimeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.timeoutsInput"></a>

```go
func TimeoutsInput() interface{}
```

- *Type:* interface{}

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.enabled"></a>

```go
func Enabled() interface{}
```

- *Type:* interface{}

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.gcpPubsubSubscriptionName"></a>

```go
func GcpPubsubSubscriptionName() *string
```

- *Type:* *string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.name"></a>

```go
func Name() *string
```

- *Type:* *string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.tfResourceType">TfResourceType</a></code> | <code>*string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsub.property.tfResourceType"></a>

```go
func TfResourceType() *string
```

- *Type:* *string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationInboundGcpPubsubConfig <a name="NotificationIntegrationInboundGcpPubsubConfig" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

&notificationintegrationinboundgcppubsub.NotificationIntegrationInboundGcpPubsubConfig {
	Connection: interface{},
	Count: interface{},
	DependsOn: *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable,
	ForEach: github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator,
	Lifecycle: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle,
	Provider: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider,
	Provisioners: *[]interface{},
	Enabled: interface{},
	GcpPubsubSubscriptionName: *string,
	Name: *string,
	Comment: *string,
	Id: *string,
	Timeouts: github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts,
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.dependsOn">DependsOn</a></code> | <code>*[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.enabled">Enabled</a></code> | <code>interface{}</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>*string</code> | Specifies the ID of the Pub/Sub topic subscription that Snowflake reads the event messages from. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.name">Name</a></code> | <code>*string</code> | Specifies the identifier for the notification integration inbound gcp pubsub; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.comment">Comment</a></code> | <code>*string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.id">Id</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#id \| NotificationIntegrationInboundGcpPubsub#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a></code> | timeouts block. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.connection"></a>

```go
Connection interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.count"></a>

```go
Count interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.dependsOn"></a>

```go
DependsOn *[]ITerraformDependable
```

- *Type:* *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.forEach"></a>

```go
ForEach ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.lifecycle"></a>

```go
Lifecycle TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provider"></a>

```go
Provider TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.provisioners"></a>

```go
Provisioners *[]interface{}
```

- *Type:* *[]interface{}

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.enabled"></a>

```go
Enabled interface{}
```

- *Type:* interface{}

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#enabled | NotificationIntegrationInboundGcpPubsub#enabled}

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.gcpPubsubSubscriptionName"></a>

```go
GcpPubsubSubscriptionName *string
```

- *Type:* *string

Specifies the ID of the Pub/Sub topic subscription that Snowflake reads the event messages from.

One integration supports one subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#gcp_pubsub_subscription_name | NotificationIntegrationInboundGcpPubsub#gcp_pubsub_subscription_name}

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.name"></a>

```go
Name *string
```

- *Type:* *string

Specifies the identifier for the notification integration inbound gcp pubsub;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#name | NotificationIntegrationInboundGcpPubsub#name}

---

##### `Comment`<sup>Optional</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.comment"></a>

```go
Comment *string
```

- *Type:* *string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#comment | NotificationIntegrationInboundGcpPubsub#comment}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.id"></a>

```go
Id *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#id | NotificationIntegrationInboundGcpPubsub#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `Timeouts`<sup>Optional</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubConfig.property.timeouts"></a>

```go
Timeouts NotificationIntegrationInboundGcpPubsubTimeouts
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts">NotificationIntegrationInboundGcpPubsubTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#timeouts | NotificationIntegrationInboundGcpPubsub#timeouts}

---

### NotificationIntegrationInboundGcpPubsubDescribeOutput <a name="NotificationIntegrationInboundGcpPubsubDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

&notificationintegrationinboundgcppubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput {

}
```


### NotificationIntegrationInboundGcpPubsubShowOutput <a name="NotificationIntegrationInboundGcpPubsubShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

&notificationintegrationinboundgcppubsub.NotificationIntegrationInboundGcpPubsubShowOutput {

}
```


### NotificationIntegrationInboundGcpPubsubTimeouts <a name="NotificationIntegrationInboundGcpPubsubTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

&notificationintegrationinboundgcppubsub.NotificationIntegrationInboundGcpPubsubTimeouts {
	Create: *string,
	Delete: *string,
	Read: *string,
	Update: *string,
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.create">Create</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#create \| NotificationIntegrationInboundGcpPubsub#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.delete">Delete</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#delete \| NotificationIntegrationInboundGcpPubsub#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.read">Read</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#read \| NotificationIntegrationInboundGcpPubsub#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.update">Update</a></code> | <code>*string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#update \| NotificationIntegrationInboundGcpPubsub#update}. |

---

##### `Create`<sup>Optional</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.create"></a>

```go
Create *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#create | NotificationIntegrationInboundGcpPubsub#create}.

---

##### `Delete`<sup>Optional</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.delete"></a>

```go
Delete *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#delete | NotificationIntegrationInboundGcpPubsub#delete}.

---

##### `Read`<sup>Optional</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.read"></a>

```go
Read *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#read | NotificationIntegrationInboundGcpPubsub#read}.

---

##### `Update`<sup>Optional</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeouts.property.update"></a>

```go
Update *string
```

- *Type:* *string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_gcp_pubsub#update | NotificationIntegrationInboundGcpPubsub#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationInboundGcpPubsubDescribeOutputList <a name="NotificationIntegrationInboundGcpPubsubDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NewNotificationIntegrationInboundGcpPubsubDescribeOutputList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) NotificationIntegrationInboundGcpPubsubDescribeOutputList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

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

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.get"></a>

```go
func Get(index *f64) NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference <a name="NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NewNotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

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

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.enabled">Enabled</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount">GcpPubsubServiceAccount</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubSubscriptionName">GcpPubsubSubscriptionName</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.id">Id</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider">NotificationProvider</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput">NotificationIntegrationInboundGcpPubsubDescribeOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.enabled"></a>

```go
func Enabled() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `GcpPubsubServiceAccount`<sup>Required</sup> <a name="GcpPubsubServiceAccount" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```go
func GcpPubsubServiceAccount() *string
```

- *Type:* *string

---

##### `GcpPubsubSubscriptionName`<sup>Required</sup> <a name="GcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.gcpPubsubSubscriptionName"></a>

```go
func GcpPubsubSubscriptionName() *string
```

- *Type:* *string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

##### `NotificationProvider`<sup>Required</sup> <a name="NotificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.notificationProvider"></a>

```go
func NotificationProvider() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutputOutputReference.property.internalValue"></a>

```go
func InternalValue() NotificationIntegrationInboundGcpPubsubDescribeOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubDescribeOutput">NotificationIntegrationInboundGcpPubsubDescribeOutput</a>

---


### NotificationIntegrationInboundGcpPubsubShowOutputList <a name="NotificationIntegrationInboundGcpPubsubShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NewNotificationIntegrationInboundGcpPubsubShowOutputList(terraformResource IInterpolatingParent, terraformAttribute *string, wrapsSet *bool) NotificationIntegrationInboundGcpPubsubShowOutputList
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* *bool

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

```go
func AllWithMapKey(mapKeyAttributeName *string) DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* *string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.computeFqn"></a>

```go
func ComputeFqn() *string
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.get"></a>

```go
func Get(index *f64) NotificationIntegrationInboundGcpPubsubShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.get.parameter.index"></a>

- *Type:* *f64

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputList.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---


### NotificationIntegrationInboundGcpPubsubShowOutputOutputReference <a name="NotificationIntegrationInboundGcpPubsubShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NewNotificationIntegrationInboundGcpPubsubShowOutputOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string, complexObjectIndex *f64, complexObjectIsFromSet *bool) NotificationIntegrationInboundGcpPubsubShowOutputOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>*f64</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>*bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* *f64

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* *bool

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

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.category">Category</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.comment">Comment</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.direction">Direction</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.enabled">Enabled</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.name">Name</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.type">Type</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput">NotificationIntegrationInboundGcpPubsubShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `Category`<sup>Required</sup> <a name="Category" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.category"></a>

```go
func Category() *string
```

- *Type:* *string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.comment"></a>

```go
func Comment() *string
```

- *Type:* *string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.createdOn"></a>

```go
func CreatedOn() *string
```

- *Type:* *string

---

##### `Direction`<sup>Required</sup> <a name="Direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.direction"></a>

```go
func Direction() *string
```

- *Type:* *string

---

##### `Enabled`<sup>Required</sup> <a name="Enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.enabled"></a>

```go
func Enabled() IResolvable
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.name"></a>

```go
func Name() *string
```

- *Type:* *string

---

##### `Type`<sup>Required</sup> <a name="Type" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.type"></a>

```go
func Type() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutputOutputReference.property.internalValue"></a>

```go
func InternalValue() NotificationIntegrationInboundGcpPubsubShowOutput
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubShowOutput">NotificationIntegrationInboundGcpPubsubShowOutput</a>

---


### NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference <a name="NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference"></a>

- *Implements:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent, github.com/open-constructs/cdk-terrain-go/cdktn.IResolvable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-snowflake-go/snowflake/v19/notificationintegrationinboundgcppubsub"

notificationintegrationinboundgcppubsub.NewNotificationIntegrationInboundGcpPubsubTimeoutsOutputReference(terraformResource IInterpolatingParent, terraformAttribute *string) NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>*string</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* *string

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

```go
func ComputeFqn() *string
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(property *string) IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* *string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resolve"></a>

```go
func Resolve(_context IResolveContext) interface{}
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.toString"></a>

```go
func ToString() *string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `ResetCreate` <a name="ResetCreate" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetCreate"></a>

```go
func ResetCreate()
```

##### `ResetDelete` <a name="ResetDelete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetDelete"></a>

```go
func ResetDelete()
```

##### `ResetRead` <a name="ResetRead" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetRead"></a>

```go
func ResetRead()
```

##### `ResetUpdate` <a name="ResetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.resetUpdate"></a>

```go
func ResetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.creationStack">CreationStack</a></code> | <code>*[]*string</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.createInput">CreateInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.deleteInput">DeleteInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.readInput">ReadInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.updateInput">UpdateInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.create">Create</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.delete">Delete</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.read">Read</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.update">Update</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.internalValue">InternalValue</a></code> | <code>interface{}</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.creationStack"></a>

```go
func CreationStack() *[]*string
```

- *Type:* *[]*string

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `CreateInput`<sup>Optional</sup> <a name="CreateInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.createInput"></a>

```go
func CreateInput() *string
```

- *Type:* *string

---

##### `DeleteInput`<sup>Optional</sup> <a name="DeleteInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.deleteInput"></a>

```go
func DeleteInput() *string
```

- *Type:* *string

---

##### `ReadInput`<sup>Optional</sup> <a name="ReadInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.readInput"></a>

```go
func ReadInput() *string
```

- *Type:* *string

---

##### `UpdateInput`<sup>Optional</sup> <a name="UpdateInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.updateInput"></a>

```go
func UpdateInput() *string
```

- *Type:* *string

---

##### `Create`<sup>Required</sup> <a name="Create" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.create"></a>

```go
func Create() *string
```

- *Type:* *string

---

##### `Delete`<sup>Required</sup> <a name="Delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.delete"></a>

```go
func Delete() *string
```

- *Type:* *string

---

##### `Read`<sup>Required</sup> <a name="Read" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.read"></a>

```go
func Read() *string
```

- *Type:* *string

---

##### `Update`<sup>Required</sup> <a name="Update" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.update"></a>

```go
func Update() *string
```

- *Type:* *string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundGcpPubsub.NotificationIntegrationInboundGcpPubsubTimeoutsOutputReference.property.internalValue"></a>

```go
func InternalValue() interface{}
```

- *Type:* interface{}

---



