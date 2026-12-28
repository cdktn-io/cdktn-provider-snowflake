# `dataSnowflakeSystemGetSnowflakeEgressIpRanges` Submodule <a name="`dataSnowflakeSystemGetSnowflakeEgressIpRanges` Submodule" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### DataSnowflakeSystemGetSnowflakeEgressIpRanges <a name="DataSnowflakeSystemGetSnowflakeEgressIpRanges" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges"></a>

- *Implements:* constructs.IConstruct, constructs.IDependable, cdktn.ITerraformResource, cdktn.ITerraformDependable, cdktn.ITerraformAddressable, cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/system_get_snowflake_egress_ip_ranges | snowflake_system_get_snowflake_egress_ip_ranges}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer"></a>

```typescript
import { dataSnowflakeSystemGetSnowflakeEgressIpRanges } from '@cdktn/provider-snowflake'

new dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges(scope: Construct, id: string, config?: DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.scope">scope</a></code> | <code>constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.id">id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig">DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Optional</sup> <a name="config" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig">DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toString">toString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.with">with</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addOverride">addOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.overrideLogicalId">overrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.resetOverrideLogicalId">resetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toHclTerraform">toHclTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toMetadata">toMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toTerraform">toTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addDependsOn">addDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.instanceFqn">instanceFqn</a></code> | Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.resetId">resetId</a></code> | *No description.* |

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toString"></a>

```typescript
public toString(): string
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.with"></a>

```typescript
public with(mixins: ...IMixin[]): IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.with.parameter.mixins"></a>

- *Type:* ...constructs.IMixin[]

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addOverride"></a>

```typescript
public addOverride(path: string, value: any): void
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addOverride.parameter.path"></a>

- *Type:* string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addOverride.parameter.value"></a>

- *Type:* any

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.overrideLogicalId"></a>

```typescript
public overrideLogicalId(newLogicalId: string): void
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.resetOverrideLogicalId"></a>

```typescript
public resetOverrideLogicalId(): void
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toHclTerraform"></a>

```typescript
public toHclTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toMetadata"></a>

```typescript
public toMetadata(): any
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.toTerraform"></a>

```typescript
public toTerraform(): any
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addDependsOn"></a>

```typescript
public addDependsOn(dependency: ITerraformDependable): void
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.addDependsOn.parameter.dependency"></a>

- *Type:* cdktn.ITerraformDependable

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.instanceFqn"></a>

```typescript
public instanceFqn(key: string | number): string
```

Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.instanceFqn.parameter.key"></a>

- *Type:* string | number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `data.type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `resetId` <a name="resetId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.resetId"></a>

```typescript
public resetId(): void
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isConstruct">isConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformElement">isTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformDataSource">isTerraformDataSource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport">generateConfigForImport</a></code> | Generates CDKTN code for importing a DataSnowflakeSystemGetSnowflakeEgressIpRanges resource upon running "cdktn plan <stack-name>". |

---

##### `isConstruct` <a name="isConstruct" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isConstruct"></a>

```typescript
import { dataSnowflakeSystemGetSnowflakeEgressIpRanges } from '@cdktn/provider-snowflake'

dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isConstruct(x: any)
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

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isConstruct.parameter.x"></a>

- *Type:* any

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformElement"></a>

```typescript
import { dataSnowflakeSystemGetSnowflakeEgressIpRanges } from '@cdktn/provider-snowflake'

dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformElement(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformElement.parameter.x"></a>

- *Type:* any

---

##### `isTerraformDataSource` <a name="isTerraformDataSource" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformDataSource"></a>

```typescript
import { dataSnowflakeSystemGetSnowflakeEgressIpRanges } from '@cdktn/provider-snowflake'

dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformDataSource(x: any)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.isTerraformDataSource.parameter.x"></a>

- *Type:* any

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport"></a>

```typescript
import { dataSnowflakeSystemGetSnowflakeEgressIpRanges } from '@cdktn/provider-snowflake'

dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport(scope: Construct, importToId: string, importFromId: string, provider?: TerraformProvider)
```

Generates CDKTN code for importing a DataSnowflakeSystemGetSnowflakeEgressIpRanges resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport.parameter.scope"></a>

- *Type:* constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the DataSnowflakeSystemGetSnowflakeEgressIpRanges to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing DataSnowflakeSystemGetSnowflakeEgressIpRanges that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/system_get_snowflake_egress_ip_ranges#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.generateConfigForImport.parameter.provider"></a>

- *Type:* cdktn.TerraformProvider

? Optional instance of the provider where the DataSnowflakeSystemGetSnowflakeEgressIpRanges to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.node">node</a></code> | <code>constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.cdktfStack">cdktfStack</a></code> | <code>cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>{[ key: string ]: any}</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformResourceType">terraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.dependsOn">dependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.ipRanges">ipRanges</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList">DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.idInput">idInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.id">id</a></code> | <code>string</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.node"></a>

```typescript
public readonly node: Node;
```

- *Type:* constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.cdktfStack"></a>

```typescript
public readonly cdktfStack: TerraformStack;
```

- *Type:* cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.friendlyUniqueId"></a>

```typescript
public readonly friendlyUniqueId: string;
```

- *Type:* string

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformMetaArguments"></a>

```typescript
public readonly terraformMetaArguments: {[ key: string ]: any};
```

- *Type:* {[ key: string ]: any}

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformResourceType"></a>

```typescript
public readonly terraformResourceType: string;
```

- *Type:* string

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.terraformGeneratorMetadata"></a>

```typescript
public readonly terraformGeneratorMetadata: TerraformProviderGeneratorMetadata;
```

- *Type:* cdktn.TerraformProviderGeneratorMetadata

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.dependsOn"></a>

```typescript
public readonly dependsOn: string[];
```

- *Type:* string[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `ipRanges`<sup>Required</sup> <a name="ipRanges" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.ipRanges"></a>

```typescript
public readonly ipRanges: DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList">DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList</a>

---

##### `idInput`<sup>Optional</sup> <a name="idInput" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.idInput"></a>

```typescript
public readonly idInput: string;
```

- *Type:* string

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.tfResourceType">tfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRanges.property.tfResourceType"></a>

```typescript
public readonly tfResourceType: string;
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig <a name="DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.Initializer"></a>

```typescript
import { dataSnowflakeSystemGetSnowflakeEgressIpRanges } from '@cdktn/provider-snowflake'

const dataSnowflakeSystemGetSnowflakeEgressIpRangesConfig: dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig = { ... }
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.connection">connection</a></code> | <code>cdktn.SSHProvisionerConnection \| cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.count">count</a></code> | <code>number \| cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.dependsOn">dependsOn</a></code> | <code>cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.forEach">forEach</a></code> | <code>cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.lifecycle">lifecycle</a></code> | <code>cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.provider">provider</a></code> | <code>cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.provisioners">provisioners</a></code> | <code>cdktn.FileProvisioner \| cdktn.LocalExecProvisioner \| cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.id">id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/system_get_snowflake_egress_ip_ranges#id \| DataSnowflakeSystemGetSnowflakeEgressIpRanges#id}. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.connection"></a>

```typescript
public readonly connection: SSHProvisionerConnection | WinrmProvisionerConnection;
```

- *Type:* cdktn.SSHProvisionerConnection | cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.count"></a>

```typescript
public readonly count: number | TerraformCount;
```

- *Type:* number | cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.dependsOn"></a>

```typescript
public readonly dependsOn: ITerraformDependable[];
```

- *Type:* cdktn.ITerraformDependable[]

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.forEach"></a>

```typescript
public readonly forEach: ITerraformIterator;
```

- *Type:* cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.lifecycle"></a>

```typescript
public readonly lifecycle: TerraformResourceLifecycle;
```

- *Type:* cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.provider"></a>

```typescript
public readonly provider: TerraformProvider;
```

- *Type:* cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.provisioners"></a>

```typescript
public readonly provisioners: (FileProvisioner | LocalExecProvisioner | RemoteExecProvisioner)[];
```

- *Type:* cdktn.FileProvisioner | cdktn.LocalExecProvisioner | cdktn.RemoteExecProvisioner[]

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesConfig.property.id"></a>

```typescript
public readonly id: string;
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/system_get_snowflake_egress_ip_ranges#id | DataSnowflakeSystemGetSnowflakeEgressIpRanges#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

### DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges <a name="DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges.Initializer"></a>

```typescript
import { dataSnowflakeSystemGetSnowflakeEgressIpRanges } from '@cdktn/provider-snowflake'

const dataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges: dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges = { ... }
```


## Classes <a name="Classes" id="Classes"></a>

### DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList <a name="DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList"></a>

- *Implements:* cdktn.ITerraformAddressable, cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer"></a>

```typescript
import { dataSnowflakeSystemGetSnowflakeEgressIpRanges } from '@cdktn/provider-snowflake'

new dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList(terraformResource: IInterpolatingParent, terraformAttribute: string, wrapsSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.Initializer.parameter.wrapsSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.allWithMapKey">allWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.toString">toString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.get">get</a></code> | *No description.* |

---

##### `allWithMapKey` <a name="allWithMapKey" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.allWithMapKey"></a>

```typescript
public allWithMapKey(mapKeyAttributeName: string): DynamicListTerraformIterator
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.get"></a>

```typescript
public get(index: number): DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.get.parameter.index"></a>

- *Type:* number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesList.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---


### DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference <a name="DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference"></a>

- *Implements:* cdktn.IInterpolatingParent, cdktn.IResolvable, cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer"></a>

```typescript
import { dataSnowflakeSystemGetSnowflakeEgressIpRanges } from '@cdktn/provider-snowflake'

new dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference(terraformResource: IInterpolatingParent, terraformAttribute: string, complexObjectIndex: number, complexObjectIsFromSet: boolean)
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* boolean

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.computeFqn">computeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getAnyMapAttribute">getAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanAttribute">getBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanMapAttribute">getBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getListAttribute">getListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberAttribute">getNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberListAttribute">getNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberMapAttribute">getNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringAttribute">getStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringMapAttribute">getStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.interpolationForAttribute">interpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.resolve">resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.toString">toString</a></code> | Return a string representation of this resolvable object. |

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.computeFqn"></a>

```typescript
public computeFqn(): string
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getAnyMapAttribute"></a>

```typescript
public getAnyMapAttribute(terraformAttribute: string): {[ key: string ]: any}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanAttribute"></a>

```typescript
public getBooleanAttribute(terraformAttribute: string): IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanMapAttribute"></a>

```typescript
public getBooleanMapAttribute(terraformAttribute: string): {[ key: string ]: boolean}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getListAttribute"></a>

```typescript
public getListAttribute(terraformAttribute: string): string[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberAttribute"></a>

```typescript
public getNumberAttribute(terraformAttribute: string): number
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberListAttribute"></a>

```typescript
public getNumberListAttribute(terraformAttribute: string): number[]
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberMapAttribute"></a>

```typescript
public getNumberMapAttribute(terraformAttribute: string): {[ key: string ]: number}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringAttribute"></a>

```typescript
public getStringAttribute(terraformAttribute: string): string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringMapAttribute"></a>

```typescript
public getStringMapAttribute(terraformAttribute: string): {[ key: string ]: string}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.interpolationForAttribute"></a>

```typescript
public interpolationForAttribute(property: string): IResolvable
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.resolve"></a>

```typescript
public resolve(_context: IResolveContext): any
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.resolve.parameter._context"></a>

- *Type:* cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.toString"></a>

```typescript
public toString(): string
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.creationStack">creationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.fqn">fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.effective">effective</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.expires">expires</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.ipv4Prefix">ipv4Prefix</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.published">published</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.usage">usage</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges">DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.creationStack"></a>

```typescript
public readonly creationStack: string[];
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.fqn"></a>

```typescript
public readonly fqn: string;
```

- *Type:* string

---

##### `effective`<sup>Required</sup> <a name="effective" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.effective"></a>

```typescript
public readonly effective: string;
```

- *Type:* string

---

##### `expires`<sup>Required</sup> <a name="expires" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.expires"></a>

```typescript
public readonly expires: string;
```

- *Type:* string

---

##### `ipv4Prefix`<sup>Required</sup> <a name="ipv4Prefix" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.ipv4Prefix"></a>

```typescript
public readonly ipv4Prefix: string;
```

- *Type:* string

---

##### `published`<sup>Required</sup> <a name="published" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.published"></a>

```typescript
public readonly published: string;
```

- *Type:* string

---

##### `usage`<sup>Required</sup> <a name="usage" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.usage"></a>

```typescript
public readonly usage: string[];
```

- *Type:* string[]

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRangesOutputReference.property.internalValue"></a>

```typescript
public readonly internalValue: DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges;
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeSystemGetSnowflakeEgressIpRanges.DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges">DataSnowflakeSystemGetSnowflakeEgressIpRangesIpRanges</a>

---



