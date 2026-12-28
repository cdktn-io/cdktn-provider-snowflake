# `notificationIntegrationInboundMultiQueue` Submodule <a name="`notificationIntegrationInboundMultiQueue` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationInboundMultiQueue <a name="NotificationIntegrationInboundMultiQueue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue | snowflake_notification_integration_inbound_multi_queue}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue(scope: Construct, id: string, config: NotificationIntegrationInboundMultiQueueConfig)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id">id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig">NotificationIntegrationInboundMultiQueueConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Required</sup> <a name="config" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig">NotificationIntegrationInboundMultiQueueConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toHclTerraform">toHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addDependsOn">addDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addMoveTarget">addMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.hasResourceMove">hasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom">importFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.instanceFqn">instanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveFromId">moveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo">moveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveToId">moveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putQueues">putQueues</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts">putTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetComment">resetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetId">resetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetTimeouts">resetTimeouts</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toString"></a>

```typescript
public toString(): string
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.with"></a>

```typescript
public with(mixins: ...IMixin[]): IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.with.parameter.mixins"></a>

- *Type:* ...constructs.IMixin[]

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride"></a>

```typescript
public addOverride(path: string, value: any): void
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride.parameter.path"></a>

- *Type:* string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addOverride.parameter.value"></a>

- *Type:* any

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.overrideLogicalId"></a>

```typescript
public overrideLogicalId(newLogicalId: string): void
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetOverrideLogicalId"></a>

```typescript
public resetOverrideLogicalId(): void
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toHclTerraform"></a>

```typescript
public toHclTerraform(): any
```

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toMetadata"></a>

```typescript
public toMetadata(): any
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.toTerraform"></a>

```typescript
public toTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addDependsOn"></a>

```typescript
public addDependsOn(dependency: ITerraformDependable): void
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `addMoveTarget` <a name="addMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addMoveTarget"></a>

```typescript
public addMoveTarget(moveTarget: string): void
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `hasResourceMove` <a name="hasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.hasResourceMove"></a>

```typescript
public hasResourceMove(): TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `importFrom` <a name="importFrom" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom"></a>

```typescript
public importFrom(id: string, provider?: TerraformProvider): void
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom.parameter.id"></a>

- *Type:* string

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.instanceFqn"></a>

```typescript
public instanceFqn(key: string | number): string
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.instanceFqn.parameter.key"></a>

- *Type:* string | number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `moveFromId` <a name="moveFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveFromId"></a>

```typescript
public moveFromId(id: string): void
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `moveTo` <a name="moveTo" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo"></a>

```typescript
public moveTo(moveTarget: string, index?: string | number): void
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveTo.parameter.index"></a>

- *Type:* string | number

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `moveToId` <a name="moveToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveToId"></a>

```typescript
public moveToId(id: string): void
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `putQueues` <a name="putQueues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putQueues"></a>

```typescript
public putQueues(value: IResolvable | NotificationIntegrationInboundMultiQueueQueues[]): void
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putQueues.parameter.value"></a>

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>[]

---

##### `putTimeouts` <a name="putTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts"></a>

```typescript
public putTimeouts(value: NotificationIntegrationInboundMultiQueueTimeouts): void
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

---

##### `resetComment` <a name="resetComment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetComment"></a>

```typescript
public resetComment(): void
```

##### `resetId` <a name="resetId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetId"></a>

```typescript
public resetId(): void
```

##### `resetTimeouts` <a name="resetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.resetTimeouts"></a>

```typescript
public resetTimeouts(): void
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource">isTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a NotificationIntegrationInboundMultiQueue resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct(x: any)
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isConstruct.parameter.x"></a>

- *Type:* any

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformElement.parameter.x"></a>

- *Type:* any

---

##### `isTerraformResource` <a name="isTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.isTerraformResource.parameter.x"></a>

