# `dataSnowflakeNotificationIntegrations` Submodule <a name="`dataSnowflakeNotificationIntegrations` Submodule" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### DataSnowflakeNotificationIntegrations <a name="DataSnowflakeNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations | snowflake_notification_integrations}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

new dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations(scope: Construct, id: string, config?: DataSnowflakeNotificationIntegrationsConfig)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id">id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig">DataSnowflakeNotificationIntegrationsConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Optional</sup> <a name="config" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig">DataSnowflakeNotificationIntegrationsConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toHclTerraform">toHclTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn">addDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn">instanceFqn</a></code> | Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetId">resetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetLike">resetLike</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetWithDescribe">resetWithDescribe</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toString"></a>

```typescript
public toString(): string
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with"></a>

```typescript
public with(mixins: ...IMixin[]): IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with.parameter.mixins"></a>

- *Type:* ...constructs.IMixin[]

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride"></a>

```typescript
public addOverride(path: string, value: any): void
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.path"></a>

- *Type:* string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.value"></a>

- *Type:* any

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId"></a>

```typescript
public overrideLogicalId(newLogicalId: string): void
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetOverrideLogicalId"></a>

```typescript
public resetOverrideLogicalId(): void
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toHclTerraform"></a>

```typescript
public toHclTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toMetadata"></a>

```typescript
public toMetadata(): any
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toTerraform"></a>

```typescript
public toTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn"></a>

```typescript
public addDependsOn(dependency: ITerraformDependable): void
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn"></a>

```typescript
public instanceFqn(key: string | number): string
```

Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn.parameter.key"></a>

- *Type:* string | number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `data.type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `resetId` <a name="resetId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetId"></a>

```typescript
public resetId(): void
```

##### `resetLike` <a name="resetLike" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetLike"></a>

```typescript
public resetLike(): void
```

##### `resetWithDescribe` <a name="resetWithDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetWithDescribe"></a>

```typescript
public resetWithDescribe(): void
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource">isTerraformDataSource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a DataSnowflakeNotificationIntegrations resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct(x: any)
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isConstruct.parameter.x"></a>

- *Type:* any

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement.parameter.x"></a>

- *Type:* any

---

##### `isTerraformDataSource` <a name="isTerraformDataSource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource.parameter.x"></a>

- *Type:* any

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport(scope: Construct, importToId: string, importFromId: string, provider?: TerraformProvider)
```

Generates CDKTN code for importing a DataSnowflakeNotificationIntegrations resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the DataSnowflakeNotificationIntegrations to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing DataSnowflakeNotificationIntegrations that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the DataSnowflakeNotificationIntegrations to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack">cdktfStack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>{[ key: string ]: any}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType">terraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn">dependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations">notificationIntegrations</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput">idInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput">likeInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput">withDescribeInput</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id">id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like">like</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe">withDescribe</a></code> | <code>boolean \| cdktn.IResolvable</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node"></a>

```typescript
public readonly node: Node;
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack"></a>

```typescript
public readonly cdktfStack: TerraformStack;
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId"></a>

```typescript
public readonly friendlyUniqueId: string;
```

- *Type:* string

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments"></a>

```typescript
public readonly terraformMetaArguments: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType"></a>

```typescript
public readonly terraformResourceType: string;
```

- *Type:* string

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata"></a>

```typescript
public readonly terraformGeneratorMetadata: TerraformProviderGeneratorMetadata;
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn"></a>

```typescript
public readonly dependsOn: string[];
```

