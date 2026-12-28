# `notificationIntegrationInboundAzureStorageQueue` Submodule <a name="`notificationIntegrationInboundAzureStorageQueue` Submodule" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### NotificationIntegrationInboundAzureStorageQueue <a name="NotificationIntegrationInboundAzureStorageQueue" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue | snowflake_notification_integration_inbound_azure_storage_queue}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue(scope: Construct, id: string, config: NotificationIntegrationInboundAzureStorageQueueConfig)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.id">id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig">NotificationIntegrationInboundAzureStorageQueueConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Required</sup> <a name="config" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig">NotificationIntegrationInboundAzureStorageQueueConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toHclTerraform">toHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addDependsOn">addDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addMoveTarget">addMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.hasResourceMove">hasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom">importFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.instanceFqn">instanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveFromId">moveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo">moveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveToId">moveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts">putTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetComment">resetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetId">resetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetTimeouts">resetTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetUsePrivatelinkEndpoint">resetUsePrivatelinkEndpoint</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toString"></a>

```typescript
public toString(): string
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.with"></a>

```typescript
public with(mixins: ...IMixin[]): IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.with.parameter.mixins"></a>

- *Type:* ...constructs.IMixin[]

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride"></a>

```typescript
public addOverride(path: string, value: any): void
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride.parameter.path"></a>

- *Type:* string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addOverride.parameter.value"></a>

- *Type:* any

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.overrideLogicalId"></a>

```typescript
public overrideLogicalId(newLogicalId: string): void
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetOverrideLogicalId"></a>

```typescript
public resetOverrideLogicalId(): void
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toHclTerraform"></a>

```typescript
public toHclTerraform(): any
```

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toMetadata"></a>

```typescript
public toMetadata(): any
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.toTerraform"></a>

```typescript
public toTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addDependsOn"></a>

```typescript
public addDependsOn(dependency: ITerraformDependable): void
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `addMoveTarget` <a name="addMoveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addMoveTarget"></a>

```typescript
public addMoveTarget(moveTarget: string): void
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `hasResourceMove` <a name="hasResourceMove" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.hasResourceMove"></a>

```typescript
public hasResourceMove(): TerraformResourceMoveByTarget | TerraformResourceMoveById
```

##### `importFrom` <a name="importFrom" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom"></a>

```typescript
public importFrom(id: string, provider?: TerraformProvider): void
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom.parameter.id"></a>

- *Type:* string

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.importFrom.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.instanceFqn"></a>

```typescript
public instanceFqn(key: string | number): string
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.instanceFqn.parameter.key"></a>

- *Type:* string | number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `moveFromId` <a name="moveFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveFromId"></a>

```typescript
public moveFromId(id: string): void
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `moveTo` <a name="moveTo" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo"></a>

```typescript
public moveTo(moveTarget: string, index?: string | number): void
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveTo.parameter.index"></a>

- *Type:* string | number

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `moveToId` <a name="moveToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveToId"></a>

```typescript
public moveToId(id: string): void
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `putTimeouts` <a name="putTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts"></a>

```typescript
public putTimeouts(value: NotificationIntegrationInboundAzureStorageQueueTimeouts): void
```

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

---

##### `resetComment` <a name="resetComment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetComment"></a>

```typescript
public resetComment(): void
```

##### `resetId` <a name="resetId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetId"></a>

```typescript
public resetId(): void
```

##### `resetTimeouts` <a name="resetTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetTimeouts"></a>

```typescript
public resetTimeouts(): void
```

##### `resetUsePrivatelinkEndpoint` <a name="resetUsePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.resetUsePrivatelinkEndpoint"></a>

```typescript
public resetUsePrivatelinkEndpoint(): void
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource">isTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a NotificationIntegrationInboundAzureStorageQueue resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct(x: any)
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isConstruct.parameter.x"></a>

- *Type:* any

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformElement.parameter.x"></a>

- *Type:* any

---

##### `isTerraformResource` <a name="isTerraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.isTerraformResource.parameter.x"></a>

- *Type:* any

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport(scope: Construct, importToId: string, importFromId: string, provider?: TerraformProvider)
```