- *Type:* any

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport(scope: Construct, importToId: string, importFromId: string, provider?: TerraformProvider)
```

Generates CDKTN code for importing a NotificationIntegrationInboundMultiQueue resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the NotificationIntegrationInboundMultiQueue to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing NotificationIntegrationInboundMultiQueue that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationInboundMultiQueue to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.cdktfStack">cdktfStack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>{[ key: string ]: any}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformResourceType">terraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.dependsOn">dependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.describeOutput">describeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList">NotificationIntegrationInboundMultiQueueDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fullyQualifiedName">fullyQualifiedName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queues">queues</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList">NotificationIntegrationInboundMultiQueueQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.showOutput">showOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList">NotificationIntegrationInboundMultiQueueShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference">NotificationIntegrationInboundMultiQueueTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.activeInput">activeInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.commentInput">commentInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabledInput">enabledInput</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.idInput">idInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.nameInput">nameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queuesInput">queuesInput</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeoutsInput">timeoutsInput</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.active">active</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabled">enabled</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.id">id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.name">name</a></code> | <code>string</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.node"></a>

```typescript
public readonly node: Node;
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.cdktfStack"></a>

```typescript
public readonly cdktfStack: TerraformStack;
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.friendlyUniqueId"></a>

```typescript
public readonly friendlyUniqueId: string;
```

- *Type:* string

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformMetaArguments"></a>

```typescript
public readonly terraformMetaArguments: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformResourceType"></a>

```typescript
public readonly terraformResourceType: string;
```

- *Type:* string

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.terraformGeneratorMetadata"></a>

```typescript
public readonly terraformGeneratorMetadata: TerraformProviderGeneratorMetadata;
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.dependsOn"></a>

```typescript
public readonly dependsOn: string[];
```

- *Type:* string[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `describeOutput`<sup>Required</sup> <a name="describeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.describeOutput"></a>

```typescript
public readonly describeOutput: NotificationIntegrationInboundMultiQueueDescribeOutputList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList">NotificationIntegrationInboundMultiQueueDescribeOutputList</a>

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `fullyQualifiedName`<sup>Required</sup> <a name="fullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.fullyQualifiedName"></a>

```typescript
public readonly fullyQualifiedName: string;
```

- *Type:* string

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queues"></a>

```typescript
public readonly queues: NotificationIntegrationInboundMultiQueueQueuesList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList">NotificationIntegrationInboundMultiQueueQueuesList</a>

---

##### `showOutput`<sup>Required</sup> <a name="showOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.showOutput"></a>

```typescript
public readonly showOutput: NotificationIntegrationInboundMultiQueueShowOutputList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList">NotificationIntegrationInboundMultiQueueShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeouts"></a>

```typescript
public readonly timeouts: NotificationIntegrationInboundMultiQueueTimeoutsOutputReference;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference">NotificationIntegrationInboundMultiQueueTimeoutsOutputReference</a>

---

##### `activeInput`<sup>Optional</sup> <a name="activeInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.activeInput"></a>

```typescript
public readonly activeInput: string;
```

- *Type:* string

---

##### `commentInput`<sup>Optional</sup> <a name="commentInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.commentInput"></a>

```typescript
public readonly commentInput: string;
```

- *Type:* string

---

##### `enabledInput`<sup>Optional</sup> <a name="enabledInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabledInput"></a>

```typescript
public readonly enabledInput: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

##### `idInput`<sup>Optional</sup> <a name="idInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.idInput"></a>

```typescript
public readonly idInput: string;
```

- *Type:* string

---

##### `nameInput`<sup>Optional</sup> <a name="nameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.nameInput"></a>

```typescript
public readonly nameInput: string;
```

- *Type:* string

---

##### `queuesInput`<sup>Optional</sup> <a name="queuesInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.queuesInput"></a>