- *Type:* string[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `notificationIntegrations`<sup>Required</sup> <a name="notificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations"></a>

```typescript
public readonly notificationIntegrations: DataSnowflakeNotificationIntegrationsNotificationIntegrationsList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a>

---

##### `idInput`<sup>Optional</sup> <a name="idInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput"></a>

```typescript
public readonly idInput: string;
```

- *Type:* string

---

##### `likeInput`<sup>Optional</sup> <a name="likeInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput"></a>

```typescript
public readonly likeInput: string;
```

- *Type:* string

---

##### `withDescribeInput`<sup>Optional</sup> <a name="withDescribeInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput"></a>

```typescript
public readonly withDescribeInput: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

##### `like`<sup>Required</sup> <a name="like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like"></a>

```typescript
public readonly like: string;
```

- *Type:* string

---

##### `withDescribe`<sup>Required</sup> <a name="withDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe"></a>

```typescript
public readonly withDescribe: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType">tfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType"></a>

```typescript
public readonly tfResourceType: string;
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### DataSnowflakeNotificationIntegrationsConfig <a name="DataSnowflakeNotificationIntegrationsConfig" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

const dataSnowflakeNotificationIntegrationsConfig: dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn">dependsOn</a></code> | <code>cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id">id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id \| DataSnowflakeNotificationIntegrations#id}. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like">like</a></code> | <code>string</code> | Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`). |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe">withDescribe</a></code> | <code>boolean \| cdktn.IResolvable</code> | (Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn"></a>

```typescript
public readonly dependsOn: ITerraformDependable[];
```

- *Type:* cdktn.ITerraformDependable[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id | DataSnowflakeNotificationIntegrations#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `like`<sup>Optional</sup> <a name="like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like"></a>

```typescript
public readonly like: string;
```

- *Type:* string

Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#like | DataSnowflakeNotificationIntegrations#like}

---

##### `withDescribe`<sup>Optional</sup> <a name="withDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe"></a>

```typescript
public readonly withDescribe: boolean | IResolvable;
```

- *Type:* boolean | cdktn.IResolvable

(Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS.

The output of describe is saved to the describe_output field. By default this value is set to true.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#with_describe | DataSnowflakeNotificationIntegrations#with_describe}

---

### DataSnowflakeNotificationIntegrationsNotificationIntegrations <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

const dataSnowflakeNotificationIntegrationsNotificationIntegrations: dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations = { ... }
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

const dataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput: dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput = { ... }
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

const dataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues: dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues = { ... }
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

const dataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput: dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput = { ... }
```


## Classes <a name="Classes" id="Classes"></a>

### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

new dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get"></a>

```typescript
public get(index: number): DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

new dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active">active</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients">allowedRecipients</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId">awsSnsExternalId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn">awsSnsIamUserArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn">awsSnsRoleArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl">azureConsentUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint">azureEventGridTopicEndpoint</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName">azureMultiTenantAppName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients">defaultRecipients</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject">defaultSubject</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount">gcpPubsubServiceAccount</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName">gcpPubsubTopicName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id">id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider">notificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues">queues</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint">usePrivatelinkEndpoint</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate">webhookBodyTemplate</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret">webhookSecret</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active"></a>

```typescript
public readonly active: string;
```

- *Type:* string

---

##### `allowedRecipients`<sup>Required</sup> <a name="allowedRecipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients"></a>

```typescript
public readonly allowedRecipients: string[];
```

- *Type:* string[]

---

##### `awsSnsExternalId`<sup>Required</sup> <a name="awsSnsExternalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId"></a>

```typescript
public readonly awsSnsExternalId: string;
```

- *Type:* string

---

##### `awsSnsIamUserArn`<sup>Required</sup> <a name="awsSnsIamUserArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn"></a>

```typescript
public readonly awsSnsIamUserArn: string;
```

- *Type:* string

---

##### `awsSnsRoleArn`<sup>Required</sup> <a name="awsSnsRoleArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn"></a>

```typescript
public readonly awsSnsRoleArn: string;
```

- *Type:* string

---

##### `awsSnsTopicArn`<sup>Required</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn"></a>

```typescript
public readonly awsSnsTopicArn: string;
```

- *Type:* string

---

##### `azureConsentUrl`<sup>Required</sup> <a name="azureConsentUrl" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl"></a>

```typescript
public readonly azureConsentUrl: string;
```

- *Type:* string

---

##### `azureEventGridTopicEndpoint`<sup>Required</sup> <a name="azureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint"></a>

```typescript
public readonly azureEventGridTopicEndpoint: string;
```

- *Type:* string

---

##### `azureMultiTenantAppName`<sup>Required</sup> <a name="azureMultiTenantAppName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```typescript
public readonly azureMultiTenantAppName: string;
```

- *Type:* string

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri"></a>

```typescript
public readonly azureStorageQueuePrimaryUri: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `defaultRecipients`<sup>Required</sup> <a name="defaultRecipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients"></a>

```typescript
public readonly defaultRecipients: string[];
```

- *Type:* string[]

---

##### `defaultSubject`<sup>Required</sup> <a name="defaultSubject" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject"></a>

```typescript
public readonly defaultSubject: string;
```

- *Type:* string

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled"></a>

```typescript
public readonly enabled: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `gcpPubsubServiceAccount`<sup>Required</sup> <a name="gcpPubsubServiceAccount" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```typescript
public readonly gcpPubsubServiceAccount: string;
```

- *Type:* string

---

##### `gcpPubsubSubscriptionName`<sup>Required</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName"></a>

```typescript
public readonly gcpPubsubSubscriptionName: string;
```

- *Type:* string

---

##### `gcpPubsubTopicName`<sup>Required</sup> <a name="gcpPubsubTopicName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName"></a>

```typescript
public readonly gcpPubsubTopicName: string;
```

- *Type:* string

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider"></a>

```typescript
public readonly notificationProvider: string;
```

- *Type:* string

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues"></a>

```typescript
public readonly queues: DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a>

---

##### `usePrivatelinkEndpoint`<sup>Required</sup> <a name="usePrivatelinkEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint"></a>

```typescript
public readonly usePrivatelinkEndpoint: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `webhookBodyTemplate`<sup>Required</sup> <a name="webhookBodyTemplate" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate"></a>

```typescript
public readonly webhookBodyTemplate: string;
```

- *Type:* string

---

##### `webhookSecret`<sup>Required</sup> <a name="webhookSecret" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret"></a>

```typescript
public readonly webhookSecret: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

new dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get"></a>

```typescript
public get(index: number): DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

new dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl">azureConsentUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName">azureMultiTenantAppName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId">azureTenantId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount">gcpPubsubServiceAccount</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider">notificationProvider</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint">usePrivatelinkEndpoint</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `awsSnsTopicArn`<sup>Required</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn"></a>

```typescript
public readonly awsSnsTopicArn: string;
```

- *Type:* string

---

##### `azureConsentUrl`<sup>Required</sup> <a name="azureConsentUrl" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl"></a>

```typescript
public readonly azureConsentUrl: string;
```

- *Type:* string

---

##### `azureMultiTenantAppName`<sup>Required</sup> <a name="azureMultiTenantAppName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName"></a>

```typescript
public readonly azureMultiTenantAppName: string;
```

- *Type:* string

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```typescript
public readonly azureStorageQueuePrimaryUri: string;
```

- *Type:* string

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId"></a>

```typescript
public readonly azureTenantId: string;
```

- *Type:* string

---

##### `gcpPubsubServiceAccount`<sup>Required</sup> <a name="gcpPubsubServiceAccount" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount"></a>

```typescript
public readonly gcpPubsubServiceAccount: string;
```

- *Type:* string

---

##### `gcpPubsubSubscriptionName`<sup>Required</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```typescript
public readonly gcpPubsubSubscriptionName: string;
```

- *Type:* string

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider"></a>

```typescript
public readonly notificationProvider: string;
```

- *Type:* string

---

##### `usePrivatelinkEndpoint`<sup>Required</sup> <a name="usePrivatelinkEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint"></a>

```typescript
public readonly usePrivatelinkEndpoint: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

new dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get"></a>

```typescript
public get(index: number): DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

new dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput">describeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput">showOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `describeOutput`<sup>Required</sup> <a name="describeOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput"></a>

```typescript
public readonly describeOutput: DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a>

---

##### `showOutput`<sup>Required</sup> <a name="showOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput"></a>

```typescript
public readonly showOutput: DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a>

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: DataSnowflakeNotificationIntegrationsNotificationIntegrations;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

new dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get"></a>

```typescript
public get(index: number): DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer"></a>

```typescript
import { dataSnowflakeNotificationIntegrations } from '@cdktn/provider-snowflake'

new dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category">category</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment">comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn">createdOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction">direction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled">enabled</a></code> | <code>cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name">name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type">type</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category"></a>

```typescript
public readonly category: string;
```

- *Type:* string

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment"></a>

```typescript
public readonly comment: string;
```

- *Type:* string

---

##### `createdOn`<sup>Required</sup> <a name="createdOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn"></a>

```typescript
public readonly createdOn: string;
```

- *Type:* string

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction"></a>

```typescript
public readonly direction: string;
```

- *Type:* string

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled"></a>

```typescript
public readonly enabled: IResolvable;
```

- *Type:* cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name"></a>

```typescript
public readonly name: string;
```

- *Type:* string

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type"></a>

```typescript
public readonly type: string;
```

- *Type:* string

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a>

---