Generates CDKTN code for importing a NotificationIntegrationInboundAzureStorageQueue resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the NotificationIntegrationInboundAzureStorageQueue to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing NotificationIntegrationInboundAzureStorageQueue that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the NotificationIntegrationInboundAzureStorageQueue to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.cdktfStack">cdktfStack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>{[ key: string ]: any}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformResourceType">terraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.dependsOn">dependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.describeOutput">describeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList">NotificationIntegrationInboundAzureStorageQueueDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fullyQualifiedName">fullyQualifiedName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.notificationProvider">notificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.showOutput">showOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList">NotificationIntegrationInboundAzureStorageQueueShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference">NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUriInput">azureStorageQueuePrimaryUriInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantIdInput">azureTenantIdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.commentInput">commentInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabledInput">enabledInput</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.idInput">idInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.nameInput">nameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeoutsInput">timeoutsInput</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpointInput">usePrivatelinkEndpointInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantId">azureTenantId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabled">enabled</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.id">id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpoint">usePrivatelinkEndpoint</a></code> | <code>string</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.node"></a>

```typescript
public readonly node: Node;
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.cdktfStack"></a>

```typescript
public readonly cdktfStack: TerraformStack;
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.friendlyUniqueId"></a>

```typescript
public readonly friendlyUniqueId: string;
```

- *Type:* string

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformMetaArguments"></a>

```typescript
public readonly terraformMetaArguments: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformResourceType"></a>

```typescript
public readonly terraformResourceType: string;
```

- *Type:* string

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.terraformGeneratorMetadata"></a>

```typescript
public readonly terraformGeneratorMetadata: TerraformProviderGeneratorMetadata;
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.dependsOn"></a>

```typescript
public readonly dependsOn: string[];
```

