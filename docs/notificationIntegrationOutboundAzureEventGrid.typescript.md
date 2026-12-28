# `notificationIntegrationOutboundAzureEventGrid` Submodule <a name="`notificationIntegrationOutboundAzureEventGrid` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationOutboundAzureEventGrid <a name="NotificationIntegrationOutboundAzureEventGrid" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid | snowflake_notification_integration_outbound_azure_event_grid}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

new notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid(scope: Construct, id: string, config: NotificationIntegrationOutboundAzureEventGridConfig)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.id">id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig">NotificationIntegrationOutboundAzureEventGridConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Required</sup> <a name="config" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig">NotificationIntegrationOutboundAzureEventGridConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toHclTerraform">toHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addDependsOn">addDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addMoveTarget">addMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.hasResourceMove">hasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom">importFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.instanceFqn">instanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveFromId">moveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo">moveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveToId">moveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.putTimeouts">putTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetComment">resetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetId">resetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetTimeouts">resetTimeouts</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toString"></a>

```typescript
public toString(): string
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.with"></a>

```typescript
public with(mixins: ...IMixin[]): IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.with.parameter.mixins"></a>

- *Type:* ...constructs.IMixin[]

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride"></a>

```typescript
public addOverride(path: string, value: any): void
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride.parameter.path"></a>

- *Type:* string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addOverride.parameter.value"></a>

- *Type:* any

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.overrideLogicalId"></a>

```typescript
public overrideLogicalId(newLogicalId: string): void
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetOverrideLogicalId"></a>

```typescript
public resetOverrideLogicalId(): void
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toHclTerraform"></a>

```typescript
public toHclTerraform(): any
```

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toMetadata"></a>

```typescript
public toMetadata(): any
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.toTerraform"></a>

```typescript
public toTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addDependsOn"></a>

```typescript
public addDependsOn(dependency: ITerraformDependable): void
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `addMoveTarget` <a name="addMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addMoveTarget"></a>

```typescript
public addMoveTarget(moveTarget: string): void
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `hasResourceMove` <a name="hasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.hasResourceMove"></a>

```typescript
public hasResourceMove(): TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `importFrom` <a name="importFrom" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom"></a>

```typescript
public importFrom(id: string, provider?: TerraformProvider): void
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom.parameter.id"></a>

- *Type:* string

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.instanceFqn"></a>

```typescript
public instanceFqn(key: string | number): string
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.instanceFqn.parameter.key"></a>

- *Type:* string | number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `moveFromId` <a name="moveFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveFromId"></a>

```typescript
public moveFromId(id: string): void
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `moveTo` <a name="moveTo" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo"></a>

```typescript
public moveTo(moveTarget: string, index?: string | number): void
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveTo.parameter.index"></a>

- *Type:* string | number

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `moveToId` <a name="moveToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveToId"></a>

```typescript
public moveToId(id: string): void
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `putTimeouts` <a name="putTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.putTimeouts"></a>

```typescript
public putTimeouts(value: NotificationIntegrationOutboundAzureEventGridTimeouts): void
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

---

##### `resetComment` <a name="resetComment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetComment"></a>

```typescript
public resetComment(): void
```

##### `resetId` <a name="resetId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetId"></a>

```typescript
public resetId(): void
```

##### `resetTimeouts` <a name="resetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.resetTimeouts"></a>

```typescript
public resetTimeouts(): void
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformResource">isTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a NotificationIntegrationOutboundAzureEventGrid resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isConstruct"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isConstruct(x: any)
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

- *Type:* any

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformElement"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformElement(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformElement.parameter.x"></a>

- *Type:* any

---

##### `isTerraformResource` <a name="isTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformResource"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformResource(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.isTerraformResource.parameter.x"></a>

- *Type:* any

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport(scope: Construct, importToId: string, importFromId: string, provider?: TerraformProvider)
```