```typescript
public readonly queuesInput: IResolvable | NotificationIntegrationInboundMultiQueueQueues[];
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>[]

---

##### `timeoutsInput`<sup>Optional</sup> <a name="timeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.timeoutsInput"></a>

```typescript
public readonly timeoutsInput: IResolvable | NotificationIntegrationInboundMultiQueueTimeouts;
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.active"></a>

```typescript
public readonly active: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.enabled"></a>

```typescript
public readonly enabled: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.tfResourceType">tfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueue.property.tfResourceType"></a>

```typescript
public readonly tfResourceType: string;
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationInboundMultiQueueConfig <a name="NotificationIntegrationInboundMultiQueueConfig" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundMultiQueueConfig: notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.dependsOn">dependsOn</a></code> | <code>cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.active">active</a></code> | <code>string</code> | Specifies the name of the queue that is active in the current account. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.enabled">enabled</a></code> | <code>boolean \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.name">name</a></code> | <code>string</code> | Specifies the identifier for the notification integration inbound multi queue; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.queues">queues</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>[]</code> | queues block. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.comment">comment</a></code> | <code>string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.id">id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#id \| NotificationIntegrationInboundMultiQueue#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | timeouts block. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.dependsOn"></a>

```typescript
public readonly dependsOn: ITerraformDependable[];
```

- *Type:* cdktn.ITerraformDependable[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.active"></a>

```typescript
public readonly active: string;
```

- *Type:* string

Specifies the name of the queue that is active in the current account.

It has to match the name of one of the `queues`, including the case. Changing it rebinds every auto-ingest pipe that uses the integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#active | NotificationIntegrationInboundMultiQueue#active}

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.enabled"></a>

```typescript
public readonly enabled: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#enabled | NotificationIntegrationInboundMultiQueue#enabled}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

Specifies the identifier for the notification integration inbound multi queue;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#name | NotificationIntegrationInboundMultiQueue#name}

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.queues"></a>

```typescript
public readonly queues: IResolvable | NotificationIntegrationInboundMultiQueueQueues[];
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>[]

queues block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#queues | NotificationIntegrationInboundMultiQueue#queues}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#comment | NotificationIntegrationInboundMultiQueue#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#id | NotificationIntegrationInboundMultiQueue#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueConfig.property.timeouts"></a>

```typescript
public readonly timeouts: NotificationIntegrationInboundMultiQueueTimeouts;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#timeouts | NotificationIntegrationInboundMultiQueue#timeouts}

---

### NotificationIntegrationInboundMultiQueueDescribeOutput <a name="NotificationIntegrationInboundMultiQueueDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundMultiQueueDescribeOutput: notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput = { ... }
```


### NotificationIntegrationInboundMultiQueueDescribeOutputQueues <a name="NotificationIntegrationInboundMultiQueueDescribeOutputQueues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundMultiQueueDescribeOutputQueues: notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues = { ... }
```


### NotificationIntegrationInboundMultiQueueQueues <a name="NotificationIntegrationInboundMultiQueueQueues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundMultiQueueQueues: notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.name">name</a></code> | <code>string</code> | Specifies the name of the queue. `active` refers to it. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>string</code> | Specifies the ARN of the Amazon SNS topic that receives the S3 event notifications. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>string</code> | Specifies the URL of the Azure Queue Storage queue. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureTenantId">azureTenantId</a></code> | <code>string</code> | Specifies the ID of the Microsoft Entra ID tenant. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>string</code> | Specifies the ID of the Pub/Sub subscription. |

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

Specifies the name of the queue. `active` refers to it.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#name | NotificationIntegrationInboundMultiQueue#name}

---

##### `awsSnsTopicArn`<sup>Optional</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.awsSnsTopicArn"></a>

```typescript
public readonly awsSnsTopicArn: string;
```

- *Type:* string

Specifies the ARN of the Amazon SNS topic that receives the S3 event notifications.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#aws_sns_topic_arn | NotificationIntegrationInboundMultiQueue#aws_sns_topic_arn}

---