- *Type:* string[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `describeOutput`<sup>Required</sup> <a name="describeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.describeOutput"></a>

```typescript
public readonly describeOutput: NotificationIntegrationInboundAzureStorageQueueDescribeOutputList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList">NotificationIntegrationInboundAzureStorageQueueDescribeOutputList</a>

---

##### `fullyQualifiedName`<sup>Required</sup> <a name="fullyQualifiedName" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.fullyQualifiedName"></a>

```typescript
public readonly fullyQualifiedName: string;
```

- *Type:* string

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.notificationProvider"></a>

```typescript
public readonly notificationProvider: string;
```

- *Type:* string

---

##### `showOutput`<sup>Required</sup> <a name="showOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.showOutput"></a>

```typescript
public readonly showOutput: NotificationIntegrationInboundAzureStorageQueueShowOutputList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList">NotificationIntegrationInboundAzureStorageQueueShowOutputList</a>

---

##### `timeouts`<sup>Required</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeouts"></a>

```typescript
public readonly timeouts: NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference">NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference</a>

---

##### `azureStorageQueuePrimaryUriInput`<sup>Optional</sup> <a name="azureStorageQueuePrimaryUriInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUriInput"></a>

```typescript
public readonly azureStorageQueuePrimaryUriInput: string;
```

- *Type:* string

---

##### `azureTenantIdInput`<sup>Optional</sup> <a name="azureTenantIdInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantIdInput"></a>

```typescript
public readonly azureTenantIdInput: string;
```

- *Type:* string

---

##### `commentInput`<sup>Optional</sup> <a name="commentInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.commentInput"></a>

```typescript
public readonly commentInput: string;
```

- *Type:* string

---

##### `enabledInput`<sup>Optional</sup> <a name="enabledInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabledInput"></a>

```typescript
public readonly enabledInput: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

##### `idInput`<sup>Optional</sup> <a name="idInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.idInput"></a>

```typescript
public readonly idInput: string;
```

- *Type:* string

---

##### `nameInput`<sup>Optional</sup> <a name="nameInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.nameInput"></a>

```typescript
public readonly nameInput: string;
```

- *Type:* string

---

##### `timeoutsInput`<sup>Optional</sup> <a name="timeoutsInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.timeoutsInput"></a>

```typescript
public readonly timeoutsInput: IResolvable | NotificationIntegrationInboundAzureStorageQueueTimeouts;
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

---

##### `usePrivatelinkEndpointInput`<sup>Optional</sup> <a name="usePrivatelinkEndpointInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpointInput"></a>

```typescript
public readonly usePrivatelinkEndpointInput: string;
```

- *Type:* string

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureStorageQueuePrimaryUri"></a>

```typescript
public readonly azureStorageQueuePrimaryUri: string;
```

- *Type:* string

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.azureTenantId"></a>

```typescript
public readonly azureTenantId: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.enabled"></a>

```typescript
public readonly enabled: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `usePrivatelinkEndpoint`<sup>Required</sup> <a name="usePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.usePrivatelinkEndpoint"></a>

```typescript
public readonly usePrivatelinkEndpoint: string;
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.tfResourceType">tfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueue.property.tfResourceType"></a>

```typescript
public readonly tfResourceType: string;
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### NotificationIntegrationInboundAzureStorageQueueConfig <a name="NotificationIntegrationInboundAzureStorageQueueConfig" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundAzureStorageQueueConfig: notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.dependsOn">dependsOn</a></code> | <code>cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>string</code> | Specifies the URL of the Azure Queue Storage queue that receives the Event Grid notifications, in the format `https://<storage_queue_account>.queue.core.windows.net/<storage_queue_name>`. One integration supports one queue. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureTenantId">azureTenantId</a></code> | <code>string</code> | Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the Event Grid subscription. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.enabled">enabled</a></code> | <code>boolean \| cdktn.IResolvable</code> | Specifies whether the notification integration is enabled. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.name">name</a></code> | <code>string</code> | Specifies the identifier for the notification integration inbound azure storage queue; |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.comment">comment</a></code> | <code>string</code> | Specifies a comment for the notification integration. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.id">id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#id \| NotificationIntegrationInboundAzureStorageQueue#id}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.timeouts">timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | timeouts block. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.usePrivatelinkEndpoint">usePrivatelinkEndpoint</a></code> | <code>string</code> | (Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether to use private connectivity to the queue. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.dependsOn"></a>

```typescript
public readonly dependsOn: ITerraformDependable[];
```

- *Type:* cdktn.ITerraformDependable[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureStorageQueuePrimaryUri"></a>

```typescript
public readonly azureStorageQueuePrimaryUri: string;
```

- *Type:* string

Specifies the URL of the Azure Queue Storage queue that receives the Event Grid notifications, in the format `https://<storage_queue_account>.queue.core.windows.net/<storage_queue_name>`. One integration supports one queue.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#azure_storage_queue_primary_uri | NotificationIntegrationInboundAzureStorageQueue#azure_storage_queue_primary_uri}

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.azureTenantId"></a>

```typescript
public readonly azureTenantId: string;
```

- *Type:* string

Specifies the ID of the Azure Active Directory tenant that Snowflake uses to generate the consent URL for the Event Grid subscription.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#azure_tenant_id | NotificationIntegrationInboundAzureStorageQueue#azure_tenant_id}

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.enabled"></a>

```typescript
public readonly enabled: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

Specifies whether the notification integration is enabled.

`false` suspends it, and every integration between Snowflake and a third-party service that uses it fails until it is enabled again.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#enabled | NotificationIntegrationInboundAzureStorageQueue#enabled}

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

Specifies the identifier for the notification integration inbound azure storage queue;

must be unique for the account. Due to technical limitations (read more [here](../guides/identifiers_rework_design_decisions#known-limitations-and-identifier-recommendations)), avoid using the following characters: `|`, `.`, `"`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#name | NotificationIntegrationInboundAzureStorageQueue#name}

---

##### `comment`<sup>Optional</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

Specifies a comment for the notification integration.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#comment | NotificationIntegrationInboundAzureStorageQueue#comment}

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#id | NotificationIntegrationInboundAzureStorageQueue#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `timeouts`<sup>Optional</sup> <a name="timeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.timeouts"></a>

```typescript
public readonly timeouts: NotificationIntegrationInboundAzureStorageQueueTimeouts;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#timeouts | NotificationIntegrationInboundAzureStorageQueue#timeouts}

---

##### `usePrivatelinkEndpoint`<sup>Optional</sup> <a name="usePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueConfig.property.usePrivatelinkEndpoint"></a>

```typescript
public readonly usePrivatelinkEndpoint: string;
```

- *Type:* string

(Default: fallback to Snowflake default - uses special value that cannot be set in the configuration manually (`default`)) Specifies whether to use private connectivity to the queue.

Available options are: "true" or "false". When the value is not set in the configuration the provider will put "default" there which means to use the Snowflake default for this value.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#use_privatelink_endpoint | NotificationIntegrationInboundAzureStorageQueue#use_privatelink_endpoint}

---

### NotificationIntegrationInboundAzureStorageQueueDescribeOutput <a name="NotificationIntegrationInboundAzureStorageQueueDescribeOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundAzureStorageQueueDescribeOutput: notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput = { ... }
```


### NotificationIntegrationInboundAzureStorageQueueShowOutput <a name="NotificationIntegrationInboundAzureStorageQueueShowOutput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundAzureStorageQueueShowOutput: notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput = { ... }
```


### NotificationIntegrationInboundAzureStorageQueueTimeouts <a name="NotificationIntegrationInboundAzureStorageQueueTimeouts" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

const notificationIntegrationInboundAzureStorageQueueTimeouts: notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.create">create</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#create \| NotificationIntegrationInboundAzureStorageQueue#create}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.delete">delete</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#delete \| NotificationIntegrationInboundAzureStorageQueue#delete}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.read">read</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#read \| NotificationIntegrationInboundAzureStorageQueue#read}. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.update">update</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#update \| NotificationIntegrationInboundAzureStorageQueue#update}. |

---

##### `create`<sup>Optional</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.create"></a>

```typescript
public readonly create: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#create | NotificationIntegrationInboundAzureStorageQueue#create}.

---

##### `delete`<sup>Optional</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.delete"></a>

```typescript
public readonly delete: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#delete | NotificationIntegrationInboundAzureStorageQueue#delete}.

---

##### `read`<sup>Optional</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.read"></a>

```typescript
public readonly read: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#read | NotificationIntegrationInboundAzureStorageQueue#read}.

---

##### `update`<sup>Optional</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts.property.update"></a>

```typescript
public readonly update: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/notification_integration_inbound_azure_storage_queue#update | NotificationIntegrationInboundAzureStorageQueue#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### NotificationIntegrationInboundAzureStorageQueueDescribeOutputList <a name="NotificationIntegrationInboundAzureStorageQueueDescribeOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.get"></a>

```typescript
public get(index: number): NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference <a name="NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureConsentUrl">azureConsentUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureMultiTenantAppName">azureMultiTenantAppName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.id">id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.notificationProvider">notificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.usePrivatelinkEndpoint">usePrivatelinkEndpoint</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput">NotificationIntegrationInboundAzureStorageQueueDescribeOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `azureConsentUrl`<sup>Required</sup> <a name="azureConsentUrl" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureConsentUrl"></a>

```typescript
public readonly azureConsentUrl: string;
```

- *Type:* string

---

##### `azureMultiTenantAppName`<sup>Required</sup> <a name="azureMultiTenantAppName" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```typescript
public readonly azureMultiTenantAppName: string;
```

- *Type:* string

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri"></a>

```typescript
public readonly azureStorageQueuePrimaryUri: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.enabled"></a>

```typescript
public readonly enabled: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.notificationProvider"></a>

```typescript
public readonly notificationProvider: string;
```

- *Type:* string

---

##### `usePrivatelinkEndpoint`<sup>Required</sup> <a name="usePrivatelinkEndpoint" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.usePrivatelinkEndpoint"></a>

```typescript
public readonly usePrivatelinkEndpoint: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutputOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: NotificationIntegrationInboundAzureStorageQueueDescribeOutput;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueDescribeOutput">NotificationIntegrationInboundAzureStorageQueueDescribeOutput</a>

---


### NotificationIntegrationInboundAzureStorageQueueShowOutputList <a name="NotificationIntegrationInboundAzureStorageQueueShowOutputList" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.get"></a>

```typescript
public get(index: number): NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference <a name="NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.category">category</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.createdOn">createdOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.type">type</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput">NotificationIntegrationInboundAzureStorageQueueShowOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.category"></a>

```typescript
public readonly category: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `createdOn`<sup>Required</sup> <a name="createdOn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.createdOn"></a>

```typescript
public readonly createdOn: string;
```

- *Type:* string

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.enabled"></a>

```typescript
public readonly enabled: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.type"></a>

```typescript
public readonly type: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutputOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: NotificationIntegrationInboundAzureStorageQueueShowOutput;
```

- *Type:* <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueShowOutput">NotificationIntegrationInboundAzureStorageQueueShowOutput</a>

---


### NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference <a name="NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer"></a>

```typescript
import { notificationIntegrationInboundAzureStorageQueue } from '@cdktn/provider-snowflake'

new notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetCreate">resetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetDelete">resetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetRead">resetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetUpdate">resetUpdate</a></code> | *No description.* |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `resetCreate` <a name="resetCreate" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetCreate"></a>

```typescript
public resetCreate(): void
```

##### `resetDelete` <a name="resetDelete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetDelete"></a>

```typescript
public resetDelete(): void
```

##### `resetRead` <a name="resetRead" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetRead"></a>

```typescript
public resetRead(): void
```

##### `resetUpdate` <a name="resetUpdate" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.resetUpdate"></a>

```typescript
public resetUpdate(): void
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.createInput">createInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.deleteInput">deleteInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.readInput">readInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.updateInput">updateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.create">create</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.delete">delete</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.read">read</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.update">update</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.internalValue">internalValue</a></code> | <code>cdktn.IResolvable \| <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `createInput`<sup>Optional</sup> <a name="createInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.createInput"></a>

```typescript
public readonly createInput: string;
```

- *Type:* string

---

##### `deleteInput`<sup>Optional</sup> <a name="deleteInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.deleteInput"></a>

```typescript
public readonly deleteInput: string;
```

- *Type:* string

---

##### `readInput`<sup>Optional</sup> <a name="readInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.readInput"></a>

```typescript
public readonly readInput: string;
```

- *Type:* string

---

##### `updateInput`<sup>Optional</sup> <a name="updateInput" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.updateInput"></a>

```typescript
public readonly updateInput: string;
```

- *Type:* string

---

##### `create`<sup>Required</sup> <a name="create" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.create"></a>

```typescript
public readonly create: string;
```

- *Type:* string

---

##### `delete`<sup>Required</sup> <a name="delete" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.delete"></a>

```typescript
public readonly delete: string;
```

- *Type:* string

---

##### `read`<sup>Required</sup> <a name="read" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.read"></a>

```typescript
public readonly read: string;
```

- *Type:* string

---

##### `update`<sup>Required</sup> <a name="update" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.update"></a>

```typescript
public readonly update: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeoutsOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: IResolvable | NotificationIntegrationInboundAzureStorageQueueTimeouts;
```

- *Type:* cdktn.IResolvable | <a href="#@cdktn/provider-snowflake.notificationIntegrationInboundAzureStorageQueue.NotificationIntegrationInboundAzureStorageQueueTimeouts">NotificationIntegrationInboundAzureStorageQueueTimeouts</a>

---



