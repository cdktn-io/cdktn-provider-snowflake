# `dataSnowflakeNotificationIntegrations` Submodule <a name="`dataSnowflakeNotificationIntegrations` Submodule" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### DataSnowflakeNotificationIntegrations <a name="DataSnowflakeNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations"></a>

- *Implements:* software.constructs.IConstruct, software.constructs.IDependable, io.cdktn.cdktn.ITerraformResource, io.cdktn.cdktn.ITerraformDependable, io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations | snowflake_notification_integrations}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrations;

DataSnowflakeNotificationIntegrations.Builder.create(Construct scope, java.lang.String id)
//  .connection(SSHProvisionerConnection|WinrmProvisionerConnection)
//  .count(java.lang.Number|TerraformCount)
//  .dependsOn(java.util.List<ITerraformDependable>)
//  .forEach(ITerraformIterator)
//  .lifecycle(TerraformResourceLifecycle)
//  .provider(TerraformProvider)
//  .provisioners(java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner>)
//  .id(java.lang.String)
//  .like(java.lang.String)
//  .withDescribe(java.lang.Boolean|IResolvable)
    .build();
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope">scope</a></code> | <code>software.constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id">id</a></code> | <code>java.lang.String</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.connection">connection</a></code> | <code>io.cdktn.cdktn.SSHProvisionerConnection\|io.cdktn.cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.count">count</a></code> | <code>java.lang.Number\|io.cdktn.cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.dependsOn">dependsOn</a></code> | <code>java.util.List<io.cdktn.cdktn.ITerraformDependable></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.forEach">forEach</a></code> | <code>io.cdktn.cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.lifecycle">lifecycle</a></code> | <code>io.cdktn.cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.provider">provider</a></code> | <code>io.cdktn.cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.provisioners">provisioners</a></code> | <code>java.util.List<io.cdktn.cdktn.FileProvisioner\|io.cdktn.cdktn.LocalExecProvisioner\|io.cdktn.cdktn.RemoteExecProvisioner></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id">id</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id \| DataSnowflakeNotificationIntegrations#id}. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.like">like</a></code> | <code>java.lang.String</code> | Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`). |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.withDescribe">withDescribe</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | (Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS. |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.scope"></a>

- *Type:* software.constructs.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id"></a>

- *Type:* java.lang.String

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.connection"></a>

- *Type:* io.cdktn.cdktn.SSHProvisionerConnection|io.cdktn.cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.count"></a>

- *Type:* java.lang.Number|io.cdktn.cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.dependsOn"></a>

- *Type:* java.util.List<io.cdktn.cdktn.ITerraformDependable>

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.forEach"></a>

- *Type:* io.cdktn.cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.lifecycle"></a>

- *Type:* io.cdktn.cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.provider"></a>

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.provisioners"></a>

- *Type:* java.util.List<io.cdktn.cdktn.FileProvisioner|io.cdktn.cdktn.LocalExecProvisioner|io.cdktn.cdktn.RemoteExecProvisioner>

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.id"></a>

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id | DataSnowflakeNotificationIntegrations#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `like`<sup>Optional</sup> <a name="like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.like"></a>

- *Type:* java.lang.String

Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#like | DataSnowflakeNotificationIntegrations#like}

---

##### `withDescribe`<sup>Optional</sup> <a name="withDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.Initializer.parameter.withDescribe"></a>

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

(Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS.

The output of describe is saved to the describe_output field. By default this value is set to true.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#with_describe | DataSnowflakeNotificationIntegrations#with_describe}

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

```java
public java.lang.String toString()
```

Returns a string representation of this construct.

##### `with` <a name="with" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with"></a>

```java
public IConstruct with(IMixin... mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.with.parameter.mixins"></a>

- *Type:* software.constructs.IMixin...

The mixins to apply.

---

##### `addOverride` <a name="addOverride" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride"></a>

```java
public void addOverride(java.lang.String path, java.lang.Object value)
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.path"></a>

- *Type:* java.lang.String

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addOverride.parameter.value"></a>

- *Type:* java.lang.Object

---

##### `overrideLogicalId` <a name="overrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId"></a>

```java
public void overrideLogicalId(java.lang.String newLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* java.lang.String

The new logical ID to use for this stack element.

---

##### `resetOverrideLogicalId` <a name="resetOverrideLogicalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetOverrideLogicalId"></a>

```java
public void resetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `toHclTerraform` <a name="toHclTerraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toHclTerraform"></a>

```java
public java.lang.Object toHclTerraform()
```

Adds this resource to the terraform JSON output.

##### `toMetadata` <a name="toMetadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toMetadata"></a>

```java
public java.lang.Object toMetadata()
```

##### `toTerraform` <a name="toTerraform" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.toTerraform"></a>

```java
public java.lang.Object toTerraform()
```

Adds this resource to the terraform JSON output.

##### `addDependsOn` <a name="addDependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn"></a>

```java
public void addDependsOn(ITerraformDependable dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.addDependsOn.parameter.dependency"></a>

- *Type:* io.cdktn.cdktn.ITerraformDependable

---

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `instanceFqn` <a name="instanceFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn"></a>

```java
public java.lang.String instanceFqn(java.lang.String|java.lang.Number key)
```

Address of one instance of this data source when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `data.type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `data.type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.instanceFqn.parameter.key"></a>

- *Type:* java.lang.String|java.lang.Number

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `data.type.id[<expression>]`

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `resetId` <a name="resetId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetId"></a>

```java
public void resetId()
```

##### `resetLike` <a name="resetLike" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetLike"></a>

```java
public void resetLike()
```

##### `resetWithDescribe` <a name="resetWithDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.resetWithDescribe"></a>

```java
public void resetWithDescribe()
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

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrations;

DataSnowflakeNotificationIntegrations.isConstruct(java.lang.Object x)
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

- *Type:* java.lang.Object

Any object.

---

##### `isTerraformElement` <a name="isTerraformElement" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrations;

DataSnowflakeNotificationIntegrations.isTerraformElement(java.lang.Object x)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformElement.parameter.x"></a>

- *Type:* java.lang.Object

---

##### `isTerraformDataSource` <a name="isTerraformDataSource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrations;

DataSnowflakeNotificationIntegrations.isTerraformDataSource(java.lang.Object x)
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.isTerraformDataSource.parameter.x"></a>

- *Type:* java.lang.Object

---

##### `generateConfigForImport` <a name="generateConfigForImport" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrations;

DataSnowflakeNotificationIntegrations.generateConfigForImport(Construct scope, java.lang.String importToId, java.lang.String importFromId),DataSnowflakeNotificationIntegrations.generateConfigForImport(Construct scope, java.lang.String importToId, java.lang.String importFromId, TerraformProvider provider)
```

Generates CDKTN code for importing a DataSnowflakeNotificationIntegrations resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.scope"></a>

- *Type:* software.constructs.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importToId"></a>

- *Type:* java.lang.String

The construct id used in the generated config for the DataSnowflakeNotificationIntegrations to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.importFromId"></a>

- *Type:* java.lang.String

The id of the existing DataSnowflakeNotificationIntegrations that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.generateConfigForImport.parameter.provider"></a>

- *Type:* io.cdktn.cdktn.TerraformProvider

? Optional instance of the provider where the DataSnowflakeNotificationIntegrations to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node">node</a></code> | <code>software.constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack">cdktfStack</a></code> | <code>io.cdktn.cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId">friendlyUniqueId</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments">terraformMetaArguments</a></code> | <code>java.util.Map<java.lang.String, java.lang.Object></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType">terraformResourceType</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata">terraformGeneratorMetadata</a></code> | <code>io.cdktn.cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count">count</a></code> | <code>java.lang.Number\|io.cdktn.cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn">dependsOn</a></code> | <code>java.util.List<java.lang.String></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach">forEach</a></code> | <code>io.cdktn.cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle">lifecycle</a></code> | <code>io.cdktn.cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider">provider</a></code> | <code>io.cdktn.cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations">notificationIntegrations</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput">idInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput">likeInput</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput">withDescribeInput</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id">id</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like">like</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe">withDescribe</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | *No description.* |

---

##### `node`<sup>Required</sup> <a name="node" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.node"></a>

```java
public Node getNode();
```

- *Type:* software.constructs.Node

The tree node.

---

##### `cdktfStack`<sup>Required</sup> <a name="cdktfStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.cdktfStack"></a>

```java
public TerraformStack getCdktfStack();
```

- *Type:* io.cdktn.cdktn.TerraformStack

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `friendlyUniqueId`<sup>Required</sup> <a name="friendlyUniqueId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.friendlyUniqueId"></a>

```java
public java.lang.String getFriendlyUniqueId();
```

- *Type:* java.lang.String

---

##### `terraformMetaArguments`<sup>Required</sup> <a name="terraformMetaArguments" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformMetaArguments"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getTerraformMetaArguments();
```

- *Type:* java.util.Map<java.lang.String, java.lang.Object>

---

##### `terraformResourceType`<sup>Required</sup> <a name="terraformResourceType" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformResourceType"></a>

```java
public java.lang.String getTerraformResourceType();
```

- *Type:* java.lang.String

---

##### `terraformGeneratorMetadata`<sup>Optional</sup> <a name="terraformGeneratorMetadata" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.terraformGeneratorMetadata"></a>

```java
public TerraformProviderGeneratorMetadata getTerraformGeneratorMetadata();
```

- *Type:* io.cdktn.cdktn.TerraformProviderGeneratorMetadata

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.count"></a>

```java
public java.lang.Number|TerraformCount getCount();
```

- *Type:* java.lang.Number|io.cdktn.cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.dependsOn"></a>

```java
public java.util.List<java.lang.String> getDependsOn();
```

- *Type:* java.util.List<java.lang.String>

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.forEach"></a>

```java
public ITerraformIterator getForEach();
```

- *Type:* io.cdktn.cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.lifecycle"></a>

```java
public TerraformResourceLifecycle getLifecycle();
```

- *Type:* io.cdktn.cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.provider"></a>

```java
public TerraformProvider getProvider();
```

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `notificationIntegrations`<sup>Required</sup> <a name="notificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.notificationIntegrations"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsList getNotificationIntegrations();
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsList</a>

---

##### `idInput`<sup>Optional</sup> <a name="idInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.idInput"></a>

```java
public java.lang.String getIdInput();
```

- *Type:* java.lang.String

---

##### `likeInput`<sup>Optional</sup> <a name="likeInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.likeInput"></a>

```java
public java.lang.String getLikeInput();
```

- *Type:* java.lang.String

---

##### `withDescribeInput`<sup>Optional</sup> <a name="withDescribeInput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribeInput"></a>

```java
public java.lang.Boolean|IResolvable getWithDescribeInput();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

---

##### `like`<sup>Required</sup> <a name="like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.like"></a>

```java
public java.lang.String getLike();
```

- *Type:* java.lang.String

---

##### `withDescribe`<sup>Required</sup> <a name="withDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.withDescribe"></a>

```java
public java.lang.Boolean|IResolvable getWithDescribe();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType">tfResourceType</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `tfResourceType`<sup>Required</sup> <a name="tfResourceType" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrations.property.tfResourceType"></a>

```java
public java.lang.String getTfResourceType();
```

- *Type:* java.lang.String

---

## Structs <a name="Structs" id="Structs"></a>

### DataSnowflakeNotificationIntegrationsConfig <a name="DataSnowflakeNotificationIntegrationsConfig" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsConfig;

DataSnowflakeNotificationIntegrationsConfig.builder()
//  .connection(SSHProvisionerConnection|WinrmProvisionerConnection)
//  .count(java.lang.Number|TerraformCount)
//  .dependsOn(java.util.List<ITerraformDependable>)
//  .forEach(ITerraformIterator)
//  .lifecycle(TerraformResourceLifecycle)
//  .provider(TerraformProvider)
//  .provisioners(java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner>)
//  .id(java.lang.String)
//  .like(java.lang.String)
//  .withDescribe(java.lang.Boolean|IResolvable)
    .build();
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection">connection</a></code> | <code>io.cdktn.cdktn.SSHProvisionerConnection\|io.cdktn.cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count">count</a></code> | <code>java.lang.Number\|io.cdktn.cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn">dependsOn</a></code> | <code>java.util.List<io.cdktn.cdktn.ITerraformDependable></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach">forEach</a></code> | <code>io.cdktn.cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle">lifecycle</a></code> | <code>io.cdktn.cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider">provider</a></code> | <code>io.cdktn.cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners">provisioners</a></code> | <code>java.util.List<io.cdktn.cdktn.FileProvisioner\|io.cdktn.cdktn.LocalExecProvisioner\|io.cdktn.cdktn.RemoteExecProvisioner></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id">id</a></code> | <code>java.lang.String</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id \| DataSnowflakeNotificationIntegrations#id}. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like">like</a></code> | <code>java.lang.String</code> | Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`). |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe">withDescribe</a></code> | <code>java.lang.Boolean\|io.cdktn.cdktn.IResolvable</code> | (Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS. |

---

##### `connection`<sup>Optional</sup> <a name="connection" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.connection"></a>

```java
public SSHProvisionerConnection|WinrmProvisionerConnection getConnection();
```

- *Type:* io.cdktn.cdktn.SSHProvisionerConnection|io.cdktn.cdktn.WinrmProvisionerConnection

---

##### `count`<sup>Optional</sup> <a name="count" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.count"></a>

```java
public java.lang.Number|TerraformCount getCount();
```

- *Type:* java.lang.Number|io.cdktn.cdktn.TerraformCount

---

##### `dependsOn`<sup>Optional</sup> <a name="dependsOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.dependsOn"></a>

```java
public java.util.List<ITerraformDependable> getDependsOn();
```

- *Type:* java.util.List<io.cdktn.cdktn.ITerraformDependable>

---

##### `forEach`<sup>Optional</sup> <a name="forEach" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.forEach"></a>

```java
public ITerraformIterator getForEach();
```

- *Type:* io.cdktn.cdktn.ITerraformIterator

---

##### `lifecycle`<sup>Optional</sup> <a name="lifecycle" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.lifecycle"></a>

```java
public TerraformResourceLifecycle getLifecycle();
```

- *Type:* io.cdktn.cdktn.TerraformResourceLifecycle

---

##### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provider"></a>

```java
public TerraformProvider getProvider();
```

- *Type:* io.cdktn.cdktn.TerraformProvider

---

##### `provisioners`<sup>Optional</sup> <a name="provisioners" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.provisioners"></a>

```java
public java.util.List<FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner> getProvisioners();
```

- *Type:* java.util.List<io.cdktn.cdktn.FileProvisioner|io.cdktn.cdktn.LocalExecProvisioner|io.cdktn.cdktn.RemoteExecProvisioner>

---

##### `id`<sup>Optional</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#id | DataSnowflakeNotificationIntegrations#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `like`<sup>Optional</sup> <a name="like" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.like"></a>

```java
public java.lang.String getLike();
```

- *Type:* java.lang.String

Filters the output with **case-insensitive** pattern, with support for SQL wildcard characters (`%` and `_`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#like | DataSnowflakeNotificationIntegrations#like}

---

##### `withDescribe`<sup>Optional</sup> <a name="withDescribe" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsConfig.property.withDescribe"></a>

```java
public java.lang.Boolean|IResolvable getWithDescribe();
```

- *Type:* java.lang.Boolean|io.cdktn.cdktn.IResolvable

(Default: `true`) Runs DESC NOTIFICATION INTEGRATION for each notification integration returned by SHOW NOTIFICATION INTEGRATIONS.

The output of describe is saved to the describe_output field. By default this value is set to true.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/data-sources/notification_integrations#with_describe | DataSnowflakeNotificationIntegrations#with_describe}

---

### DataSnowflakeNotificationIntegrationsNotificationIntegrations <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrations" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations;

DataSnowflakeNotificationIntegrationsNotificationIntegrations.builder()
    .build();
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput;

DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput.builder()
    .build();
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues;

DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues.builder()
    .build();
```


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput;

DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput.builder()
    .build();
```


## Classes <a name="Classes" id="Classes"></a>

### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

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

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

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

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active">active</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients">allowedRecipients</a></code> | <code>java.util.List<java.lang.String></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId">awsSnsExternalId</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn">awsSnsIamUserArn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn">awsSnsRoleArn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl">azureConsentUrl</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint">azureEventGridTopicEndpoint</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName">azureMultiTenantAppName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment">comment</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients">defaultRecipients</a></code> | <code>java.util.List<java.lang.String></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject">defaultSubject</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction">direction</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled">enabled</a></code> | <code>io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount">gcpPubsubServiceAccount</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName">gcpPubsubTopicName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id">id</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider">notificationProvider</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues">queues</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint">usePrivatelinkEndpoint</a></code> | <code>io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate">webhookBodyTemplate</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret">webhookSecret</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `active`<sup>Required</sup> <a name="active" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.active"></a>

```java
public java.lang.String getActive();
```

- *Type:* java.lang.String

---

##### `allowedRecipients`<sup>Required</sup> <a name="allowedRecipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.allowedRecipients"></a>

```java
public java.util.List<java.lang.String> getAllowedRecipients();
```

- *Type:* java.util.List<java.lang.String>

---

##### `awsSnsExternalId`<sup>Required</sup> <a name="awsSnsExternalId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsExternalId"></a>

```java
public java.lang.String getAwsSnsExternalId();
```

- *Type:* java.lang.String

---

##### `awsSnsIamUserArn`<sup>Required</sup> <a name="awsSnsIamUserArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsIamUserArn"></a>

```java
public java.lang.String getAwsSnsIamUserArn();
```

- *Type:* java.lang.String

---

##### `awsSnsRoleArn`<sup>Required</sup> <a name="awsSnsRoleArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsRoleArn"></a>

```java
public java.lang.String getAwsSnsRoleArn();
```

- *Type:* java.lang.String

---

##### `awsSnsTopicArn`<sup>Required</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.awsSnsTopicArn"></a>

```java
public java.lang.String getAwsSnsTopicArn();
```

- *Type:* java.lang.String

---

##### `azureConsentUrl`<sup>Required</sup> <a name="azureConsentUrl" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureConsentUrl"></a>

```java
public java.lang.String getAzureConsentUrl();
```

- *Type:* java.lang.String

---

##### `azureEventGridTopicEndpoint`<sup>Required</sup> <a name="azureEventGridTopicEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureEventGridTopicEndpoint"></a>

```java
public java.lang.String getAzureEventGridTopicEndpoint();
```

- *Type:* java.lang.String

---

##### `azureMultiTenantAppName`<sup>Required</sup> <a name="azureMultiTenantAppName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureMultiTenantAppName"></a>

```java
public java.lang.String getAzureMultiTenantAppName();
```

- *Type:* java.lang.String

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.azureStorageQueuePrimaryUri"></a>

```java
public java.lang.String getAzureStorageQueuePrimaryUri();
```

- *Type:* java.lang.String

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

---

##### `defaultRecipients`<sup>Required</sup> <a name="defaultRecipients" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultRecipients"></a>

```java
public java.util.List<java.lang.String> getDefaultRecipients();
```

- *Type:* java.util.List<java.lang.String>

---

##### `defaultSubject`<sup>Required</sup> <a name="defaultSubject" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.defaultSubject"></a>

```java
public java.lang.String getDefaultSubject();
```

- *Type:* java.lang.String

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.direction"></a>

```java
public java.lang.String getDirection();
```

- *Type:* java.lang.String

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.enabled"></a>

```java
public IResolvable getEnabled();
```

- *Type:* io.cdktn.cdktn.IResolvable

---

##### `gcpPubsubServiceAccount`<sup>Required</sup> <a name="gcpPubsubServiceAccount" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubServiceAccount"></a>

```java
public java.lang.String getGcpPubsubServiceAccount();
```

- *Type:* java.lang.String

---

##### `gcpPubsubSubscriptionName`<sup>Required</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubSubscriptionName"></a>

```java
public java.lang.String getGcpPubsubSubscriptionName();
```

- *Type:* java.lang.String

---

##### `gcpPubsubTopicName`<sup>Required</sup> <a name="gcpPubsubTopicName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.gcpPubsubTopicName"></a>

```java
public java.lang.String getGcpPubsubTopicName();
```

- *Type:* java.lang.String

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.id"></a>

```java
public java.lang.String getId();
```

- *Type:* java.lang.String

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.notificationProvider"></a>

```java
public java.lang.String getNotificationProvider();
```

- *Type:* java.lang.String

---

##### `queues`<sup>Required</sup> <a name="queues" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.queues"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList getQueues();
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList</a>

---

##### `usePrivatelinkEndpoint`<sup>Required</sup> <a name="usePrivatelinkEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.usePrivatelinkEndpoint"></a>

```java
public IResolvable getUsePrivatelinkEndpoint();
```

- *Type:* io.cdktn.cdktn.IResolvable

---

##### `webhookBodyTemplate`<sup>Required</sup> <a name="webhookBodyTemplate" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookBodyTemplate"></a>

```java
public java.lang.String getWebhookBodyTemplate();
```

- *Type:* java.lang.String

---

##### `webhookSecret`<sup>Required</sup> <a name="webhookSecret" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.webhookSecret"></a>

```java
public java.lang.String getWebhookSecret();
```

- *Type:* java.lang.String

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputOutputReference.property.internalValue"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput getInternalValue();
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutput</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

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

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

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

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn">awsSnsTopicArn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl">azureConsentUrl</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName">azureMultiTenantAppName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri">azureStorageQueuePrimaryUri</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId">azureTenantId</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount">gcpPubsubServiceAccount</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName">gcpPubsubSubscriptionName</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name">name</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider">notificationProvider</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint">usePrivatelinkEndpoint</a></code> | <code>io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `awsSnsTopicArn`<sup>Required</sup> <a name="awsSnsTopicArn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.awsSnsTopicArn"></a>

```java
public java.lang.String getAwsSnsTopicArn();
```

- *Type:* java.lang.String

---

##### `azureConsentUrl`<sup>Required</sup> <a name="azureConsentUrl" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureConsentUrl"></a>

```java
public java.lang.String getAzureConsentUrl();
```

- *Type:* java.lang.String

---

##### `azureMultiTenantAppName`<sup>Required</sup> <a name="azureMultiTenantAppName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureMultiTenantAppName"></a>

```java
public java.lang.String getAzureMultiTenantAppName();
```

- *Type:* java.lang.String

---

##### `azureStorageQueuePrimaryUri`<sup>Required</sup> <a name="azureStorageQueuePrimaryUri" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureStorageQueuePrimaryUri"></a>

```java
public java.lang.String getAzureStorageQueuePrimaryUri();
```

- *Type:* java.lang.String

---

##### `azureTenantId`<sup>Required</sup> <a name="azureTenantId" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.azureTenantId"></a>

```java
public java.lang.String getAzureTenantId();
```

- *Type:* java.lang.String

---

##### `gcpPubsubServiceAccount`<sup>Required</sup> <a name="gcpPubsubServiceAccount" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubServiceAccount"></a>

```java
public java.lang.String getGcpPubsubServiceAccount();
```

- *Type:* java.lang.String

---

##### `gcpPubsubSubscriptionName`<sup>Required</sup> <a name="gcpPubsubSubscriptionName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.gcpPubsubSubscriptionName"></a>

```java
public java.lang.String getGcpPubsubSubscriptionName();
```

- *Type:* java.lang.String

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

---

##### `notificationProvider`<sup>Required</sup> <a name="notificationProvider" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.notificationProvider"></a>

```java
public java.lang.String getNotificationProvider();
```

- *Type:* java.lang.String

---

##### `usePrivatelinkEndpoint`<sup>Required</sup> <a name="usePrivatelinkEndpoint" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.usePrivatelinkEndpoint"></a>

```java
public IResolvable getUsePrivatelinkEndpoint();
```

- *Type:* io.cdktn.cdktn.IResolvable

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueuesOutputReference.property.internalValue"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues getInternalValue();
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputQueues</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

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

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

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

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput">describeOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput">showOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `describeOutput`<sup>Required</sup> <a name="describeOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.describeOutput"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList getDescribeOutput();
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsDescribeOutputList</a>

---

##### `showOutput`<sup>Required</sup> <a name="showOutput" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.showOutput"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList getShowOutput();
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList</a>

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsOutputReference.property.internalValue"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrations getInternalValue();
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrations">DataSnowflakeNotificationIntegrationsNotificationIntegrations</a>

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList"></a>

- *Implements:* io.cdktn.cdktn.ITerraformAddressable, io.cdktn.cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Boolean wrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet">wrapsSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `wrapsSet`<sup>Required</sup> <a name="wrapsSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* java.lang.Boolean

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

```java
public DynamicListTerraformIterator allWithMapKey(java.lang.String mapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `mapKeyAttributeName`<sup>Required</sup> <a name="mapKeyAttributeName" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* java.lang.String

---

##### `computeFqn` <a name="computeFqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.computeFqn"></a>

```java
public java.lang.String computeFqn()
```

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `get` <a name="get" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference get(java.lang.Number index)
```

###### `index`<sup>Required</sup> <a name="index" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.get.parameter.index"></a>

- *Type:* java.lang.Number

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputList.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---


### DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference <a name="DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference"></a>

- *Implements:* io.cdktn.cdktn.IInterpolatingParent, io.cdktn.cdktn.IResolvable, io.cdktn.cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer"></a>

```java
import io.cdktn.providers.snowflake.data_snowflake_notification_integrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference;

new DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference(IInterpolatingParent terraformResource, java.lang.String terraformAttribute, java.lang.Number complexObjectIndex, java.lang.Boolean complexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource">terraformResource</a></code> | <code>io.cdktn.cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute">terraformAttribute</a></code> | <code>java.lang.String</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex">complexObjectIndex</a></code> | <code>java.lang.Number</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">complexObjectIsFromSet</a></code> | <code>java.lang.Boolean</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `terraformResource`<sup>Required</sup> <a name="terraformResource" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* io.cdktn.cdktn.IInterpolatingParent

The parent resource.

---

##### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

The attribute on the parent resource this class is referencing.

---

##### `complexObjectIndex`<sup>Required</sup> <a name="complexObjectIndex" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* java.lang.Number

the index of this item in the list.

---

##### `complexObjectIsFromSet`<sup>Required</sup> <a name="complexObjectIsFromSet" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* java.lang.Boolean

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

```java
public java.lang.String computeFqn()
```

##### `getAnyMapAttribute` <a name="getAnyMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Object> getAnyMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanAttribute` <a name="getBooleanAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute"></a>

```java
public IResolvable getBooleanAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getBooleanMapAttribute` <a name="getBooleanMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Boolean> getBooleanMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getListAttribute` <a name="getListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute"></a>

```java
public java.util.List<java.lang.String> getListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberAttribute` <a name="getNumberAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute"></a>

```java
public java.lang.Number getNumberAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberListAttribute` <a name="getNumberListAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute"></a>

```java
public java.util.List<java.lang.Number> getNumberListAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getNumberMapAttribute` <a name="getNumberMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.Number> getNumberMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringAttribute` <a name="getStringAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute"></a>

```java
public java.lang.String getStringAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `getStringMapAttribute` <a name="getStringMapAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute"></a>

```java
public java.util.Map<java.lang.String, java.lang.String> getStringMapAttribute(java.lang.String terraformAttribute)
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* java.lang.String

---

##### `interpolationForAttribute` <a name="interpolationForAttribute" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute"></a>

```java
public IResolvable interpolationForAttribute(java.lang.String property)
```

###### `property`<sup>Required</sup> <a name="property" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* java.lang.String

---

##### `resolve` <a name="resolve" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve"></a>

```java
public java.lang.Object resolve(IResolveContext _context)
```

Produce the Token's value at resolution time.

###### `_context`<sup>Required</sup> <a name="_context" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* io.cdktn.cdktn.IResolveContext

---

##### `toString` <a name="toString" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.toString"></a>

```java
public java.lang.String toString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack">creationStack</a></code> | <code>java.util.List<java.lang.String></code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn">fqn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category">category</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment">comment</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn">createdOn</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction">direction</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled">enabled</a></code> | <code>io.cdktn.cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name">name</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type">type</a></code> | <code>java.lang.String</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue">internalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a></code> | *No description.* |

---

##### `creationStack`<sup>Required</sup> <a name="creationStack" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.creationStack"></a>

```java
public java.util.List<java.lang.String> getCreationStack();
```

- *Type:* java.util.List<java.lang.String>

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `fqn`<sup>Required</sup> <a name="fqn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.fqn"></a>

```java
public java.lang.String getFqn();
```

- *Type:* java.lang.String

---

##### `category`<sup>Required</sup> <a name="category" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.category"></a>

```java
public java.lang.String getCategory();
```

- *Type:* java.lang.String

---

##### `comment`<sup>Required</sup> <a name="comment" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.comment"></a>

```java
public java.lang.String getComment();
```

- *Type:* java.lang.String

---

##### `createdOn`<sup>Required</sup> <a name="createdOn" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.createdOn"></a>

```java
public java.lang.String getCreatedOn();
```

- *Type:* java.lang.String

---

##### `direction`<sup>Required</sup> <a name="direction" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.direction"></a>

```java
public java.lang.String getDirection();
```

- *Type:* java.lang.String

---

##### `enabled`<sup>Required</sup> <a name="enabled" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.enabled"></a>

```java
public IResolvable getEnabled();
```

- *Type:* io.cdktn.cdktn.IResolvable

---

##### `name`<sup>Required</sup> <a name="name" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.name"></a>

```java
public java.lang.String getName();
```

- *Type:* java.lang.String

---

##### `type`<sup>Required</sup> <a name="type" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.type"></a>

```java
public java.lang.String getType();
```

- *Type:* java.lang.String

---

##### `internalValue`<sup>Optional</sup> <a name="internalValue" id="@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutputOutputReference.property.internalValue"></a>

```java
public DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput getInternalValue();
```

- *Type:* <a href="#@cdktn/provider-snowflake.dataSnowflakeNotificationIntegrations.DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput">DataSnowflakeNotificationIntegrationsNotificationIntegrationsShowOutput</a>

---