##### `azureStorageQueuePrimaryUri`<sup>Optional</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureStorageQueuePrimaryUri"></a>

```typescript
public readonly azureStorageQueuePrimaryUri: string;
```

- *Type:* string

Specifies the URL of the Azure Queue Storage queue.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#azure_storage_queue_primary_uri | NotificationIntegrationInboundMultiQueue#azure_storage_queue_primary_uri}

---

##### `azureTenantId`<sup>Optional</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.azureTenantId"></a>

```typescript
public readonly azureTenantId: string;
```

- *Type:* string

Specifies the ID of the Microsoft Entra ID tenant.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#azure_tenant_id | NotificationIntegrationInboundMultiQueue#azure_tenant_id}

---

##### `gcpPubsubSubscriptionName`<sup>Optional</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues.property.gcpPubsubSubscriptionName"></a>

```typescript
public readonly gcpPubsubSubscriptionName: string;
```

- *Type:* string

Specifies the ID of the Pub/Sub subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#gcp_pubsub_subscription_name | NotificationIntegrationInboundMultiQueue#gcp_pubsub_subscription_name}

---

### NotificationIntegrationInboundMultiQueueShowOutput <a name="NotificationIntegrationInboundMultiQueueShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundMultiQueueShowOutput: notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput = { ... }
```


### NotificationIntegrationInboundMultiQueueTimeouts <a name="NotificationIntegrationInboundMultiQueueTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundMultiQueueTimeouts: notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.create">create</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#create \| NotificationIntegrationInboundMultiQueue#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.delete">delete</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#delete \| NotificationIntegrationInboundMultiQueue#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.read">read</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#read \| NotificationIntegrationInboundMultiQueue#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.update">update</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#update \| NotificationIntegrationInboundMultiQueue#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.create"></a>

```typescript
public readonly create: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#create | NotificationIntegrationInboundMultiQueue#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.delete"></a>

```typescript
public readonly delete: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#delete | NotificationIntegrationInboundMultiQueue#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.read"></a>

```typescript
public readonly read: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#read | NotificationIntegrationInboundMultiQueue#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts.property.update"></a>

```typescript
public readonly update: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_multi_queue#update | NotificationIntegrationInboundMultiQueue#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationInboundMultiQueueDescribeOutputList <a name="NotificationIntegrationInboundMultiQueueDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.get"></a>

```typescript
public get(index: number): NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference <a name="NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.active">active</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.id">id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.queues">queues</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList">NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput">NotificationIntegrationInboundMultiQueueDescribeOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.active"></a>

```typescript
public readonly active: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.enabled"></a>

```typescript
public readonly enabled: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.queues"></a>

```typescript
public readonly queues: NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList">NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList</a>

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: NotificationIntegrationInboundMultiQueueDescribeOutput;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutput">NotificationIntegrationInboundMultiQueueDescribeOutput</a>

---


### NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList <a name="NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.get"></a>

```typescript
public get(index: number): NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference <a name="NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureConsentUrl">azureConsentUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName">azureMultiTenantAppName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureTenantId">azureTenantId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount">gcpPubsubServiceAccount</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.notificationProvider">notificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint">usePrivatelinkEndpoint</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues">NotificationIntegrationInboundMultiQueueDescribeOutputQueues</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `awsSnsTopicArn`<sup>Required</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.awsSnsTopicArn"></a>

```typescript
public readonly awsSnsTopicArn: string;
```

- *Type:* string

---

##### `azureConsentUrl`<sup>Required</sup> <a name="azureConsentUrl" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureConsentUrl"></a>

```typescript
public readonly azureConsentUrl: string;
```

- *Type:* string

---

##### `azureMultiTenantAppName`<sup>Required</sup> <a name="azureMultiTenantAppName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName"></a>

```typescript
public readonly azureMultiTenantAppName: string;
```

- *Type:* string

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```typescript
public readonly azureStorageQueuePrimaryUri: string;
```