Generates CDKTN code for importing a NotificationIntegrationOutboundAzureEventGrid resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the NotificationIntegrationOutboundAzureEventGrid to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing NotificationIntegrationOutboundAzureEventGrid that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationOutboundAzureEventGrid to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.cdktfStack">cdktfStack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>{[ key: string ]: any}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformResourceType">terraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.dependsOn">dependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.describeOutput">describeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList">NotificationIntegrationOutboundAzureEventGridDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fullyQualifiedName">fullyQualifiedName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.notificationProvider">notificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.showOutput">showOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList">NotificationIntegrationOutboundAzureEventGridShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference">NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpointInput">azureEventGridTopicEndpointInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantIdInput">azureTenantIdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.commentInput">commentInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabledInput">enabledInput</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.idInput">idInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.nameInput">nameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeoutsInput">timeoutsInput</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpoint">azureEventGridTopicEndpoint</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantId">azureTenantId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabled">enabled</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.id">id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.name">name</a></code> | <code>string</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.node"></a>

```typescript
public readonly node: Node;
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.cdktfStack"></a>

```typescript
public readonly cdktfStack: TerraformStack;
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.friendlyUniqueId"></a>

```typescript
public readonly friendlyUniqueId: string;
```

- *Type:* string

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformMetaArguments"></a>

```typescript
public readonly terraformMetaArguments: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformResourceType"></a>

```typescript
public readonly terraformResourceType: string;
```

- *Type:* string

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.terraformGeneratorMetadata"></a>

```typescript
public readonly terraformGeneratorMetadata: TerraformProviderGeneratorMetadata;
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.dependsOn"></a>

```typescript
public readonly dependsOn: string[];
```