- *Type:* string

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.azureTenantId"></a>

```typescript
public readonly azureTenantId: string;
```

- *Type:* string

---

##### `gcpPubsubServiceAccount`<sup>Required</sup> <a name="gcpPubsubServiceAccount" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount"></a>

```typescript
public readonly gcpPubsubServiceAccount: string;
```

- *Type:* string

---

##### `gcpPubsubSubscriptionName`<sup>Required</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```typescript
public readonly gcpPubsubSubscriptionName: string;
```

- *Type:* string

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.notificationProvider"></a>

```typescript
public readonly notificationProvider: string;
```

- *Type:* string

---

##### `usePrivatelinkEndpoint`<sup>Required</sup> <a name="usePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint"></a>

```typescript
public readonly usePrivatelinkEndpoint: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueuesOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: NotificationIntegrationInboundMultiQueueDescribeOutputQueues;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueDescribeOutputQueues">NotificationIntegrationInboundMultiQueueDescribeOutputQueues</a>

---


### NotificationIntegrationInboundMultiQueueQueuesList <a name="NotificationIntegrationInboundMultiQueueQueuesList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.get"></a>

```typescript
public get(index: number): NotificationIntegrationInboundMultiQueueQueuesOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.internalValue">internalValue</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>[]</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesList.property.internalValue"></a>

```typescript
public readonly internalValue: IResolvable | NotificationIntegrationInboundMultiQueueQueues[];
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>[]

---


### NotificationIntegrationInboundMultiQueueQueuesOutputReference <a name="NotificationIntegrationInboundMultiQueueQueuesOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAwsSnsTopicArn">resetAwsSnsTopicArn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureStorageQueuePrimaryUri">resetAzureStorageQueuePrimaryUri</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureTenantId">resetAzureTenantId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetGcpPubsubSubscriptionName">resetGcpPubsubSubscriptionName</a></code> | *No description.* |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `resetAwsSnsTopicArn` <a name="resetAwsSnsTopicArn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAwsSnsTopicArn"></a>

```typescript
public resetAwsSnsTopicArn(): void
```

##### `resetAzureStorageQueuePrimaryUri` <a name="resetAzureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureStorageQueuePrimaryUri"></a>

```typescript
public resetAzureStorageQueuePrimaryUri(): void
```

##### `resetAzureTenantId` <a name="resetAzureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetAzureTenantId"></a>

```typescript
public resetAzureTenantId(): void
```

##### `resetGcpPubsubSubscriptionName` <a name="resetGcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.resetGcpPubsubSubscriptionName"></a>

```typescript
public resetGcpPubsubSubscriptionName(): void
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArnInput">awsSnsTopicArnInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUriInput">azureStorageQueuePrimaryUriInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantIdInput">azureTenantIdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionNameInput">gcpPubsubSubscriptionNameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.nameInput">nameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantId">azureTenantId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.internalValue">internalValue</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `awsSnsTopicArnInput`<sup>Optional</sup> <a name="awsSnsTopicArnInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArnInput"></a>

```typescript
public readonly awsSnsTopicArnInput: string;
```

- *Type:* string

---

##### `azureStorageQueuePrimaryUriInput`<sup>Optional</sup> <a name="azureStorageQueuePrimaryUriInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUriInput"></a>

```typescript
public readonly azureStorageQueuePrimaryUriInput: string;
```

- *Type:* string

---

##### `azureTenantIdInput`<sup>Optional</sup> <a name="azureTenantIdInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantIdInput"></a>

```typescript
public readonly azureTenantIdInput: string;
```

- *Type:* string

---

##### `gcpPubsubSubscriptionNameInput`<sup>Optional</sup> <a name="gcpPubsubSubscriptionNameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionNameInput"></a>

```typescript
public readonly gcpPubsubSubscriptionNameInput: string;
```

- *Type:* string

---

##### `nameInput`<sup>Optional</sup> <a name="nameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.nameInput"></a>

```typescript
public readonly nameInput: string;
```

- *Type:* string

---

##### `awsSnsTopicArn`<sup>Required</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.awsSnsTopicArn"></a>

```typescript
public readonly awsSnsTopicArn: string;
```

- *Type:* string

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```typescript
public readonly azureStorageQueuePrimaryUri: string;
```

- *Type:* string

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.azureTenantId"></a>

```typescript
public readonly azureTenantId: string;
```

- *Type:* string

---

##### `gcpPubsubSubscriptionName`<sup>Required</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```typescript
public readonly gcpPubsubSubscriptionName: string;
```

- *Type:* string

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueuesOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: IResolvable | NotificationIntegrationInboundMultiQueueQueues;
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueQueues">NotificationIntegrationInboundMultiQueueQueues</a>

---


### NotificationIntegrationInboundMultiQueueShowOutputList <a name="NotificationIntegrationInboundMultiQueueShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.get"></a>

```typescript
public get(index: number): NotificationIntegrationInboundMultiQueueShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### NotificationIntegrationInboundMultiQueueShowOutputOutputReference <a name="NotificationIntegrationInboundMultiQueueShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.category">category</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.createdOn">createdOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.type">type</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput">NotificationIntegrationInboundMultiQueueShowOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.category"></a>

```typescript
public readonly category: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `createdOn`<sup>Required</sup> <a name="createdOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.createdOn"></a>

```typescript
public readonly createdOn: string;
```

- *Type:* string

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.enabled"></a>

```typescript
public readonly enabled: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.type"></a>

```typescript
public readonly type: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutputOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: NotificationIntegrationInboundMultiQueueShowOutput;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueShowOutput">NotificationIntegrationInboundMultiQueueShowOutput</a>

---


### NotificationIntegrationInboundMultiQueueTimeoutsOutputReference <a name="NotificationIntegrationInboundMultiQueueTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationInboundMultiQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetCreate">resetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetDelete">resetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetRead">resetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetUpdate">resetUpdate</a></code> | *No description.* |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `resetCreate` <a name="resetCreate" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetCreate"></a>

```typescript
public resetCreate(): void
```

##### `resetDelete` <a name="resetDelete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetDelete"></a>

```typescript
public resetDelete(): void
```

##### `resetRead` <a name="resetRead" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetRead"></a>

```typescript
public resetRead(): void
```

##### `resetUpdate` <a name="resetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.resetUpdate"></a>

```typescript
public resetUpdate(): void
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.createInput">createInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.deleteInput">deleteInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.readInput">readInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.updateInput">updateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.create">create</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.delete">delete</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.read">read</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.update">update</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.internalValue">internalValue</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `createInput`<sup>Optional</sup> <a name="createInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.createInput"></a>

```typescript
public readonly createInput: string;
```

- *Type:* string

---

##### `deleteInput`<sup>Optional</sup> <a name="deleteInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.deleteInput"></a>

```typescript
public readonly deleteInput: string;
```

- *Type:* string

---

##### `readInput`<sup>Optional</sup> <a name="readInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.readInput"></a>

```typescript
public readonly readInput: string;
```

- *Type:* string

---

##### `updateInput`<sup>Optional</sup> <a name="updateInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.updateInput"></a>

```typescript
public readonly updateInput: string;
```

- *Type:* string

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.create"></a>

```typescript
public readonly create: string;
```

- *Type:* string

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.delete"></a>

```typescript
public readonly delete: string;
```

- *Type:* string

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.read"></a>

```typescript
public readonly read: string;
```

- *Type:* string

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.update"></a>

```typescript
public readonly update: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeoutsOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: IResolvable | NotificationIntegrationInboundMultiQueueTimeouts;
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundMultiQueue.NotificationIntegrationInboundMultiQueueTimeouts">NotificationIntegrationInboundMultiQueueTimeouts</a>

---