- *Type:* string[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `describeOutput`<sup>Required</sup> <a name="describeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.describeOutput"></a>

```typescript
public readonly describeOutput: NotificationIntegrationOutboundAzureEventGridDescribeOutputList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList">NotificationIntegrationOutboundAzureEventGridDescribeOutputList</a>

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `fullyQualifiedName`<sup>Required</sup> <a name="fullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.fullyQualifiedName"></a>

```typescript
public readonly fullyQualifiedName: string;
```

- *Type:* string

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.notificationProvider"></a>

```typescript
public readonly notificationProvider: string;
```

- *Type:* string

---

##### `showOutput`<sup>Required</sup> <a name="showOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.showOutput"></a>

```typescript
public readonly showOutput: NotificationIntegrationOutboundAzureEventGridShowOutputList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList">NotificationIntegrationOutboundAzureEventGridShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeouts"></a>

```typescript
public readonly timeouts: NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference">NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference</a>

---

##### `azureEventGridTopicEndpointInput`<sup>Optional</sup> <a name="azureEventGridTopicEndpointInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpointInput"></a>

```typescript
public readonly azureEventGridTopicEndpointInput: string;
```

- *Type:* string

---

##### `azureTenantIdInput`<sup>Optional</sup> <a name="azureTenantIdInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantIdInput"></a>

```typescript
public readonly azureTenantIdInput: string;
```

- *Type:* string

---

##### `commentInput`<sup>Optional</sup> <a name="commentInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.commentInput"></a>

```typescript
public readonly commentInput: string;
```

- *Type:* string

---

##### `enabledInput`<sup>Optional</sup> <a name="enabledInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabledInput"></a>

```typescript
public readonly enabledInput: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

##### `idInput`<sup>Optional</sup> <a name="idInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.idInput"></a>

```typescript
public readonly idInput: string;
```

- *Type:* string

---

##### `nameInput`<sup>Optional</sup> <a name="nameInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.nameInput"></a>

```typescript
public readonly nameInput: string;
```

- *Type:* string

---

##### `timeoutsInput`<sup>Optional</sup> <a name="timeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.timeoutsInput"></a>

```typescript
public readonly timeoutsInput: IResolvable | NotificationIntegrationOutboundAzureEventGridTimeouts;
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

---

##### `azureEventGridTopicEndpoint`<sup>Required</sup> <a name="azureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureEventGridTopicEndpoint"></a>

```typescript
public readonly azureEventGridTopicEndpoint: string;
```

- *Type:* string

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.azureTenantId"></a>

```typescript
public readonly azureTenantId: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.enabled"></a>

```typescript
public readonly enabled: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.tfResourceType">tfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGrid.property.tfResourceType"></a>

```typescript
public readonly tfResourceType: string;
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationOutboundAzureEventGridConfig <a name="NotificationIntegrationOutboundAzureEventGridConfig" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

const notificationIntegrationOutboundAzureEventGridConfig: notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.dependsOn">dependsOn</a></code> | <code>cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureEventGridTopicEndpoint">azureEventGridTopicEndpoint</a></code> | <code>string</code> | Specifies the endpoint of the Event Grid topic that Snowflake sends the notifications to. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureTenantId">azureTenantId</a></code> | <code>string</code> | Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the topic. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.enabled">enabled</a></code> | <code>boolean \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.name">name</a></code> | <code>string</code> | Specifies the identifier for the notification integration outbound azure event grid; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.comment">comment</a></code> | <code>string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.id">id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#id \| NotificationIntegrationOutboundAzureEventGrid#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a></code> | timeouts block. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.dependsOn"></a>

```typescript
public readonly dependsOn: ITerraformDependable[];
```

- *Type:* cdktn.ITerraformDependable[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `azureEventGridTopicEndpoint`<sup>Required</sup> <a name="azureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureEventGridTopicEndpoint"></a>

```typescript
public readonly azureEventGridTopicEndpoint: string;
```

- *Type:* string

Specifies the endpoint of the Event Grid topic that Snowflake sends the notifications to.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#azure_event_grid_topic_endpoint | NotificationIntegrationOutboundAzureEventGrid#azure_event_grid_topic_endpoint}

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.azureTenantId"></a>

```typescript
public readonly azureTenantId: string;
```

- *Type:* string

Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the topic.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#azure_tenant_id | NotificationIntegrationOutboundAzureEventGrid#azure_tenant_id}

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.enabled"></a>

```typescript
public readonly enabled: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#enabled | NotificationIntegrationOutboundAzureEventGrid#enabled}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

Specifies the identifier for the notification integration outbound azure event grid;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#name | NotificationIntegrationOutboundAzureEventGrid#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#comment | NotificationIntegrationOutboundAzureEventGrid#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#id | NotificationIntegrationOutboundAzureEventGrid#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridConfig.property.timeouts"></a>

```typescript
public readonly timeouts: NotificationIntegrationOutboundAzureEventGridTimeouts;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#timeouts | NotificationIntegrationOutboundAzureEventGrid#timeouts}

---

### NotificationIntegrationOutboundAzureEventGridDescribeOutput <a name="NotificationIntegrationOutboundAzureEventGridDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

const notificationIntegrationOutboundAzureEventGridDescribeOutput: notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput = { ... }
```


### NotificationIntegrationOutboundAzureEventGridShowOutput <a name="NotificationIntegrationOutboundAzureEventGridShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

const notificationIntegrationOutboundAzureEventGridShowOutput: notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput = { ... }
```


### NotificationIntegrationOutboundAzureEventGridTimeouts <a name="NotificationIntegrationOutboundAzureEventGridTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

const notificationIntegrationOutboundAzureEventGridTimeouts: notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.create">create</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#create \| NotificationIntegrationOutboundAzureEventGrid#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.delete">delete</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#delete \| NotificationIntegrationOutboundAzureEventGrid#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.read">read</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#read \| NotificationIntegrationOutboundAzureEventGrid#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.update">update</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#update \| NotificationIntegrationOutboundAzureEventGrid#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.create"></a>

```typescript
public readonly create: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#create | NotificationIntegrationOutboundAzureEventGrid#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.delete"></a>

```typescript
public readonly delete: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#delete | NotificationIntegrationOutboundAzureEventGrid#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.read"></a>

```typescript
public readonly read: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#read | NotificationIntegrationOutboundAzureEventGrid#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts.property.update"></a>

```typescript
public readonly update: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_outbound_azure_event_grid#update | NotificationIntegrationOutboundAzureEventGrid#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationOutboundAzureEventGridDescribeOutputList <a name="NotificationIntegrationOutboundAzureEventGridDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

new notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.get"></a>

```typescript
public get(index: number): NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference <a name="NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

new notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureConsentUrl">azureConsentUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureEventGridTopicEndpoint">azureEventGridTopicEndpoint</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureMultiTenantAppName">azureMultiTenantAppName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.id">id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.notificationProvider">notificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput">NotificationIntegrationOutboundAzureEventGridDescribeOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `azureConsentUrl`<sup>Required</sup> <a name="azureConsentUrl" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureConsentUrl"></a>

```typescript
public readonly azureConsentUrl: string;
```

- *Type:* string

---

##### `azureEventGridTopicEndpoint`<sup>Required</sup> <a name="azureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureEventGridTopicEndpoint"></a>

```typescript
public readonly azureEventGridTopicEndpoint: string;
```

- *Type:* string

---

##### `azureMultiTenantAppName`<sup>Required</sup> <a name="azureMultiTenantAppName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```typescript
public readonly azureMultiTenantAppName: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.enabled"></a>

```typescript
public readonly enabled: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.notificationProvider"></a>

```typescript
public readonly notificationProvider: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutputOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: NotificationIntegrationOutboundAzureEventGridDescribeOutput;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridDescribeOutput">NotificationIntegrationOutboundAzureEventGridDescribeOutput</a>

---


### NotificationIntegrationOutboundAzureEventGridShowOutputList <a name="NotificationIntegrationOutboundAzureEventGridShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

new notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.get"></a>

```typescript
public get(index: number): NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference <a name="NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

new notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.category">category</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.createdOn">createdOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.type">type</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput">NotificationIntegrationOutboundAzureEventGridShowOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.category"></a>

```typescript
public readonly category: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `createdOn`<sup>Required</sup> <a name="createdOn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.createdOn"></a>

```typescript
public readonly createdOn: string;
```

- *Type:* string

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.enabled"></a>

```typescript
public readonly enabled: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.type"></a>

```typescript
public readonly type: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutputOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: NotificationIntegrationOutboundAzureEventGridShowOutput;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridShowOutput">NotificationIntegrationOutboundAzureEventGridShowOutput</a>

---


### NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference <a name="NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationOutboundAzureEventGrid } from '@cdktn/provider-snowflake'

new notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetCreate">resetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetDelete">resetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetRead">resetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetUpdate">resetUpdate</a></code> | *No description.* |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `resetCreate` <a name="resetCreate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetCreate"></a>

```typescript
public resetCreate(): void
```

##### `resetDelete` <a name="resetDelete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetDelete"></a>

```typescript
public resetDelete(): void
```

##### `resetRead` <a name="resetRead" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetRead"></a>

```typescript
public resetRead(): void
```

##### `resetUpdate` <a name="resetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.resetUpdate"></a>

```typescript
public resetUpdate(): void
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.createInput">createInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.deleteInput">deleteInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.readInput">readInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.updateInput">updateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.create">create</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.delete">delete</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.read">read</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.update">update</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.internalValue">internalValue</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `createInput`<sup>Optional</sup> <a name="createInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.createInput"></a>

```typescript
public readonly createInput: string;
```

- *Type:* string

---

##### `deleteInput`<sup>Optional</sup> <a name="deleteInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.deleteInput"></a>

```typescript
public readonly deleteInput: string;
```

- *Type:* string

---

##### `readInput`<sup>Optional</sup> <a name="readInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.readInput"></a>

```typescript
public readonly readInput: string;
```

- *Type:* string

---

##### `updateInput`<sup>Optional</sup> <a name="updateInput" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.updateInput"></a>

```typescript
public readonly updateInput: string;
```

- *Type:* string

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.create"></a>

```typescript
public readonly create: string;
```

- *Type:* string

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.delete"></a>

```typescript
public readonly delete: string;
```

- *Type:* string

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.read"></a>

```typescript
public readonly read: string;
```

- *Type:* string

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.update"></a>

```typescript
public readonly update: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeoutsOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: IResolvable | NotificationIntegrationOutboundAzureEventGridTimeouts;
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationOutboundAzureEventGrid.NotificationIntegrationOutboundAzureEventGridTimeouts">NotificationIntegrationOutboundAzureEventGridTimeouts</a>

---



