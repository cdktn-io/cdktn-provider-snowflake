# `currentOrganizationAccount` Submodule <a name="`currentOrganizationAccount` Submodule" id="@cdktn/provider-snowflake.currentOrganizationAccount"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### CurrentOrganizationAccount <a name="CurrentOrganizationAccount" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount"></a>

- *Implements:* Constructs.IConstruct, Constructs.IDependable, Io.Cdktn.ITerraformResource, Io.Cdktn.ITerraformDependable, Io.Cdktn.ITerraformAddressable, Io.Cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account | snowflake_current_organization_account}.

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new CurrentOrganizationAccount(Construct Scope, string Id, CurrentOrganizationAccountConfig Config);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.Initializer.parameter.scope">Scope</a></code> | <code>Constructs.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.Initializer.parameter.id">Id</a></code> | <code>string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.Initializer.parameter.config">Config</a></code> | <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig">CurrentOrganizationAccountConfig</a></code> | *No description.* |

---

##### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.Initializer.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.Initializer.parameter.id"></a>

- *Type:* string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `Config`<sup>Required</sup> <a name="Config" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig">CurrentOrganizationAccountConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.toHclTerraform">ToHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addDependsOn">AddDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addMoveTarget">AddMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.hasResourceMove">HasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.importFrom">ImportFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.instanceFqn">InstanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveFromId">MoveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveTo">MoveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveToId">MoveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.putTimeouts">PutTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAbortDetachedQuery">ResetAbortDetachedQuery</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetActivePythonProfiler">ResetActivePythonProfiler</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAllowBindValuesAccess">ResetAllowBindValuesAccess</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAllowClientMfaCaching">ResetAllowClientMfaCaching</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAllowedSpcsWorkloadTypes">ResetAllowedSpcsWorkloadTypes</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAllowIdToken">ResetAllowIdToken</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAutocommit">ResetAutocommit</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetBaseLocationPrefix">ResetBaseLocationPrefix</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetBinaryInputFormat">ResetBinaryInputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetBinaryOutputFormat">ResetBinaryOutputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCatalog">ResetCatalog</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCatalogSync">ResetCatalogSync</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientEnableLogInfoStatementParameters">ResetClientEnableLogInfoStatementParameters</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientEncryptionKeySize">ResetClientEncryptionKeySize</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientMemoryLimit">ResetClientMemoryLimit</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientMetadataRequestUseConnectionCtx">ResetClientMetadataRequestUseConnectionCtx</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientMetadataUseSessionDatabase">ResetClientMetadataUseSessionDatabase</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientPrefetchThreads">ResetClientPrefetchThreads</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientResultChunkSize">ResetClientResultChunkSize</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientResultColumnCaseInsensitive">ResetClientResultColumnCaseInsensitive</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientSessionKeepAlive">ResetClientSessionKeepAlive</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientSessionKeepAliveHeartbeatFrequency">ResetClientSessionKeepAliveHeartbeatFrequency</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientTimestampTypeMapping">ResetClientTimestampTypeMapping</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetComment">ResetComment</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexCodeCliDailyEstCreditLimitPerUser">ResetCortexCodeCliDailyEstCreditLimitPerUser</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexCodeDesktopDailyEstCreditLimitPerUser">ResetCortexCodeDesktopDailyEstCreditLimitPerUser</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexCodeSnowsightDailyEstCreditLimitPerUser">ResetCortexCodeSnowsightDailyEstCreditLimitPerUser</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexEnabledCrossRegion">ResetCortexEnabledCrossRegion</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexModelsAllowlist">ResetCortexModelsAllowlist</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCsvTimestampFormat">ResetCsvTimestampFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDataMetricSchedule">ResetDataMetricSchedule</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDataRetentionTimeInDays">ResetDataRetentionTimeInDays</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDateInputFormat">ResetDateInputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDateOutputFormat">ResetDateOutputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultDbtVersion">ResetDefaultDbtVersion</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultDdlCollation">ResetDefaultDdlCollation</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultNotebookComputePoolCpu">ResetDefaultNotebookComputePoolCpu</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultNotebookComputePoolGpu">ResetDefaultNotebookComputePoolGpu</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultNullOrdering">ResetDefaultNullOrdering</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultStreamlitComputePool">ResetDefaultStreamlitComputePool</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultStreamlitNotebookWarehouse">ResetDefaultStreamlitNotebookWarehouse</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDisableUiDownloadButton">ResetDisableUiDownloadButton</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDisableUserPrivilegeGrants">ResetDisableUserPrivilegeGrants</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDisallowedSpcsWorkloadTypes">ResetDisallowedSpcsWorkloadTypes</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableAutomaticSensitiveDataClassificationLog">ResetEnableAutomaticSensitiveDataClassificationLog</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableBudgetEventLogging">ResetEnableBudgetEventLogging</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableCortexAnalyst">ResetEnableCortexAnalyst</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableDataCompaction">ResetEnableDataCompaction</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableEgressCostOptimizer">ResetEnableEgressCostOptimizer</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableGetDdlUseDataTypeAlias">ResetEnableGetDdlUseDataTypeAlias</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableIcebergMergeOnRead">ResetEnableIcebergMergeOnRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableIdentifierFirstLogin">ResetEnableIdentifierFirstLogin</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableInternalStagesPrivatelink">ResetEnableInternalStagesPrivatelink</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableNotebookCreationInPersonalDb">ResetEnableNotebookCreationInPersonalDb</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnablePerAccountAppServicePrivatelinkUrl">ResetEnablePerAccountAppServicePrivatelinkUrl</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement">ResetEnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableTagPropagationEventLogging">ResetEnableTagPropagationEventLogging</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableTriSecretAndRekeyOptOutForImageRepository">ResetEnableTriSecretAndRekeyOptOutForImageRepository</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableTriSecretAndRekeyOptOutForSpcsBlockStorage">ResetEnableTriSecretAndRekeyOptOutForSpcsBlockStorage</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableUnhandledExceptionsReporting">ResetEnableUnhandledExceptionsReporting</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableUnloadPhysicalTypeOptimization">ResetEnableUnloadPhysicalTypeOptimization</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableUnredactedQuerySyntaxError">ResetEnableUnredactedQuerySyntaxError</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableUnredactedSecureObjectError">ResetEnableUnredactedSecureObjectError</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnforceNetworkRulesForInternalStages">ResetEnforceNetworkRulesForInternalStages</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetErrorOnNondeterministicMerge">ResetErrorOnNondeterministicMerge</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetErrorOnNondeterministicUpdate">ResetErrorOnNondeterministicUpdate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEventTable">ResetEventTable</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetExternalOauthAddPrivilegedRolesToBlockedList">ResetExternalOauthAddPrivilegedRolesToBlockedList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetExternalVolume">ResetExternalVolume</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetGeographyOutputFormat">ResetGeographyOutputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetGeometryOutputFormat">ResetGeometryOutputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetHybridTableLockTimeout">ResetHybridTableLockTimeout</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetIcebergVersionDefault">ResetIcebergVersionDefault</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetId">ResetId</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetInitialReplicationSizeLimitInTb">ResetInitialReplicationSizeLimitInTb</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJdbcTreatDecimalAsInt">ResetJdbcTreatDecimalAsInt</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJdbcTreatTimestampNtzAsUtc">ResetJdbcTreatTimestampNtzAsUtc</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJdbcUseSessionTimezone">ResetJdbcUseSessionTimezone</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJsonIndent">ResetJsonIndent</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJsTreatIntegerAsBigint">ResetJsTreatIntegerAsBigint</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetListingAutoFulfillmentReplicationRefreshSchedule">ResetListingAutoFulfillmentReplicationRefreshSchedule</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetLockTimeout">ResetLockTimeout</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetLogEventLevel">ResetLogEventLevel</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetLogLevel">ResetLogLevel</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMaxConcurrencyLevel">ResetMaxConcurrencyLevel</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMaxDataExtensionTimeInDays">ResetMaxDataExtensionTimeInDays</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMetricLevel">ResetMetricLevel</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMinDataRetentionTimeInDays">ResetMinDataRetentionTimeInDays</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMultiStatementCount">ResetMultiStatementCount</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetNetworkPolicy">ResetNetworkPolicy</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetNoorderSequenceAsDefault">ResetNoorderSequenceAsDefault</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetOauthAddPrivilegedRolesToBlockedList">ResetOauthAddPrivilegedRolesToBlockedList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetOdbcTreatDecimalAsInt">ResetOdbcTreatDecimalAsInt</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPasswordPolicy">ResetPasswordPolicy</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPeriodicDataRekeying">ResetPeriodicDataRekeying</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPipeExecutionPaused">ResetPipeExecutionPaused</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPreventUnloadToInlineUrl">ResetPreventUnloadToInlineUrl</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPreventUnloadToInternalStages">ResetPreventUnloadToInternalStages</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPythonProfilerModules">ResetPythonProfilerModules</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPythonProfilerTargetStage">ResetPythonProfilerTargetStage</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetQueryTag">ResetQueryTag</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetQuotedIdentifiersIgnoreCase">ResetQuotedIdentifiersIgnoreCase</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetReadConsistencyMode">ResetReadConsistencyMode</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetReplaceInvalidCharacters">ResetReplaceInvalidCharacters</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetRequireStorageIntegrationForStageCreation">ResetRequireStorageIntegrationForStageCreation</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetRequireStorageIntegrationForStageOperation">ResetRequireStorageIntegrationForStageOperation</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetResourceMonitor">ResetResourceMonitor</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetRowsPerResultset">ResetRowsPerResultset</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetRowTimestampDefault">ResetRowTimestampDefault</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetS3StageVpceDnsName">ResetS3StageVpceDnsName</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSearchPath">ResetSearchPath</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetServerlessTaskMaxStatementSize">ResetServerlessTaskMaxStatementSize</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetServerlessTaskMinStatementSize">ResetServerlessTaskMinStatementSize</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetServiceCallerTokenValiditySecs">ResetServiceCallerTokenValiditySecs</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSessionPolicy">ResetSessionPolicy</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSimulatedDataSharingConsumer">ResetSimulatedDataSharingConsumer</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSqlTraceQueryText">ResetSqlTraceQueryText</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSsoLoginPage">ResetSsoLoginPage</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetStatementQueuedTimeoutInSeconds">ResetStatementQueuedTimeoutInSeconds</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetStatementTimeoutInSeconds">ResetStatementTimeoutInSeconds</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetStorageSerializationPolicy">ResetStorageSerializationPolicy</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetStrictJsonOutput">ResetStrictJsonOutput</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSuspendTaskAfterNumFailures">ResetSuspendTaskAfterNumFailures</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTaskAutoRetryAttempts">ResetTaskAutoRetryAttempts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimeInputFormat">ResetTimeInputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimeOutputFormat">ResetTimeOutputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimeouts">ResetTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampDayIsAlways24H">ResetTimestampDayIsAlways24H</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampInputFormat">ResetTimestampInputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampLtzOutputFormat">ResetTimestampLtzOutputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampNtzOutputFormat">ResetTimestampNtzOutputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampOutputFormat">ResetTimestampOutputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampTypeMapping">ResetTimestampTypeMapping</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampTzOutputFormat">ResetTimestampTzOutputFormat</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimezone">ResetTimezone</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTraceLevel">ResetTraceLevel</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTransactionAbortOnError">ResetTransactionAbortOnError</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTransactionDefaultIsolationLevel">ResetTransactionDefaultIsolationLevel</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTwoDigitCenturyStart">ResetTwoDigitCenturyStart</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUnsupportedDdlAction">ResetUnsupportedDdlAction</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUseCachedResult">ResetUseCachedResult</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUserTaskManagedInitialWarehouseSize">ResetUserTaskManagedInitialWarehouseSize</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUserTaskMinimumTriggerIntervalInSeconds">ResetUserTaskMinimumTriggerIntervalInSeconds</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUserTaskTimeoutMs">ResetUserTaskTimeoutMs</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUseWorkspacesForSql">ResetUseWorkspacesForSql</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetWeekOfYearPolicy">ResetWeekOfYearPolicy</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetWeekStart">ResetWeekStart</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.toString"></a>

```csharp
private string ToString()
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.with"></a>

```csharp
private IConstruct With(params IMixin[] Mixins)
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `Mixins`<sup>Required</sup> <a name="Mixins" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.with.parameter.mixins"></a>

- *Type:* params Constructs.IMixin[]

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addOverride"></a>

```csharp
private void AddOverride(string Path, object Value)
```

###### `Path`<sup>Required</sup> <a name="Path" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addOverride.parameter.path"></a>

- *Type:* string

---

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addOverride.parameter.value"></a>

- *Type:* object

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.overrideLogicalId"></a>

```csharp
private void OverrideLogicalId(string NewLogicalId)
```

Overrides the auto-generated logical ID with a specific ID.

###### `NewLogicalId`<sup>Required</sup> <a name="NewLogicalId" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetOverrideLogicalId"></a>

```csharp
private void ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.toHclTerraform"></a>

```csharp
private object ToHclTerraform()
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.toMetadata"></a>

```csharp
private object ToMetadata()
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.toTerraform"></a>

```csharp
private object ToTerraform()
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addDependsOn"></a>

```csharp
private void AddDependsOn(ITerraformDependable Dependency)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `Dependency`<sup>Required</sup> <a name="Dependency" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addDependsOn.parameter.dependency"></a>

- *Type:* Io.Cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addMoveTarget"></a>

```csharp
private void AddMoveTarget(string MoveTarget)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.addMoveTarget.parameter.moveTarget"></a>

- *Type:* string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.hasResourceMove"></a>

```csharp
private TerraformResourceMoveByTarget|TerraformResourceMoveById HasResourceMove()
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.importFrom"></a>

```csharp
private void ImportFrom(string Id, TerraformProvider Provider = null)
```

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.importFrom.parameter.id"></a>

- *Type:* string

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.importFrom.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.instanceFqn"></a>

```csharp
private string InstanceFqn(string|double Key)
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `Key`<sup>Required</sup> <a name="Key" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.instanceFqn.parameter.key"></a>

- *Type:* string|double

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveFromId"></a>

```csharp
private void MoveFromId(string Id)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveFromId.parameter.id"></a>

- *Type:* string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveTo"></a>

```csharp
private void MoveTo(string MoveTarget, string|double Index = null)
```

Moves this resource to the target resource given by moveTarget.

###### `MoveTarget`<sup>Required</sup> <a name="MoveTarget" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveTo.parameter.moveTarget"></a>

- *Type:* string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `Index`<sup>Optional</sup> <a name="Index" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveTo.parameter.index"></a>

- *Type:* string|double

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveToId"></a>

```csharp
private void MoveToId(string Id)
```

Moves this resource to the resource corresponding to "id".

###### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.moveToId.parameter.id"></a>

- *Type:* string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `PutTimeouts` <a name="PutTimeouts" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.putTimeouts"></a>

```csharp
private void PutTimeouts(CurrentOrganizationAccountTimeouts Value)
```

###### `Value`<sup>Required</sup> <a name="Value" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.putTimeouts.parameter.value"></a>

- *Type:* <a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts">CurrentOrganizationAccountTimeouts</a>

---

##### `ResetAbortDetachedQuery` <a name="ResetAbortDetachedQuery" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAbortDetachedQuery"></a>

```csharp
private void ResetAbortDetachedQuery()
```

##### `ResetActivePythonProfiler` <a name="ResetActivePythonProfiler" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetActivePythonProfiler"></a>

```csharp
private void ResetActivePythonProfiler()
```

##### `ResetAllowBindValuesAccess` <a name="ResetAllowBindValuesAccess" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAllowBindValuesAccess"></a>

```csharp
private void ResetAllowBindValuesAccess()
```

##### `ResetAllowClientMfaCaching` <a name="ResetAllowClientMfaCaching" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAllowClientMfaCaching"></a>

```csharp
private void ResetAllowClientMfaCaching()
```

##### `ResetAllowedSpcsWorkloadTypes` <a name="ResetAllowedSpcsWorkloadTypes" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAllowedSpcsWorkloadTypes"></a>

```csharp
private void ResetAllowedSpcsWorkloadTypes()
```

##### `ResetAllowIdToken` <a name="ResetAllowIdToken" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAllowIdToken"></a>

```csharp
private void ResetAllowIdToken()
```

##### `ResetAutocommit` <a name="ResetAutocommit" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetAutocommit"></a>

```csharp
private void ResetAutocommit()
```

##### `ResetBaseLocationPrefix` <a name="ResetBaseLocationPrefix" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetBaseLocationPrefix"></a>

```csharp
private void ResetBaseLocationPrefix()
```

##### `ResetBinaryInputFormat` <a name="ResetBinaryInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetBinaryInputFormat"></a>

```csharp
private void ResetBinaryInputFormat()
```

##### `ResetBinaryOutputFormat` <a name="ResetBinaryOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetBinaryOutputFormat"></a>

```csharp
private void ResetBinaryOutputFormat()
```

##### `ResetCatalog` <a name="ResetCatalog" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCatalog"></a>

```csharp
private void ResetCatalog()
```

##### `ResetCatalogSync` <a name="ResetCatalogSync" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCatalogSync"></a>

```csharp
private void ResetCatalogSync()
```

##### `ResetClientEnableLogInfoStatementParameters` <a name="ResetClientEnableLogInfoStatementParameters" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientEnableLogInfoStatementParameters"></a>

```csharp
private void ResetClientEnableLogInfoStatementParameters()
```

##### `ResetClientEncryptionKeySize` <a name="ResetClientEncryptionKeySize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientEncryptionKeySize"></a>

```csharp
private void ResetClientEncryptionKeySize()
```

##### `ResetClientMemoryLimit` <a name="ResetClientMemoryLimit" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientMemoryLimit"></a>

```csharp
private void ResetClientMemoryLimit()
```

##### `ResetClientMetadataRequestUseConnectionCtx` <a name="ResetClientMetadataRequestUseConnectionCtx" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientMetadataRequestUseConnectionCtx"></a>

```csharp
private void ResetClientMetadataRequestUseConnectionCtx()
```

##### `ResetClientMetadataUseSessionDatabase` <a name="ResetClientMetadataUseSessionDatabase" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientMetadataUseSessionDatabase"></a>

```csharp
private void ResetClientMetadataUseSessionDatabase()
```

##### `ResetClientPrefetchThreads` <a name="ResetClientPrefetchThreads" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientPrefetchThreads"></a>

```csharp
private void ResetClientPrefetchThreads()
```

##### `ResetClientResultChunkSize` <a name="ResetClientResultChunkSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientResultChunkSize"></a>

```csharp
private void ResetClientResultChunkSize()
```

##### `ResetClientResultColumnCaseInsensitive` <a name="ResetClientResultColumnCaseInsensitive" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientResultColumnCaseInsensitive"></a>

```csharp
private void ResetClientResultColumnCaseInsensitive()
```

##### `ResetClientSessionKeepAlive` <a name="ResetClientSessionKeepAlive" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientSessionKeepAlive"></a>

```csharp
private void ResetClientSessionKeepAlive()
```

##### `ResetClientSessionKeepAliveHeartbeatFrequency` <a name="ResetClientSessionKeepAliveHeartbeatFrequency" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientSessionKeepAliveHeartbeatFrequency"></a>

```csharp
private void ResetClientSessionKeepAliveHeartbeatFrequency()
```

##### `ResetClientTimestampTypeMapping` <a name="ResetClientTimestampTypeMapping" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetClientTimestampTypeMapping"></a>

```csharp
private void ResetClientTimestampTypeMapping()
```

##### `ResetComment` <a name="ResetComment" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetComment"></a>

```csharp
private void ResetComment()
```

##### `ResetCortexCodeCliDailyEstCreditLimitPerUser` <a name="ResetCortexCodeCliDailyEstCreditLimitPerUser" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexCodeCliDailyEstCreditLimitPerUser"></a>

```csharp
private void ResetCortexCodeCliDailyEstCreditLimitPerUser()
```

##### `ResetCortexCodeDesktopDailyEstCreditLimitPerUser` <a name="ResetCortexCodeDesktopDailyEstCreditLimitPerUser" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexCodeDesktopDailyEstCreditLimitPerUser"></a>

```csharp
private void ResetCortexCodeDesktopDailyEstCreditLimitPerUser()
```

##### `ResetCortexCodeSnowsightDailyEstCreditLimitPerUser` <a name="ResetCortexCodeSnowsightDailyEstCreditLimitPerUser" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexCodeSnowsightDailyEstCreditLimitPerUser"></a>

```csharp
private void ResetCortexCodeSnowsightDailyEstCreditLimitPerUser()
```

##### `ResetCortexEnabledCrossRegion` <a name="ResetCortexEnabledCrossRegion" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexEnabledCrossRegion"></a>

```csharp
private void ResetCortexEnabledCrossRegion()
```

##### `ResetCortexModelsAllowlist` <a name="ResetCortexModelsAllowlist" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCortexModelsAllowlist"></a>

```csharp
private void ResetCortexModelsAllowlist()
```

##### `ResetCsvTimestampFormat` <a name="ResetCsvTimestampFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetCsvTimestampFormat"></a>

```csharp
private void ResetCsvTimestampFormat()
```

##### `ResetDataMetricSchedule` <a name="ResetDataMetricSchedule" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDataMetricSchedule"></a>

```csharp
private void ResetDataMetricSchedule()
```

##### `ResetDataRetentionTimeInDays` <a name="ResetDataRetentionTimeInDays" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDataRetentionTimeInDays"></a>

```csharp
private void ResetDataRetentionTimeInDays()
```

##### `ResetDateInputFormat` <a name="ResetDateInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDateInputFormat"></a>

```csharp
private void ResetDateInputFormat()
```

##### `ResetDateOutputFormat` <a name="ResetDateOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDateOutputFormat"></a>

```csharp
private void ResetDateOutputFormat()
```

##### `ResetDefaultDbtVersion` <a name="ResetDefaultDbtVersion" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultDbtVersion"></a>

```csharp
private void ResetDefaultDbtVersion()
```

##### `ResetDefaultDdlCollation` <a name="ResetDefaultDdlCollation" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultDdlCollation"></a>

```csharp
private void ResetDefaultDdlCollation()
```

##### `ResetDefaultNotebookComputePoolCpu` <a name="ResetDefaultNotebookComputePoolCpu" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultNotebookComputePoolCpu"></a>

```csharp
private void ResetDefaultNotebookComputePoolCpu()
```

##### `ResetDefaultNotebookComputePoolGpu` <a name="ResetDefaultNotebookComputePoolGpu" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultNotebookComputePoolGpu"></a>

```csharp
private void ResetDefaultNotebookComputePoolGpu()
```

##### `ResetDefaultNullOrdering` <a name="ResetDefaultNullOrdering" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultNullOrdering"></a>

```csharp
private void ResetDefaultNullOrdering()
```

##### `ResetDefaultStreamlitComputePool` <a name="ResetDefaultStreamlitComputePool" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultStreamlitComputePool"></a>

```csharp
private void ResetDefaultStreamlitComputePool()
```

##### `ResetDefaultStreamlitNotebookWarehouse` <a name="ResetDefaultStreamlitNotebookWarehouse" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDefaultStreamlitNotebookWarehouse"></a>

```csharp
private void ResetDefaultStreamlitNotebookWarehouse()
```

##### `ResetDisableUiDownloadButton` <a name="ResetDisableUiDownloadButton" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDisableUiDownloadButton"></a>

```csharp
private void ResetDisableUiDownloadButton()
```

##### `ResetDisableUserPrivilegeGrants` <a name="ResetDisableUserPrivilegeGrants" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDisableUserPrivilegeGrants"></a>

```csharp
private void ResetDisableUserPrivilegeGrants()
```

##### `ResetDisallowedSpcsWorkloadTypes` <a name="ResetDisallowedSpcsWorkloadTypes" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetDisallowedSpcsWorkloadTypes"></a>

```csharp
private void ResetDisallowedSpcsWorkloadTypes()
```

##### `ResetEnableAutomaticSensitiveDataClassificationLog` <a name="ResetEnableAutomaticSensitiveDataClassificationLog" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableAutomaticSensitiveDataClassificationLog"></a>

```csharp
private void ResetEnableAutomaticSensitiveDataClassificationLog()
```

##### `ResetEnableBudgetEventLogging` <a name="ResetEnableBudgetEventLogging" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableBudgetEventLogging"></a>

```csharp
private void ResetEnableBudgetEventLogging()
```

##### `ResetEnableCortexAnalyst` <a name="ResetEnableCortexAnalyst" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableCortexAnalyst"></a>

```csharp
private void ResetEnableCortexAnalyst()
```

##### `ResetEnableDataCompaction` <a name="ResetEnableDataCompaction" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableDataCompaction"></a>

```csharp
private void ResetEnableDataCompaction()
```

##### `ResetEnableEgressCostOptimizer` <a name="ResetEnableEgressCostOptimizer" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableEgressCostOptimizer"></a>

```csharp
private void ResetEnableEgressCostOptimizer()
```

##### `ResetEnableGetDdlUseDataTypeAlias` <a name="ResetEnableGetDdlUseDataTypeAlias" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableGetDdlUseDataTypeAlias"></a>

```csharp
private void ResetEnableGetDdlUseDataTypeAlias()
```

##### `ResetEnableIcebergMergeOnRead` <a name="ResetEnableIcebergMergeOnRead" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableIcebergMergeOnRead"></a>

```csharp
private void ResetEnableIcebergMergeOnRead()
```

##### `ResetEnableIdentifierFirstLogin` <a name="ResetEnableIdentifierFirstLogin" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableIdentifierFirstLogin"></a>

```csharp
private void ResetEnableIdentifierFirstLogin()
```

##### `ResetEnableInternalStagesPrivatelink` <a name="ResetEnableInternalStagesPrivatelink" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableInternalStagesPrivatelink"></a>

```csharp
private void ResetEnableInternalStagesPrivatelink()
```

##### `ResetEnableNotebookCreationInPersonalDb` <a name="ResetEnableNotebookCreationInPersonalDb" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableNotebookCreationInPersonalDb"></a>

```csharp
private void ResetEnableNotebookCreationInPersonalDb()
```

##### `ResetEnablePerAccountAppServicePrivatelinkUrl` <a name="ResetEnablePerAccountAppServicePrivatelinkUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnablePerAccountAppServicePrivatelinkUrl"></a>

```csharp
private void ResetEnablePerAccountAppServicePrivatelinkUrl()
```

##### `ResetEnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement` <a name="ResetEnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement"></a>

```csharp
private void ResetEnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement()
```

##### `ResetEnableTagPropagationEventLogging` <a name="ResetEnableTagPropagationEventLogging" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableTagPropagationEventLogging"></a>

```csharp
private void ResetEnableTagPropagationEventLogging()
```

##### `ResetEnableTriSecretAndRekeyOptOutForImageRepository` <a name="ResetEnableTriSecretAndRekeyOptOutForImageRepository" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableTriSecretAndRekeyOptOutForImageRepository"></a>

```csharp
private void ResetEnableTriSecretAndRekeyOptOutForImageRepository()
```

##### `ResetEnableTriSecretAndRekeyOptOutForSpcsBlockStorage` <a name="ResetEnableTriSecretAndRekeyOptOutForSpcsBlockStorage" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableTriSecretAndRekeyOptOutForSpcsBlockStorage"></a>

```csharp
private void ResetEnableTriSecretAndRekeyOptOutForSpcsBlockStorage()
```

##### `ResetEnableUnhandledExceptionsReporting` <a name="ResetEnableUnhandledExceptionsReporting" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableUnhandledExceptionsReporting"></a>

```csharp
private void ResetEnableUnhandledExceptionsReporting()
```

##### `ResetEnableUnloadPhysicalTypeOptimization` <a name="ResetEnableUnloadPhysicalTypeOptimization" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableUnloadPhysicalTypeOptimization"></a>

```csharp
private void ResetEnableUnloadPhysicalTypeOptimization()
```

##### `ResetEnableUnredactedQuerySyntaxError` <a name="ResetEnableUnredactedQuerySyntaxError" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableUnredactedQuerySyntaxError"></a>

```csharp
private void ResetEnableUnredactedQuerySyntaxError()
```

##### `ResetEnableUnredactedSecureObjectError` <a name="ResetEnableUnredactedSecureObjectError" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnableUnredactedSecureObjectError"></a>

```csharp
private void ResetEnableUnredactedSecureObjectError()
```

##### `ResetEnforceNetworkRulesForInternalStages` <a name="ResetEnforceNetworkRulesForInternalStages" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEnforceNetworkRulesForInternalStages"></a>

```csharp
private void ResetEnforceNetworkRulesForInternalStages()
```

##### `ResetErrorOnNondeterministicMerge` <a name="ResetErrorOnNondeterministicMerge" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetErrorOnNondeterministicMerge"></a>

```csharp
private void ResetErrorOnNondeterministicMerge()
```

##### `ResetErrorOnNondeterministicUpdate` <a name="ResetErrorOnNondeterministicUpdate" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetErrorOnNondeterministicUpdate"></a>

```csharp
private void ResetErrorOnNondeterministicUpdate()
```

##### `ResetEventTable` <a name="ResetEventTable" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetEventTable"></a>

```csharp
private void ResetEventTable()
```

##### `ResetExternalOauthAddPrivilegedRolesToBlockedList` <a name="ResetExternalOauthAddPrivilegedRolesToBlockedList" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetExternalOauthAddPrivilegedRolesToBlockedList"></a>

```csharp
private void ResetExternalOauthAddPrivilegedRolesToBlockedList()
```

##### `ResetExternalVolume` <a name="ResetExternalVolume" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetExternalVolume"></a>

```csharp
private void ResetExternalVolume()
```

##### `ResetGeographyOutputFormat` <a name="ResetGeographyOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetGeographyOutputFormat"></a>

```csharp
private void ResetGeographyOutputFormat()
```

##### `ResetGeometryOutputFormat` <a name="ResetGeometryOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetGeometryOutputFormat"></a>

```csharp
private void ResetGeometryOutputFormat()
```

##### `ResetHybridTableLockTimeout` <a name="ResetHybridTableLockTimeout" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetHybridTableLockTimeout"></a>

```csharp
private void ResetHybridTableLockTimeout()
```

##### `ResetIcebergVersionDefault` <a name="ResetIcebergVersionDefault" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetIcebergVersionDefault"></a>

```csharp
private void ResetIcebergVersionDefault()
```

##### `ResetId` <a name="ResetId" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetId"></a>

```csharp
private void ResetId()
```

##### `ResetInitialReplicationSizeLimitInTb` <a name="ResetInitialReplicationSizeLimitInTb" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetInitialReplicationSizeLimitInTb"></a>

```csharp
private void ResetInitialReplicationSizeLimitInTb()
```

##### `ResetJdbcTreatDecimalAsInt` <a name="ResetJdbcTreatDecimalAsInt" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJdbcTreatDecimalAsInt"></a>

```csharp
private void ResetJdbcTreatDecimalAsInt()
```

##### `ResetJdbcTreatTimestampNtzAsUtc` <a name="ResetJdbcTreatTimestampNtzAsUtc" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJdbcTreatTimestampNtzAsUtc"></a>

```csharp
private void ResetJdbcTreatTimestampNtzAsUtc()
```

##### `ResetJdbcUseSessionTimezone` <a name="ResetJdbcUseSessionTimezone" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJdbcUseSessionTimezone"></a>

```csharp
private void ResetJdbcUseSessionTimezone()
```

##### `ResetJsonIndent` <a name="ResetJsonIndent" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJsonIndent"></a>

```csharp
private void ResetJsonIndent()
```

##### `ResetJsTreatIntegerAsBigint` <a name="ResetJsTreatIntegerAsBigint" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetJsTreatIntegerAsBigint"></a>

```csharp
private void ResetJsTreatIntegerAsBigint()
```

##### `ResetListingAutoFulfillmentReplicationRefreshSchedule` <a name="ResetListingAutoFulfillmentReplicationRefreshSchedule" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetListingAutoFulfillmentReplicationRefreshSchedule"></a>

```csharp
private void ResetListingAutoFulfillmentReplicationRefreshSchedule()
```

##### `ResetLockTimeout` <a name="ResetLockTimeout" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetLockTimeout"></a>

```csharp
private void ResetLockTimeout()
```

##### `ResetLogEventLevel` <a name="ResetLogEventLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetLogEventLevel"></a>

```csharp
private void ResetLogEventLevel()
```

##### `ResetLogLevel` <a name="ResetLogLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetLogLevel"></a>

```csharp
private void ResetLogLevel()
```

##### `ResetMaxConcurrencyLevel` <a name="ResetMaxConcurrencyLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMaxConcurrencyLevel"></a>

```csharp
private void ResetMaxConcurrencyLevel()
```

##### `ResetMaxDataExtensionTimeInDays` <a name="ResetMaxDataExtensionTimeInDays" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMaxDataExtensionTimeInDays"></a>

```csharp
private void ResetMaxDataExtensionTimeInDays()
```

##### `ResetMetricLevel` <a name="ResetMetricLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMetricLevel"></a>

```csharp
private void ResetMetricLevel()
```

##### `ResetMinDataRetentionTimeInDays` <a name="ResetMinDataRetentionTimeInDays" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMinDataRetentionTimeInDays"></a>

```csharp
private void ResetMinDataRetentionTimeInDays()
```

##### `ResetMultiStatementCount` <a name="ResetMultiStatementCount" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetMultiStatementCount"></a>

```csharp
private void ResetMultiStatementCount()
```

##### `ResetNetworkPolicy` <a name="ResetNetworkPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetNetworkPolicy"></a>

```csharp
private void ResetNetworkPolicy()
```

##### `ResetNoorderSequenceAsDefault` <a name="ResetNoorderSequenceAsDefault" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetNoorderSequenceAsDefault"></a>

```csharp
private void ResetNoorderSequenceAsDefault()
```

##### `ResetOauthAddPrivilegedRolesToBlockedList` <a name="ResetOauthAddPrivilegedRolesToBlockedList" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetOauthAddPrivilegedRolesToBlockedList"></a>

```csharp
private void ResetOauthAddPrivilegedRolesToBlockedList()
```

##### `ResetOdbcTreatDecimalAsInt` <a name="ResetOdbcTreatDecimalAsInt" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetOdbcTreatDecimalAsInt"></a>

```csharp
private void ResetOdbcTreatDecimalAsInt()
```

##### `ResetPasswordPolicy` <a name="ResetPasswordPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPasswordPolicy"></a>

```csharp
private void ResetPasswordPolicy()
```

##### `ResetPeriodicDataRekeying` <a name="ResetPeriodicDataRekeying" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPeriodicDataRekeying"></a>

```csharp
private void ResetPeriodicDataRekeying()
```

##### `ResetPipeExecutionPaused` <a name="ResetPipeExecutionPaused" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPipeExecutionPaused"></a>

```csharp
private void ResetPipeExecutionPaused()
```

##### `ResetPreventUnloadToInlineUrl` <a name="ResetPreventUnloadToInlineUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPreventUnloadToInlineUrl"></a>

```csharp
private void ResetPreventUnloadToInlineUrl()
```

##### `ResetPreventUnloadToInternalStages` <a name="ResetPreventUnloadToInternalStages" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPreventUnloadToInternalStages"></a>

```csharp
private void ResetPreventUnloadToInternalStages()
```

##### `ResetPythonProfilerModules` <a name="ResetPythonProfilerModules" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPythonProfilerModules"></a>

```csharp
private void ResetPythonProfilerModules()
```

##### `ResetPythonProfilerTargetStage` <a name="ResetPythonProfilerTargetStage" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetPythonProfilerTargetStage"></a>

```csharp
private void ResetPythonProfilerTargetStage()
```

##### `ResetQueryTag` <a name="ResetQueryTag" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetQueryTag"></a>

```csharp
private void ResetQueryTag()
```

##### `ResetQuotedIdentifiersIgnoreCase` <a name="ResetQuotedIdentifiersIgnoreCase" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetQuotedIdentifiersIgnoreCase"></a>

```csharp
private void ResetQuotedIdentifiersIgnoreCase()
```

##### `ResetReadConsistencyMode` <a name="ResetReadConsistencyMode" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetReadConsistencyMode"></a>

```csharp
private void ResetReadConsistencyMode()
```

##### `ResetReplaceInvalidCharacters` <a name="ResetReplaceInvalidCharacters" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetReplaceInvalidCharacters"></a>

```csharp
private void ResetReplaceInvalidCharacters()
```

##### `ResetRequireStorageIntegrationForStageCreation` <a name="ResetRequireStorageIntegrationForStageCreation" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetRequireStorageIntegrationForStageCreation"></a>

```csharp
private void ResetRequireStorageIntegrationForStageCreation()
```

##### `ResetRequireStorageIntegrationForStageOperation` <a name="ResetRequireStorageIntegrationForStageOperation" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetRequireStorageIntegrationForStageOperation"></a>

```csharp
private void ResetRequireStorageIntegrationForStageOperation()
```

##### `ResetResourceMonitor` <a name="ResetResourceMonitor" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetResourceMonitor"></a>

```csharp
private void ResetResourceMonitor()
```

##### `ResetRowsPerResultset` <a name="ResetRowsPerResultset" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetRowsPerResultset"></a>

```csharp
private void ResetRowsPerResultset()
```

##### `ResetRowTimestampDefault` <a name="ResetRowTimestampDefault" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetRowTimestampDefault"></a>

```csharp
private void ResetRowTimestampDefault()
```

##### `ResetS3StageVpceDnsName` <a name="ResetS3StageVpceDnsName" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetS3StageVpceDnsName"></a>

```csharp
private void ResetS3StageVpceDnsName()
```

##### `ResetSearchPath` <a name="ResetSearchPath" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSearchPath"></a>

```csharp
private void ResetSearchPath()
```

##### `ResetServerlessTaskMaxStatementSize` <a name="ResetServerlessTaskMaxStatementSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetServerlessTaskMaxStatementSize"></a>

```csharp
private void ResetServerlessTaskMaxStatementSize()
```

##### `ResetServerlessTaskMinStatementSize` <a name="ResetServerlessTaskMinStatementSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetServerlessTaskMinStatementSize"></a>

```csharp
private void ResetServerlessTaskMinStatementSize()
```

##### `ResetServiceCallerTokenValiditySecs` <a name="ResetServiceCallerTokenValiditySecs" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetServiceCallerTokenValiditySecs"></a>

```csharp
private void ResetServiceCallerTokenValiditySecs()
```

##### `ResetSessionPolicy` <a name="ResetSessionPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSessionPolicy"></a>

```csharp
private void ResetSessionPolicy()
```

##### `ResetSimulatedDataSharingConsumer` <a name="ResetSimulatedDataSharingConsumer" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSimulatedDataSharingConsumer"></a>

```csharp
private void ResetSimulatedDataSharingConsumer()
```

##### `ResetSqlTraceQueryText` <a name="ResetSqlTraceQueryText" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSqlTraceQueryText"></a>

```csharp
private void ResetSqlTraceQueryText()
```

##### `ResetSsoLoginPage` <a name="ResetSsoLoginPage" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSsoLoginPage"></a>

```csharp
private void ResetSsoLoginPage()
```

##### `ResetStatementQueuedTimeoutInSeconds` <a name="ResetStatementQueuedTimeoutInSeconds" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetStatementQueuedTimeoutInSeconds"></a>

```csharp
private void ResetStatementQueuedTimeoutInSeconds()
```

##### `ResetStatementTimeoutInSeconds` <a name="ResetStatementTimeoutInSeconds" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetStatementTimeoutInSeconds"></a>

```csharp
private void ResetStatementTimeoutInSeconds()
```

##### `ResetStorageSerializationPolicy` <a name="ResetStorageSerializationPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetStorageSerializationPolicy"></a>

```csharp
private void ResetStorageSerializationPolicy()
```

##### `ResetStrictJsonOutput` <a name="ResetStrictJsonOutput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetStrictJsonOutput"></a>

```csharp
private void ResetStrictJsonOutput()
```

##### `ResetSuspendTaskAfterNumFailures` <a name="ResetSuspendTaskAfterNumFailures" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetSuspendTaskAfterNumFailures"></a>

```csharp
private void ResetSuspendTaskAfterNumFailures()
```

##### `ResetTaskAutoRetryAttempts` <a name="ResetTaskAutoRetryAttempts" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTaskAutoRetryAttempts"></a>

```csharp
private void ResetTaskAutoRetryAttempts()
```

##### `ResetTimeInputFormat` <a name="ResetTimeInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimeInputFormat"></a>

```csharp
private void ResetTimeInputFormat()
```

##### `ResetTimeOutputFormat` <a name="ResetTimeOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimeOutputFormat"></a>

```csharp
private void ResetTimeOutputFormat()
```

##### `ResetTimeouts` <a name="ResetTimeouts" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimeouts"></a>

```csharp
private void ResetTimeouts()
```

##### `ResetTimestampDayIsAlways24H` <a name="ResetTimestampDayIsAlways24H" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampDayIsAlways24H"></a>

```csharp
private void ResetTimestampDayIsAlways24H()
```

##### `ResetTimestampInputFormat` <a name="ResetTimestampInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampInputFormat"></a>

```csharp
private void ResetTimestampInputFormat()
```

##### `ResetTimestampLtzOutputFormat` <a name="ResetTimestampLtzOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampLtzOutputFormat"></a>

```csharp
private void ResetTimestampLtzOutputFormat()
```

##### `ResetTimestampNtzOutputFormat` <a name="ResetTimestampNtzOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampNtzOutputFormat"></a>

```csharp
private void ResetTimestampNtzOutputFormat()
```

##### `ResetTimestampOutputFormat` <a name="ResetTimestampOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampOutputFormat"></a>

```csharp
private void ResetTimestampOutputFormat()
```

##### `ResetTimestampTypeMapping` <a name="ResetTimestampTypeMapping" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampTypeMapping"></a>

```csharp
private void ResetTimestampTypeMapping()
```

##### `ResetTimestampTzOutputFormat` <a name="ResetTimestampTzOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimestampTzOutputFormat"></a>

```csharp
private void ResetTimestampTzOutputFormat()
```

##### `ResetTimezone` <a name="ResetTimezone" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTimezone"></a>

```csharp
private void ResetTimezone()
```

##### `ResetTraceLevel` <a name="ResetTraceLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTraceLevel"></a>

```csharp
private void ResetTraceLevel()
```

##### `ResetTransactionAbortOnError` <a name="ResetTransactionAbortOnError" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTransactionAbortOnError"></a>

```csharp
private void ResetTransactionAbortOnError()
```

##### `ResetTransactionDefaultIsolationLevel` <a name="ResetTransactionDefaultIsolationLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTransactionDefaultIsolationLevel"></a>

```csharp
private void ResetTransactionDefaultIsolationLevel()
```

##### `ResetTwoDigitCenturyStart` <a name="ResetTwoDigitCenturyStart" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetTwoDigitCenturyStart"></a>

```csharp
private void ResetTwoDigitCenturyStart()
```

##### `ResetUnsupportedDdlAction` <a name="ResetUnsupportedDdlAction" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUnsupportedDdlAction"></a>

```csharp
private void ResetUnsupportedDdlAction()
```

##### `ResetUseCachedResult` <a name="ResetUseCachedResult" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUseCachedResult"></a>

```csharp
private void ResetUseCachedResult()
```

##### `ResetUserTaskManagedInitialWarehouseSize` <a name="ResetUserTaskManagedInitialWarehouseSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUserTaskManagedInitialWarehouseSize"></a>

```csharp
private void ResetUserTaskManagedInitialWarehouseSize()
```

##### `ResetUserTaskMinimumTriggerIntervalInSeconds` <a name="ResetUserTaskMinimumTriggerIntervalInSeconds" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUserTaskMinimumTriggerIntervalInSeconds"></a>

```csharp
private void ResetUserTaskMinimumTriggerIntervalInSeconds()
```

##### `ResetUserTaskTimeoutMs` <a name="ResetUserTaskTimeoutMs" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUserTaskTimeoutMs"></a>

```csharp
private void ResetUserTaskTimeoutMs()
```

##### `ResetUseWorkspacesForSql` <a name="ResetUseWorkspacesForSql" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetUseWorkspacesForSql"></a>

```csharp
private void ResetUseWorkspacesForSql()
```

##### `ResetWeekOfYearPolicy` <a name="ResetWeekOfYearPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetWeekOfYearPolicy"></a>

```csharp
private void ResetWeekOfYearPolicy()
```

##### `ResetWeekStart` <a name="ResetWeekStart" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.resetWeekStart"></a>

```csharp
private void ResetWeekStart()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.isTerraformResource">IsTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a CurrentOrganizationAccount resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.isConstruct"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

CurrentOrganizationAccount.IsConstruct(object X);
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

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.isConstruct.parameter.x"></a>

- *Type:* object

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.isTerraformElement"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

CurrentOrganizationAccount.IsTerraformElement(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.isTerraformElement.parameter.x"></a>

- *Type:* object

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.isTerraformResource"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

CurrentOrganizationAccount.IsTerraformResource(object X);
```

###### `X`<sup>Required</sup> <a name="X" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.isTerraformResource.parameter.x"></a>

- *Type:* object

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.generateConfigForImport"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

CurrentOrganizationAccount.GenerateConfigForImport(Construct Scope, string ImportToId, string ImportFromId, TerraformProvider Provider = null);
```

Generates CDKTN code for importing a CurrentOrganizationAccount resource upon running "cdktn plan <stack-name>".

###### `Scope`<sup>Required</sup> <a name="Scope" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.generateConfigForImport.parameter.scope"></a>

- *Type:* Constructs.Construct

The scope in which to define this construct.

---

###### `ImportToId`<sup>Required</sup> <a name="ImportToId" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.generateConfigForImport.parameter.importToId"></a>

- *Type:* string

The construct id used in the generated config for the CurrentOrganizationAccount to import.

---

###### `ImportFromId`<sup>Required</sup> <a name="ImportFromId" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.generateConfigForImport.parameter.importFromId"></a>

- *Type:* string

The id of the existing CurrentOrganizationAccount that should be imported.

Refer to the {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#import | import section} in the documentation of this resource for the id to use

---

###### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.generateConfigForImport.parameter.provider"></a>

- *Type:* Io.Cdktn.TerraformProvider

? Optional instance of the provider where the CurrentOrganizationAccount to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.node">Node</a></code> | <code>Constructs.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cdktfStack">CdktfStack</a></code> | <code>Io.Cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>System.Collections.Generic.IDictionary<string, object></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.terraformResourceType">TerraformResourceType</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>Io.Cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dependsOn">DependsOn</a></code> | <code>string[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.showOutput">ShowOutput</a></code> | <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList">CurrentOrganizationAccountShowOutputList</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference">CurrentOrganizationAccountTimeoutsOutputReference</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.abortDetachedQueryInput">AbortDetachedQueryInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.activePythonProfilerInput">ActivePythonProfilerInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowBindValuesAccessInput">AllowBindValuesAccessInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowClientMfaCachingInput">AllowClientMfaCachingInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowedSpcsWorkloadTypesInput">AllowedSpcsWorkloadTypesInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowIdTokenInput">AllowIdTokenInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.autocommitInput">AutocommitInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.baseLocationPrefixInput">BaseLocationPrefixInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.binaryInputFormatInput">BinaryInputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.binaryOutputFormatInput">BinaryOutputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.catalogInput">CatalogInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.catalogSyncInput">CatalogSyncInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientEnableLogInfoStatementParametersInput">ClientEnableLogInfoStatementParametersInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientEncryptionKeySizeInput">ClientEncryptionKeySizeInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMemoryLimitInput">ClientMemoryLimitInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMetadataRequestUseConnectionCtxInput">ClientMetadataRequestUseConnectionCtxInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMetadataUseSessionDatabaseInput">ClientMetadataUseSessionDatabaseInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientPrefetchThreadsInput">ClientPrefetchThreadsInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientResultChunkSizeInput">ClientResultChunkSizeInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientResultColumnCaseInsensitiveInput">ClientResultColumnCaseInsensitiveInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientSessionKeepAliveHeartbeatFrequencyInput">ClientSessionKeepAliveHeartbeatFrequencyInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientSessionKeepAliveInput">ClientSessionKeepAliveInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientTimestampTypeMappingInput">ClientTimestampTypeMappingInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.commentInput">CommentInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeCliDailyEstCreditLimitPerUserInput">CortexCodeCliDailyEstCreditLimitPerUserInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeDesktopDailyEstCreditLimitPerUserInput">CortexCodeDesktopDailyEstCreditLimitPerUserInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeSnowsightDailyEstCreditLimitPerUserInput">CortexCodeSnowsightDailyEstCreditLimitPerUserInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexEnabledCrossRegionInput">CortexEnabledCrossRegionInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexModelsAllowlistInput">CortexModelsAllowlistInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.csvTimestampFormatInput">CsvTimestampFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dataMetricScheduleInput">DataMetricScheduleInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dataRetentionTimeInDaysInput">DataRetentionTimeInDaysInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dateInputFormatInput">DateInputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dateOutputFormatInput">DateOutputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultDbtVersionInput">DefaultDbtVersionInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultDdlCollationInput">DefaultDdlCollationInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNotebookComputePoolCpuInput">DefaultNotebookComputePoolCpuInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNotebookComputePoolGpuInput">DefaultNotebookComputePoolGpuInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNullOrderingInput">DefaultNullOrderingInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultStreamlitComputePoolInput">DefaultStreamlitComputePoolInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultStreamlitNotebookWarehouseInput">DefaultStreamlitNotebookWarehouseInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disableUiDownloadButtonInput">DisableUiDownloadButtonInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disableUserPrivilegeGrantsInput">DisableUserPrivilegeGrantsInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disallowedSpcsWorkloadTypesInput">DisallowedSpcsWorkloadTypesInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableAutomaticSensitiveDataClassificationLogInput">EnableAutomaticSensitiveDataClassificationLogInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableBudgetEventLoggingInput">EnableBudgetEventLoggingInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableCortexAnalystInput">EnableCortexAnalystInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableDataCompactionInput">EnableDataCompactionInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableEgressCostOptimizerInput">EnableEgressCostOptimizerInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableGetDdlUseDataTypeAliasInput">EnableGetDdlUseDataTypeAliasInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableIcebergMergeOnReadInput">EnableIcebergMergeOnReadInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableIdentifierFirstLoginInput">EnableIdentifierFirstLoginInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableInternalStagesPrivatelinkInput">EnableInternalStagesPrivatelinkInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableNotebookCreationInPersonalDbInput">EnableNotebookCreationInPersonalDbInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enablePerAccountAppServicePrivatelinkUrlInput">EnablePerAccountAppServicePrivatelinkUrlInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableSpcsBlockStorageSnowflakeFullEncryptionEnforcementInput">EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcementInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTagPropagationEventLoggingInput">EnableTagPropagationEventLoggingInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTriSecretAndRekeyOptOutForImageRepositoryInput">EnableTriSecretAndRekeyOptOutForImageRepositoryInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTriSecretAndRekeyOptOutForSpcsBlockStorageInput">EnableTriSecretAndRekeyOptOutForSpcsBlockStorageInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnhandledExceptionsReportingInput">EnableUnhandledExceptionsReportingInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnloadPhysicalTypeOptimizationInput">EnableUnloadPhysicalTypeOptimizationInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnredactedQuerySyntaxErrorInput">EnableUnredactedQuerySyntaxErrorInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnredactedSecureObjectErrorInput">EnableUnredactedSecureObjectErrorInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enforceNetworkRulesForInternalStagesInput">EnforceNetworkRulesForInternalStagesInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.errorOnNondeterministicMergeInput">ErrorOnNondeterministicMergeInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.errorOnNondeterministicUpdateInput">ErrorOnNondeterministicUpdateInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.eventTableInput">EventTableInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.externalOauthAddPrivilegedRolesToBlockedListInput">ExternalOauthAddPrivilegedRolesToBlockedListInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.externalVolumeInput">ExternalVolumeInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.geographyOutputFormatInput">GeographyOutputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.geometryOutputFormatInput">GeometryOutputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.hybridTableLockTimeoutInput">HybridTableLockTimeoutInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.icebergVersionDefaultInput">IcebergVersionDefaultInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.idInput">IdInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.initialReplicationSizeLimitInTbInput">InitialReplicationSizeLimitInTbInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcTreatDecimalAsIntInput">JdbcTreatDecimalAsIntInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcTreatTimestampNtzAsUtcInput">JdbcTreatTimestampNtzAsUtcInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcUseSessionTimezoneInput">JdbcUseSessionTimezoneInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jsonIndentInput">JsonIndentInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jsTreatIntegerAsBigintInput">JsTreatIntegerAsBigintInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.listingAutoFulfillmentReplicationRefreshScheduleInput">ListingAutoFulfillmentReplicationRefreshScheduleInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.lockTimeoutInput">LockTimeoutInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.logEventLevelInput">LogEventLevelInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.logLevelInput">LogLevelInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.maxConcurrencyLevelInput">MaxConcurrencyLevelInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.maxDataExtensionTimeInDaysInput">MaxDataExtensionTimeInDaysInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.metricLevelInput">MetricLevelInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.minDataRetentionTimeInDaysInput">MinDataRetentionTimeInDaysInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.multiStatementCountInput">MultiStatementCountInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.nameInput">NameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.networkPolicyInput">NetworkPolicyInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.noorderSequenceAsDefaultInput">NoorderSequenceAsDefaultInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.oauthAddPrivilegedRolesToBlockedListInput">OauthAddPrivilegedRolesToBlockedListInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.odbcTreatDecimalAsIntInput">OdbcTreatDecimalAsIntInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.passwordPolicyInput">PasswordPolicyInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.periodicDataRekeyingInput">PeriodicDataRekeyingInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pipeExecutionPausedInput">PipeExecutionPausedInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.preventUnloadToInlineUrlInput">PreventUnloadToInlineUrlInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.preventUnloadToInternalStagesInput">PreventUnloadToInternalStagesInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pythonProfilerModulesInput">PythonProfilerModulesInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pythonProfilerTargetStageInput">PythonProfilerTargetStageInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.queryTagInput">QueryTagInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.quotedIdentifiersIgnoreCaseInput">QuotedIdentifiersIgnoreCaseInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.readConsistencyModeInput">ReadConsistencyModeInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.replaceInvalidCharactersInput">ReplaceInvalidCharactersInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.requireStorageIntegrationForStageCreationInput">RequireStorageIntegrationForStageCreationInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.requireStorageIntegrationForStageOperationInput">RequireStorageIntegrationForStageOperationInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.resourceMonitorInput">ResourceMonitorInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.rowsPerResultsetInput">RowsPerResultsetInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.rowTimestampDefaultInput">RowTimestampDefaultInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.s3StageVpceDnsNameInput">S3StageVpceDnsNameInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.searchPathInput">SearchPathInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serverlessTaskMaxStatementSizeInput">ServerlessTaskMaxStatementSizeInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serverlessTaskMinStatementSizeInput">ServerlessTaskMinStatementSizeInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serviceCallerTokenValiditySecsInput">ServiceCallerTokenValiditySecsInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.sessionPolicyInput">SessionPolicyInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.simulatedDataSharingConsumerInput">SimulatedDataSharingConsumerInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.sqlTraceQueryTextInput">SqlTraceQueryTextInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.ssoLoginPageInput">SsoLoginPageInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.statementQueuedTimeoutInSecondsInput">StatementQueuedTimeoutInSecondsInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.statementTimeoutInSecondsInput">StatementTimeoutInSecondsInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.storageSerializationPolicyInput">StorageSerializationPolicyInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.strictJsonOutputInput">StrictJsonOutputInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.suspendTaskAfterNumFailuresInput">SuspendTaskAfterNumFailuresInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.taskAutoRetryAttemptsInput">TaskAutoRetryAttemptsInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeInputFormatInput">TimeInputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeOutputFormatInput">TimeOutputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeoutsInput">TimeoutsInput</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts">CurrentOrganizationAccountTimeouts</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampDayIsAlways24HInput">TimestampDayIsAlways24HInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampInputFormatInput">TimestampInputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampLtzOutputFormatInput">TimestampLtzOutputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampNtzOutputFormatInput">TimestampNtzOutputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampOutputFormatInput">TimestampOutputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampTypeMappingInput">TimestampTypeMappingInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampTzOutputFormatInput">TimestampTzOutputFormatInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timezoneInput">TimezoneInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.traceLevelInput">TraceLevelInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.transactionAbortOnErrorInput">TransactionAbortOnErrorInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.transactionDefaultIsolationLevelInput">TransactionDefaultIsolationLevelInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.twoDigitCenturyStartInput">TwoDigitCenturyStartInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.unsupportedDdlActionInput">UnsupportedDdlActionInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.useCachedResultInput">UseCachedResultInput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskManagedInitialWarehouseSizeInput">UserTaskManagedInitialWarehouseSizeInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskMinimumTriggerIntervalInSecondsInput">UserTaskMinimumTriggerIntervalInSecondsInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskTimeoutMsInput">UserTaskTimeoutMsInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.useWorkspacesForSqlInput">UseWorkspacesForSqlInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.weekOfYearPolicyInput">WeekOfYearPolicyInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.weekStartInput">WeekStartInput</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.abortDetachedQuery">AbortDetachedQuery</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.activePythonProfiler">ActivePythonProfiler</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowBindValuesAccess">AllowBindValuesAccess</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowClientMfaCaching">AllowClientMfaCaching</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowedSpcsWorkloadTypes">AllowedSpcsWorkloadTypes</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowIdToken">AllowIdToken</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.autocommit">Autocommit</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.baseLocationPrefix">BaseLocationPrefix</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.binaryInputFormat">BinaryInputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.binaryOutputFormat">BinaryOutputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.catalog">Catalog</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.catalogSync">CatalogSync</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientEnableLogInfoStatementParameters">ClientEnableLogInfoStatementParameters</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientEncryptionKeySize">ClientEncryptionKeySize</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMemoryLimit">ClientMemoryLimit</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMetadataRequestUseConnectionCtx">ClientMetadataRequestUseConnectionCtx</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMetadataUseSessionDatabase">ClientMetadataUseSessionDatabase</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientPrefetchThreads">ClientPrefetchThreads</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientResultChunkSize">ClientResultChunkSize</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientResultColumnCaseInsensitive">ClientResultColumnCaseInsensitive</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientSessionKeepAlive">ClientSessionKeepAlive</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientSessionKeepAliveHeartbeatFrequency">ClientSessionKeepAliveHeartbeatFrequency</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientTimestampTypeMapping">ClientTimestampTypeMapping</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeCliDailyEstCreditLimitPerUser">CortexCodeCliDailyEstCreditLimitPerUser</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeDesktopDailyEstCreditLimitPerUser">CortexCodeDesktopDailyEstCreditLimitPerUser</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeSnowsightDailyEstCreditLimitPerUser">CortexCodeSnowsightDailyEstCreditLimitPerUser</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexEnabledCrossRegion">CortexEnabledCrossRegion</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexModelsAllowlist">CortexModelsAllowlist</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.csvTimestampFormat">CsvTimestampFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dataMetricSchedule">DataMetricSchedule</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dataRetentionTimeInDays">DataRetentionTimeInDays</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dateInputFormat">DateInputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dateOutputFormat">DateOutputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultDbtVersion">DefaultDbtVersion</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultDdlCollation">DefaultDdlCollation</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNotebookComputePoolCpu">DefaultNotebookComputePoolCpu</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNotebookComputePoolGpu">DefaultNotebookComputePoolGpu</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNullOrdering">DefaultNullOrdering</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultStreamlitComputePool">DefaultStreamlitComputePool</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultStreamlitNotebookWarehouse">DefaultStreamlitNotebookWarehouse</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disableUiDownloadButton">DisableUiDownloadButton</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disableUserPrivilegeGrants">DisableUserPrivilegeGrants</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disallowedSpcsWorkloadTypes">DisallowedSpcsWorkloadTypes</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableAutomaticSensitiveDataClassificationLog">EnableAutomaticSensitiveDataClassificationLog</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableBudgetEventLogging">EnableBudgetEventLogging</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableCortexAnalyst">EnableCortexAnalyst</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableDataCompaction">EnableDataCompaction</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableEgressCostOptimizer">EnableEgressCostOptimizer</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableGetDdlUseDataTypeAlias">EnableGetDdlUseDataTypeAlias</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableIcebergMergeOnRead">EnableIcebergMergeOnRead</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableIdentifierFirstLogin">EnableIdentifierFirstLogin</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableInternalStagesPrivatelink">EnableInternalStagesPrivatelink</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableNotebookCreationInPersonalDb">EnableNotebookCreationInPersonalDb</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enablePerAccountAppServicePrivatelinkUrl">EnablePerAccountAppServicePrivatelinkUrl</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableSpcsBlockStorageSnowflakeFullEncryptionEnforcement">EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTagPropagationEventLogging">EnableTagPropagationEventLogging</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTriSecretAndRekeyOptOutForImageRepository">EnableTriSecretAndRekeyOptOutForImageRepository</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTriSecretAndRekeyOptOutForSpcsBlockStorage">EnableTriSecretAndRekeyOptOutForSpcsBlockStorage</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnhandledExceptionsReporting">EnableUnhandledExceptionsReporting</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnloadPhysicalTypeOptimization">EnableUnloadPhysicalTypeOptimization</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnredactedQuerySyntaxError">EnableUnredactedQuerySyntaxError</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnredactedSecureObjectError">EnableUnredactedSecureObjectError</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enforceNetworkRulesForInternalStages">EnforceNetworkRulesForInternalStages</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.errorOnNondeterministicMerge">ErrorOnNondeterministicMerge</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.errorOnNondeterministicUpdate">ErrorOnNondeterministicUpdate</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.eventTable">EventTable</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.externalOauthAddPrivilegedRolesToBlockedList">ExternalOauthAddPrivilegedRolesToBlockedList</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.externalVolume">ExternalVolume</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.geographyOutputFormat">GeographyOutputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.geometryOutputFormat">GeometryOutputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.hybridTableLockTimeout">HybridTableLockTimeout</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.icebergVersionDefault">IcebergVersionDefault</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.id">Id</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.initialReplicationSizeLimitInTb">InitialReplicationSizeLimitInTb</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcTreatDecimalAsInt">JdbcTreatDecimalAsInt</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcTreatTimestampNtzAsUtc">JdbcTreatTimestampNtzAsUtc</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcUseSessionTimezone">JdbcUseSessionTimezone</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jsonIndent">JsonIndent</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jsTreatIntegerAsBigint">JsTreatIntegerAsBigint</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.listingAutoFulfillmentReplicationRefreshSchedule">ListingAutoFulfillmentReplicationRefreshSchedule</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.lockTimeout">LockTimeout</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.logEventLevel">LogEventLevel</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.logLevel">LogLevel</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.maxConcurrencyLevel">MaxConcurrencyLevel</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.maxDataExtensionTimeInDays">MaxDataExtensionTimeInDays</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.metricLevel">MetricLevel</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.minDataRetentionTimeInDays">MinDataRetentionTimeInDays</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.multiStatementCount">MultiStatementCount</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.name">Name</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.networkPolicy">NetworkPolicy</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.noorderSequenceAsDefault">NoorderSequenceAsDefault</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.oauthAddPrivilegedRolesToBlockedList">OauthAddPrivilegedRolesToBlockedList</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.odbcTreatDecimalAsInt">OdbcTreatDecimalAsInt</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.passwordPolicy">PasswordPolicy</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.periodicDataRekeying">PeriodicDataRekeying</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pipeExecutionPaused">PipeExecutionPaused</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.preventUnloadToInlineUrl">PreventUnloadToInlineUrl</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.preventUnloadToInternalStages">PreventUnloadToInternalStages</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pythonProfilerModules">PythonProfilerModules</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pythonProfilerTargetStage">PythonProfilerTargetStage</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.queryTag">QueryTag</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.quotedIdentifiersIgnoreCase">QuotedIdentifiersIgnoreCase</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.readConsistencyMode">ReadConsistencyMode</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.replaceInvalidCharacters">ReplaceInvalidCharacters</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.requireStorageIntegrationForStageCreation">RequireStorageIntegrationForStageCreation</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.requireStorageIntegrationForStageOperation">RequireStorageIntegrationForStageOperation</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.resourceMonitor">ResourceMonitor</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.rowsPerResultset">RowsPerResultset</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.rowTimestampDefault">RowTimestampDefault</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.s3StageVpceDnsName">S3StageVpceDnsName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.searchPath">SearchPath</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serverlessTaskMaxStatementSize">ServerlessTaskMaxStatementSize</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serverlessTaskMinStatementSize">ServerlessTaskMinStatementSize</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serviceCallerTokenValiditySecs">ServiceCallerTokenValiditySecs</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.sessionPolicy">SessionPolicy</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.simulatedDataSharingConsumer">SimulatedDataSharingConsumer</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.sqlTraceQueryText">SqlTraceQueryText</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.ssoLoginPage">SsoLoginPage</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.statementQueuedTimeoutInSeconds">StatementQueuedTimeoutInSeconds</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.statementTimeoutInSeconds">StatementTimeoutInSeconds</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.storageSerializationPolicy">StorageSerializationPolicy</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.strictJsonOutput">StrictJsonOutput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.suspendTaskAfterNumFailures">SuspendTaskAfterNumFailures</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.taskAutoRetryAttempts">TaskAutoRetryAttempts</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeInputFormat">TimeInputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeOutputFormat">TimeOutputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampDayIsAlways24H">TimestampDayIsAlways24H</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampInputFormat">TimestampInputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampLtzOutputFormat">TimestampLtzOutputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampNtzOutputFormat">TimestampNtzOutputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampOutputFormat">TimestampOutputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampTypeMapping">TimestampTypeMapping</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampTzOutputFormat">TimestampTzOutputFormat</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timezone">Timezone</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.traceLevel">TraceLevel</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.transactionAbortOnError">TransactionAbortOnError</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.transactionDefaultIsolationLevel">TransactionDefaultIsolationLevel</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.twoDigitCenturyStart">TwoDigitCenturyStart</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.unsupportedDdlAction">UnsupportedDdlAction</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.useCachedResult">UseCachedResult</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskManagedInitialWarehouseSize">UserTaskManagedInitialWarehouseSize</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskMinimumTriggerIntervalInSeconds">UserTaskMinimumTriggerIntervalInSeconds</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskTimeoutMs">UserTaskTimeoutMs</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.useWorkspacesForSql">UseWorkspacesForSql</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.weekOfYearPolicy">WeekOfYearPolicy</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.weekStart">WeekStart</a></code> | <code>double</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.node"></a>

```csharp
public Node Node { get; }
```

- *Type:* Constructs.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cdktfStack"></a>

```csharp
public TerraformStack CdktfStack { get; }
```

- *Type:* Io.Cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.friendlyUniqueId"></a>

```csharp
public string FriendlyUniqueId { get; }
```

- *Type:* string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.terraformMetaArguments"></a>

```csharp
public System.Collections.Generic.IDictionary<string, object> TerraformMetaArguments { get; }
```

- *Type:* System.Collections.Generic.IDictionary<string, object>

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.terraformResourceType"></a>

```csharp
public string TerraformResourceType { get; }
```

- *Type:* string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.terraformGeneratorMetadata"></a>

```csharp
public TerraformProviderGeneratorMetadata TerraformGeneratorMetadata { get; }
```

- *Type:* Io.Cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.count"></a>

```csharp
public double|TerraformCount Count { get; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dependsOn"></a>

```csharp
public string[] DependsOn { get; }
```

- *Type:* string[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.provider"></a>

```csharp
public TerraformProvider Provider { get; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `ShowOutput`<sup>Required</sup> <a name="ShowOutput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.showOutput"></a>

```csharp
public CurrentOrganizationAccountShowOutputList ShowOutput { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList">CurrentOrganizationAccountShowOutputList</a>

---

##### `Timeouts`<sup>Required</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeouts"></a>

```csharp
public CurrentOrganizationAccountTimeoutsOutputReference Timeouts { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference">CurrentOrganizationAccountTimeoutsOutputReference</a>

---

##### `AbortDetachedQueryInput`<sup>Optional</sup> <a name="AbortDetachedQueryInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.abortDetachedQueryInput"></a>

```csharp
public bool|IResolvable AbortDetachedQueryInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ActivePythonProfilerInput`<sup>Optional</sup> <a name="ActivePythonProfilerInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.activePythonProfilerInput"></a>

```csharp
public string ActivePythonProfilerInput { get; }
```

- *Type:* string

---

##### `AllowBindValuesAccessInput`<sup>Optional</sup> <a name="AllowBindValuesAccessInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowBindValuesAccessInput"></a>

```csharp
public bool|IResolvable AllowBindValuesAccessInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `AllowClientMfaCachingInput`<sup>Optional</sup> <a name="AllowClientMfaCachingInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowClientMfaCachingInput"></a>

```csharp
public bool|IResolvable AllowClientMfaCachingInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `AllowedSpcsWorkloadTypesInput`<sup>Optional</sup> <a name="AllowedSpcsWorkloadTypesInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowedSpcsWorkloadTypesInput"></a>

```csharp
public string AllowedSpcsWorkloadTypesInput { get; }
```

- *Type:* string

---

##### `AllowIdTokenInput`<sup>Optional</sup> <a name="AllowIdTokenInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowIdTokenInput"></a>

```csharp
public bool|IResolvable AllowIdTokenInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `AutocommitInput`<sup>Optional</sup> <a name="AutocommitInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.autocommitInput"></a>

```csharp
public bool|IResolvable AutocommitInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `BaseLocationPrefixInput`<sup>Optional</sup> <a name="BaseLocationPrefixInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.baseLocationPrefixInput"></a>

```csharp
public string BaseLocationPrefixInput { get; }
```

- *Type:* string

---

##### `BinaryInputFormatInput`<sup>Optional</sup> <a name="BinaryInputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.binaryInputFormatInput"></a>

```csharp
public string BinaryInputFormatInput { get; }
```

- *Type:* string

---

##### `BinaryOutputFormatInput`<sup>Optional</sup> <a name="BinaryOutputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.binaryOutputFormatInput"></a>

```csharp
public string BinaryOutputFormatInput { get; }
```

- *Type:* string

---

##### `CatalogInput`<sup>Optional</sup> <a name="CatalogInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.catalogInput"></a>

```csharp
public string CatalogInput { get; }
```

- *Type:* string

---

##### `CatalogSyncInput`<sup>Optional</sup> <a name="CatalogSyncInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.catalogSyncInput"></a>

```csharp
public string CatalogSyncInput { get; }
```

- *Type:* string

---

##### `ClientEnableLogInfoStatementParametersInput`<sup>Optional</sup> <a name="ClientEnableLogInfoStatementParametersInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientEnableLogInfoStatementParametersInput"></a>

```csharp
public bool|IResolvable ClientEnableLogInfoStatementParametersInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientEncryptionKeySizeInput`<sup>Optional</sup> <a name="ClientEncryptionKeySizeInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientEncryptionKeySizeInput"></a>

```csharp
public double ClientEncryptionKeySizeInput { get; }
```

- *Type:* double

---

##### `ClientMemoryLimitInput`<sup>Optional</sup> <a name="ClientMemoryLimitInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMemoryLimitInput"></a>

```csharp
public double ClientMemoryLimitInput { get; }
```

- *Type:* double

---

##### `ClientMetadataRequestUseConnectionCtxInput`<sup>Optional</sup> <a name="ClientMetadataRequestUseConnectionCtxInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMetadataRequestUseConnectionCtxInput"></a>

```csharp
public bool|IResolvable ClientMetadataRequestUseConnectionCtxInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientMetadataUseSessionDatabaseInput`<sup>Optional</sup> <a name="ClientMetadataUseSessionDatabaseInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMetadataUseSessionDatabaseInput"></a>

```csharp
public bool|IResolvable ClientMetadataUseSessionDatabaseInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientPrefetchThreadsInput`<sup>Optional</sup> <a name="ClientPrefetchThreadsInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientPrefetchThreadsInput"></a>

```csharp
public double ClientPrefetchThreadsInput { get; }
```

- *Type:* double

---

##### `ClientResultChunkSizeInput`<sup>Optional</sup> <a name="ClientResultChunkSizeInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientResultChunkSizeInput"></a>

```csharp
public double ClientResultChunkSizeInput { get; }
```

- *Type:* double

---

##### `ClientResultColumnCaseInsensitiveInput`<sup>Optional</sup> <a name="ClientResultColumnCaseInsensitiveInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientResultColumnCaseInsensitiveInput"></a>

```csharp
public bool|IResolvable ClientResultColumnCaseInsensitiveInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientSessionKeepAliveHeartbeatFrequencyInput`<sup>Optional</sup> <a name="ClientSessionKeepAliveHeartbeatFrequencyInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientSessionKeepAliveHeartbeatFrequencyInput"></a>

```csharp
public double ClientSessionKeepAliveHeartbeatFrequencyInput { get; }
```

- *Type:* double

---

##### `ClientSessionKeepAliveInput`<sup>Optional</sup> <a name="ClientSessionKeepAliveInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientSessionKeepAliveInput"></a>

```csharp
public bool|IResolvable ClientSessionKeepAliveInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientTimestampTypeMappingInput`<sup>Optional</sup> <a name="ClientTimestampTypeMappingInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientTimestampTypeMappingInput"></a>

```csharp
public string ClientTimestampTypeMappingInput { get; }
```

- *Type:* string

---

##### `CommentInput`<sup>Optional</sup> <a name="CommentInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.commentInput"></a>

```csharp
public string CommentInput { get; }
```

- *Type:* string

---

##### `CortexCodeCliDailyEstCreditLimitPerUserInput`<sup>Optional</sup> <a name="CortexCodeCliDailyEstCreditLimitPerUserInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeCliDailyEstCreditLimitPerUserInput"></a>

```csharp
public double CortexCodeCliDailyEstCreditLimitPerUserInput { get; }
```

- *Type:* double

---

##### `CortexCodeDesktopDailyEstCreditLimitPerUserInput`<sup>Optional</sup> <a name="CortexCodeDesktopDailyEstCreditLimitPerUserInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeDesktopDailyEstCreditLimitPerUserInput"></a>

```csharp
public double CortexCodeDesktopDailyEstCreditLimitPerUserInput { get; }
```

- *Type:* double

---

##### `CortexCodeSnowsightDailyEstCreditLimitPerUserInput`<sup>Optional</sup> <a name="CortexCodeSnowsightDailyEstCreditLimitPerUserInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeSnowsightDailyEstCreditLimitPerUserInput"></a>

```csharp
public double CortexCodeSnowsightDailyEstCreditLimitPerUserInput { get; }
```

- *Type:* double

---

##### `CortexEnabledCrossRegionInput`<sup>Optional</sup> <a name="CortexEnabledCrossRegionInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexEnabledCrossRegionInput"></a>

```csharp
public string CortexEnabledCrossRegionInput { get; }
```

- *Type:* string

---

##### `CortexModelsAllowlistInput`<sup>Optional</sup> <a name="CortexModelsAllowlistInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexModelsAllowlistInput"></a>

```csharp
public string CortexModelsAllowlistInput { get; }
```

- *Type:* string

---

##### `CsvTimestampFormatInput`<sup>Optional</sup> <a name="CsvTimestampFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.csvTimestampFormatInput"></a>

```csharp
public string CsvTimestampFormatInput { get; }
```

- *Type:* string

---

##### `DataMetricScheduleInput`<sup>Optional</sup> <a name="DataMetricScheduleInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dataMetricScheduleInput"></a>

```csharp
public string DataMetricScheduleInput { get; }
```

- *Type:* string

---

##### `DataRetentionTimeInDaysInput`<sup>Optional</sup> <a name="DataRetentionTimeInDaysInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dataRetentionTimeInDaysInput"></a>

```csharp
public double DataRetentionTimeInDaysInput { get; }
```

- *Type:* double

---

##### `DateInputFormatInput`<sup>Optional</sup> <a name="DateInputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dateInputFormatInput"></a>

```csharp
public string DateInputFormatInput { get; }
```

- *Type:* string

---

##### `DateOutputFormatInput`<sup>Optional</sup> <a name="DateOutputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dateOutputFormatInput"></a>

```csharp
public string DateOutputFormatInput { get; }
```

- *Type:* string

---

##### `DefaultDbtVersionInput`<sup>Optional</sup> <a name="DefaultDbtVersionInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultDbtVersionInput"></a>

```csharp
public string DefaultDbtVersionInput { get; }
```

- *Type:* string

---

##### `DefaultDdlCollationInput`<sup>Optional</sup> <a name="DefaultDdlCollationInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultDdlCollationInput"></a>

```csharp
public string DefaultDdlCollationInput { get; }
```

- *Type:* string

---

##### `DefaultNotebookComputePoolCpuInput`<sup>Optional</sup> <a name="DefaultNotebookComputePoolCpuInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNotebookComputePoolCpuInput"></a>

```csharp
public string DefaultNotebookComputePoolCpuInput { get; }
```

- *Type:* string

---

##### `DefaultNotebookComputePoolGpuInput`<sup>Optional</sup> <a name="DefaultNotebookComputePoolGpuInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNotebookComputePoolGpuInput"></a>

```csharp
public string DefaultNotebookComputePoolGpuInput { get; }
```

- *Type:* string

---

##### `DefaultNullOrderingInput`<sup>Optional</sup> <a name="DefaultNullOrderingInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNullOrderingInput"></a>

```csharp
public string DefaultNullOrderingInput { get; }
```

- *Type:* string

---

##### `DefaultStreamlitComputePoolInput`<sup>Optional</sup> <a name="DefaultStreamlitComputePoolInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultStreamlitComputePoolInput"></a>

```csharp
public string DefaultStreamlitComputePoolInput { get; }
```

- *Type:* string

---

##### `DefaultStreamlitNotebookWarehouseInput`<sup>Optional</sup> <a name="DefaultStreamlitNotebookWarehouseInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultStreamlitNotebookWarehouseInput"></a>

```csharp
public string DefaultStreamlitNotebookWarehouseInput { get; }
```

- *Type:* string

---

##### `DisableUiDownloadButtonInput`<sup>Optional</sup> <a name="DisableUiDownloadButtonInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disableUiDownloadButtonInput"></a>

```csharp
public bool|IResolvable DisableUiDownloadButtonInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `DisableUserPrivilegeGrantsInput`<sup>Optional</sup> <a name="DisableUserPrivilegeGrantsInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disableUserPrivilegeGrantsInput"></a>

```csharp
public bool|IResolvable DisableUserPrivilegeGrantsInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `DisallowedSpcsWorkloadTypesInput`<sup>Optional</sup> <a name="DisallowedSpcsWorkloadTypesInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disallowedSpcsWorkloadTypesInput"></a>

```csharp
public string DisallowedSpcsWorkloadTypesInput { get; }
```

- *Type:* string

---

##### `EnableAutomaticSensitiveDataClassificationLogInput`<sup>Optional</sup> <a name="EnableAutomaticSensitiveDataClassificationLogInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableAutomaticSensitiveDataClassificationLogInput"></a>

```csharp
public bool|IResolvable EnableAutomaticSensitiveDataClassificationLogInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableBudgetEventLoggingInput`<sup>Optional</sup> <a name="EnableBudgetEventLoggingInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableBudgetEventLoggingInput"></a>

```csharp
public bool|IResolvable EnableBudgetEventLoggingInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableCortexAnalystInput`<sup>Optional</sup> <a name="EnableCortexAnalystInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableCortexAnalystInput"></a>

```csharp
public bool|IResolvable EnableCortexAnalystInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableDataCompactionInput`<sup>Optional</sup> <a name="EnableDataCompactionInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableDataCompactionInput"></a>

```csharp
public bool|IResolvable EnableDataCompactionInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableEgressCostOptimizerInput`<sup>Optional</sup> <a name="EnableEgressCostOptimizerInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableEgressCostOptimizerInput"></a>

```csharp
public bool|IResolvable EnableEgressCostOptimizerInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableGetDdlUseDataTypeAliasInput`<sup>Optional</sup> <a name="EnableGetDdlUseDataTypeAliasInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableGetDdlUseDataTypeAliasInput"></a>

```csharp
public bool|IResolvable EnableGetDdlUseDataTypeAliasInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableIcebergMergeOnReadInput`<sup>Optional</sup> <a name="EnableIcebergMergeOnReadInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableIcebergMergeOnReadInput"></a>

```csharp
public bool|IResolvable EnableIcebergMergeOnReadInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableIdentifierFirstLoginInput`<sup>Optional</sup> <a name="EnableIdentifierFirstLoginInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableIdentifierFirstLoginInput"></a>

```csharp
public bool|IResolvable EnableIdentifierFirstLoginInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableInternalStagesPrivatelinkInput`<sup>Optional</sup> <a name="EnableInternalStagesPrivatelinkInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableInternalStagesPrivatelinkInput"></a>

```csharp
public bool|IResolvable EnableInternalStagesPrivatelinkInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableNotebookCreationInPersonalDbInput`<sup>Optional</sup> <a name="EnableNotebookCreationInPersonalDbInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableNotebookCreationInPersonalDbInput"></a>

```csharp
public bool|IResolvable EnableNotebookCreationInPersonalDbInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnablePerAccountAppServicePrivatelinkUrlInput`<sup>Optional</sup> <a name="EnablePerAccountAppServicePrivatelinkUrlInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enablePerAccountAppServicePrivatelinkUrlInput"></a>

```csharp
public bool|IResolvable EnablePerAccountAppServicePrivatelinkUrlInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcementInput`<sup>Optional</sup> <a name="EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcementInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableSpcsBlockStorageSnowflakeFullEncryptionEnforcementInput"></a>

```csharp
public bool|IResolvable EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcementInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableTagPropagationEventLoggingInput`<sup>Optional</sup> <a name="EnableTagPropagationEventLoggingInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTagPropagationEventLoggingInput"></a>

```csharp
public bool|IResolvable EnableTagPropagationEventLoggingInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableTriSecretAndRekeyOptOutForImageRepositoryInput`<sup>Optional</sup> <a name="EnableTriSecretAndRekeyOptOutForImageRepositoryInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTriSecretAndRekeyOptOutForImageRepositoryInput"></a>

```csharp
public bool|IResolvable EnableTriSecretAndRekeyOptOutForImageRepositoryInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableTriSecretAndRekeyOptOutForSpcsBlockStorageInput`<sup>Optional</sup> <a name="EnableTriSecretAndRekeyOptOutForSpcsBlockStorageInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTriSecretAndRekeyOptOutForSpcsBlockStorageInput"></a>

```csharp
public bool|IResolvable EnableTriSecretAndRekeyOptOutForSpcsBlockStorageInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableUnhandledExceptionsReportingInput`<sup>Optional</sup> <a name="EnableUnhandledExceptionsReportingInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnhandledExceptionsReportingInput"></a>

```csharp
public bool|IResolvable EnableUnhandledExceptionsReportingInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableUnloadPhysicalTypeOptimizationInput`<sup>Optional</sup> <a name="EnableUnloadPhysicalTypeOptimizationInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnloadPhysicalTypeOptimizationInput"></a>

```csharp
public bool|IResolvable EnableUnloadPhysicalTypeOptimizationInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableUnredactedQuerySyntaxErrorInput`<sup>Optional</sup> <a name="EnableUnredactedQuerySyntaxErrorInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnredactedQuerySyntaxErrorInput"></a>

```csharp
public bool|IResolvable EnableUnredactedQuerySyntaxErrorInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableUnredactedSecureObjectErrorInput`<sup>Optional</sup> <a name="EnableUnredactedSecureObjectErrorInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnredactedSecureObjectErrorInput"></a>

```csharp
public bool|IResolvable EnableUnredactedSecureObjectErrorInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnforceNetworkRulesForInternalStagesInput`<sup>Optional</sup> <a name="EnforceNetworkRulesForInternalStagesInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enforceNetworkRulesForInternalStagesInput"></a>

```csharp
public bool|IResolvable EnforceNetworkRulesForInternalStagesInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ErrorOnNondeterministicMergeInput`<sup>Optional</sup> <a name="ErrorOnNondeterministicMergeInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.errorOnNondeterministicMergeInput"></a>

```csharp
public bool|IResolvable ErrorOnNondeterministicMergeInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ErrorOnNondeterministicUpdateInput`<sup>Optional</sup> <a name="ErrorOnNondeterministicUpdateInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.errorOnNondeterministicUpdateInput"></a>

```csharp
public bool|IResolvable ErrorOnNondeterministicUpdateInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EventTableInput`<sup>Optional</sup> <a name="EventTableInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.eventTableInput"></a>

```csharp
public string EventTableInput { get; }
```

- *Type:* string

---

##### `ExternalOauthAddPrivilegedRolesToBlockedListInput`<sup>Optional</sup> <a name="ExternalOauthAddPrivilegedRolesToBlockedListInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.externalOauthAddPrivilegedRolesToBlockedListInput"></a>

```csharp
public bool|IResolvable ExternalOauthAddPrivilegedRolesToBlockedListInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ExternalVolumeInput`<sup>Optional</sup> <a name="ExternalVolumeInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.externalVolumeInput"></a>

```csharp
public string ExternalVolumeInput { get; }
```

- *Type:* string

---

##### `GeographyOutputFormatInput`<sup>Optional</sup> <a name="GeographyOutputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.geographyOutputFormatInput"></a>

```csharp
public string GeographyOutputFormatInput { get; }
```

- *Type:* string

---

##### `GeometryOutputFormatInput`<sup>Optional</sup> <a name="GeometryOutputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.geometryOutputFormatInput"></a>

```csharp
public string GeometryOutputFormatInput { get; }
```

- *Type:* string

---

##### `HybridTableLockTimeoutInput`<sup>Optional</sup> <a name="HybridTableLockTimeoutInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.hybridTableLockTimeoutInput"></a>

```csharp
public double HybridTableLockTimeoutInput { get; }
```

- *Type:* double

---

##### `IcebergVersionDefaultInput`<sup>Optional</sup> <a name="IcebergVersionDefaultInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.icebergVersionDefaultInput"></a>

```csharp
public double IcebergVersionDefaultInput { get; }
```

- *Type:* double

---

##### `IdInput`<sup>Optional</sup> <a name="IdInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.idInput"></a>

```csharp
public string IdInput { get; }
```

- *Type:* string

---

##### `InitialReplicationSizeLimitInTbInput`<sup>Optional</sup> <a name="InitialReplicationSizeLimitInTbInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.initialReplicationSizeLimitInTbInput"></a>

```csharp
public string InitialReplicationSizeLimitInTbInput { get; }
```

- *Type:* string

---

##### `JdbcTreatDecimalAsIntInput`<sup>Optional</sup> <a name="JdbcTreatDecimalAsIntInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcTreatDecimalAsIntInput"></a>

```csharp
public bool|IResolvable JdbcTreatDecimalAsIntInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `JdbcTreatTimestampNtzAsUtcInput`<sup>Optional</sup> <a name="JdbcTreatTimestampNtzAsUtcInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcTreatTimestampNtzAsUtcInput"></a>

```csharp
public bool|IResolvable JdbcTreatTimestampNtzAsUtcInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `JdbcUseSessionTimezoneInput`<sup>Optional</sup> <a name="JdbcUseSessionTimezoneInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcUseSessionTimezoneInput"></a>

```csharp
public bool|IResolvable JdbcUseSessionTimezoneInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `JsonIndentInput`<sup>Optional</sup> <a name="JsonIndentInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jsonIndentInput"></a>

```csharp
public double JsonIndentInput { get; }
```

- *Type:* double

---

##### `JsTreatIntegerAsBigintInput`<sup>Optional</sup> <a name="JsTreatIntegerAsBigintInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jsTreatIntegerAsBigintInput"></a>

```csharp
public bool|IResolvable JsTreatIntegerAsBigintInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ListingAutoFulfillmentReplicationRefreshScheduleInput`<sup>Optional</sup> <a name="ListingAutoFulfillmentReplicationRefreshScheduleInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.listingAutoFulfillmentReplicationRefreshScheduleInput"></a>

```csharp
public string ListingAutoFulfillmentReplicationRefreshScheduleInput { get; }
```

- *Type:* string

---

##### `LockTimeoutInput`<sup>Optional</sup> <a name="LockTimeoutInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.lockTimeoutInput"></a>

```csharp
public double LockTimeoutInput { get; }
```

- *Type:* double

---

##### `LogEventLevelInput`<sup>Optional</sup> <a name="LogEventLevelInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.logEventLevelInput"></a>

```csharp
public string LogEventLevelInput { get; }
```

- *Type:* string

---

##### `LogLevelInput`<sup>Optional</sup> <a name="LogLevelInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.logLevelInput"></a>

```csharp
public string LogLevelInput { get; }
```

- *Type:* string

---

##### `MaxConcurrencyLevelInput`<sup>Optional</sup> <a name="MaxConcurrencyLevelInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.maxConcurrencyLevelInput"></a>

```csharp
public double MaxConcurrencyLevelInput { get; }
```

- *Type:* double

---

##### `MaxDataExtensionTimeInDaysInput`<sup>Optional</sup> <a name="MaxDataExtensionTimeInDaysInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.maxDataExtensionTimeInDaysInput"></a>

```csharp
public double MaxDataExtensionTimeInDaysInput { get; }
```

- *Type:* double

---

##### `MetricLevelInput`<sup>Optional</sup> <a name="MetricLevelInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.metricLevelInput"></a>

```csharp
public string MetricLevelInput { get; }
```

- *Type:* string

---

##### `MinDataRetentionTimeInDaysInput`<sup>Optional</sup> <a name="MinDataRetentionTimeInDaysInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.minDataRetentionTimeInDaysInput"></a>

```csharp
public double MinDataRetentionTimeInDaysInput { get; }
```

- *Type:* double

---

##### `MultiStatementCountInput`<sup>Optional</sup> <a name="MultiStatementCountInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.multiStatementCountInput"></a>

```csharp
public double MultiStatementCountInput { get; }
```

- *Type:* double

---

##### `NameInput`<sup>Optional</sup> <a name="NameInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.nameInput"></a>

```csharp
public string NameInput { get; }
```

- *Type:* string

---

##### `NetworkPolicyInput`<sup>Optional</sup> <a name="NetworkPolicyInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.networkPolicyInput"></a>

```csharp
public string NetworkPolicyInput { get; }
```

- *Type:* string

---

##### `NoorderSequenceAsDefaultInput`<sup>Optional</sup> <a name="NoorderSequenceAsDefaultInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.noorderSequenceAsDefaultInput"></a>

```csharp
public bool|IResolvable NoorderSequenceAsDefaultInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `OauthAddPrivilegedRolesToBlockedListInput`<sup>Optional</sup> <a name="OauthAddPrivilegedRolesToBlockedListInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.oauthAddPrivilegedRolesToBlockedListInput"></a>

```csharp
public bool|IResolvable OauthAddPrivilegedRolesToBlockedListInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `OdbcTreatDecimalAsIntInput`<sup>Optional</sup> <a name="OdbcTreatDecimalAsIntInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.odbcTreatDecimalAsIntInput"></a>

```csharp
public bool|IResolvable OdbcTreatDecimalAsIntInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PasswordPolicyInput`<sup>Optional</sup> <a name="PasswordPolicyInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.passwordPolicyInput"></a>

```csharp
public string PasswordPolicyInput { get; }
```

- *Type:* string

---

##### `PeriodicDataRekeyingInput`<sup>Optional</sup> <a name="PeriodicDataRekeyingInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.periodicDataRekeyingInput"></a>

```csharp
public bool|IResolvable PeriodicDataRekeyingInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PipeExecutionPausedInput`<sup>Optional</sup> <a name="PipeExecutionPausedInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pipeExecutionPausedInput"></a>

```csharp
public bool|IResolvable PipeExecutionPausedInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PreventUnloadToInlineUrlInput`<sup>Optional</sup> <a name="PreventUnloadToInlineUrlInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.preventUnloadToInlineUrlInput"></a>

```csharp
public bool|IResolvable PreventUnloadToInlineUrlInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PreventUnloadToInternalStagesInput`<sup>Optional</sup> <a name="PreventUnloadToInternalStagesInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.preventUnloadToInternalStagesInput"></a>

```csharp
public bool|IResolvable PreventUnloadToInternalStagesInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PythonProfilerModulesInput`<sup>Optional</sup> <a name="PythonProfilerModulesInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pythonProfilerModulesInput"></a>

```csharp
public string PythonProfilerModulesInput { get; }
```

- *Type:* string

---

##### `PythonProfilerTargetStageInput`<sup>Optional</sup> <a name="PythonProfilerTargetStageInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pythonProfilerTargetStageInput"></a>

```csharp
public string PythonProfilerTargetStageInput { get; }
```

- *Type:* string

---

##### `QueryTagInput`<sup>Optional</sup> <a name="QueryTagInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.queryTagInput"></a>

```csharp
public string QueryTagInput { get; }
```

- *Type:* string

---

##### `QuotedIdentifiersIgnoreCaseInput`<sup>Optional</sup> <a name="QuotedIdentifiersIgnoreCaseInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.quotedIdentifiersIgnoreCaseInput"></a>

```csharp
public bool|IResolvable QuotedIdentifiersIgnoreCaseInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ReadConsistencyModeInput`<sup>Optional</sup> <a name="ReadConsistencyModeInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.readConsistencyModeInput"></a>

```csharp
public string ReadConsistencyModeInput { get; }
```

- *Type:* string

---

##### `ReplaceInvalidCharactersInput`<sup>Optional</sup> <a name="ReplaceInvalidCharactersInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.replaceInvalidCharactersInput"></a>

```csharp
public bool|IResolvable ReplaceInvalidCharactersInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `RequireStorageIntegrationForStageCreationInput`<sup>Optional</sup> <a name="RequireStorageIntegrationForStageCreationInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.requireStorageIntegrationForStageCreationInput"></a>

```csharp
public bool|IResolvable RequireStorageIntegrationForStageCreationInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `RequireStorageIntegrationForStageOperationInput`<sup>Optional</sup> <a name="RequireStorageIntegrationForStageOperationInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.requireStorageIntegrationForStageOperationInput"></a>

```csharp
public bool|IResolvable RequireStorageIntegrationForStageOperationInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ResourceMonitorInput`<sup>Optional</sup> <a name="ResourceMonitorInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.resourceMonitorInput"></a>

```csharp
public string ResourceMonitorInput { get; }
```

- *Type:* string

---

##### `RowsPerResultsetInput`<sup>Optional</sup> <a name="RowsPerResultsetInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.rowsPerResultsetInput"></a>

```csharp
public double RowsPerResultsetInput { get; }
```

- *Type:* double

---

##### `RowTimestampDefaultInput`<sup>Optional</sup> <a name="RowTimestampDefaultInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.rowTimestampDefaultInput"></a>

```csharp
public bool|IResolvable RowTimestampDefaultInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `S3StageVpceDnsNameInput`<sup>Optional</sup> <a name="S3StageVpceDnsNameInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.s3StageVpceDnsNameInput"></a>

```csharp
public string S3StageVpceDnsNameInput { get; }
```

- *Type:* string

---

##### `SearchPathInput`<sup>Optional</sup> <a name="SearchPathInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.searchPathInput"></a>

```csharp
public string SearchPathInput { get; }
```

- *Type:* string

---

##### `ServerlessTaskMaxStatementSizeInput`<sup>Optional</sup> <a name="ServerlessTaskMaxStatementSizeInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serverlessTaskMaxStatementSizeInput"></a>

```csharp
public string ServerlessTaskMaxStatementSizeInput { get; }
```

- *Type:* string

---

##### `ServerlessTaskMinStatementSizeInput`<sup>Optional</sup> <a name="ServerlessTaskMinStatementSizeInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serverlessTaskMinStatementSizeInput"></a>

```csharp
public string ServerlessTaskMinStatementSizeInput { get; }
```

- *Type:* string

---

##### `ServiceCallerTokenValiditySecsInput`<sup>Optional</sup> <a name="ServiceCallerTokenValiditySecsInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serviceCallerTokenValiditySecsInput"></a>

```csharp
public double ServiceCallerTokenValiditySecsInput { get; }
```

- *Type:* double

---

##### `SessionPolicyInput`<sup>Optional</sup> <a name="SessionPolicyInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.sessionPolicyInput"></a>

```csharp
public string SessionPolicyInput { get; }
```

- *Type:* string

---

##### `SimulatedDataSharingConsumerInput`<sup>Optional</sup> <a name="SimulatedDataSharingConsumerInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.simulatedDataSharingConsumerInput"></a>

```csharp
public string SimulatedDataSharingConsumerInput { get; }
```

- *Type:* string

---

##### `SqlTraceQueryTextInput`<sup>Optional</sup> <a name="SqlTraceQueryTextInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.sqlTraceQueryTextInput"></a>

```csharp
public string SqlTraceQueryTextInput { get; }
```

- *Type:* string

---

##### `SsoLoginPageInput`<sup>Optional</sup> <a name="SsoLoginPageInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.ssoLoginPageInput"></a>

```csharp
public bool|IResolvable SsoLoginPageInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `StatementQueuedTimeoutInSecondsInput`<sup>Optional</sup> <a name="StatementQueuedTimeoutInSecondsInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.statementQueuedTimeoutInSecondsInput"></a>

```csharp
public double StatementQueuedTimeoutInSecondsInput { get; }
```

- *Type:* double

---

##### `StatementTimeoutInSecondsInput`<sup>Optional</sup> <a name="StatementTimeoutInSecondsInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.statementTimeoutInSecondsInput"></a>

```csharp
public double StatementTimeoutInSecondsInput { get; }
```

- *Type:* double

---

##### `StorageSerializationPolicyInput`<sup>Optional</sup> <a name="StorageSerializationPolicyInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.storageSerializationPolicyInput"></a>

```csharp
public string StorageSerializationPolicyInput { get; }
```

- *Type:* string

---

##### `StrictJsonOutputInput`<sup>Optional</sup> <a name="StrictJsonOutputInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.strictJsonOutputInput"></a>

```csharp
public bool|IResolvable StrictJsonOutputInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `SuspendTaskAfterNumFailuresInput`<sup>Optional</sup> <a name="SuspendTaskAfterNumFailuresInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.suspendTaskAfterNumFailuresInput"></a>

```csharp
public double SuspendTaskAfterNumFailuresInput { get; }
```

- *Type:* double

---

##### `TaskAutoRetryAttemptsInput`<sup>Optional</sup> <a name="TaskAutoRetryAttemptsInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.taskAutoRetryAttemptsInput"></a>

```csharp
public double TaskAutoRetryAttemptsInput { get; }
```

- *Type:* double

---

##### `TimeInputFormatInput`<sup>Optional</sup> <a name="TimeInputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeInputFormatInput"></a>

```csharp
public string TimeInputFormatInput { get; }
```

- *Type:* string

---

##### `TimeOutputFormatInput`<sup>Optional</sup> <a name="TimeOutputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeOutputFormatInput"></a>

```csharp
public string TimeOutputFormatInput { get; }
```

- *Type:* string

---

##### `TimeoutsInput`<sup>Optional</sup> <a name="TimeoutsInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeoutsInput"></a>

```csharp
public IResolvable|CurrentOrganizationAccountTimeouts TimeoutsInput { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts">CurrentOrganizationAccountTimeouts</a>

---

##### `TimestampDayIsAlways24HInput`<sup>Optional</sup> <a name="TimestampDayIsAlways24HInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampDayIsAlways24HInput"></a>

```csharp
public bool|IResolvable TimestampDayIsAlways24HInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `TimestampInputFormatInput`<sup>Optional</sup> <a name="TimestampInputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampInputFormatInput"></a>

```csharp
public string TimestampInputFormatInput { get; }
```

- *Type:* string

---

##### `TimestampLtzOutputFormatInput`<sup>Optional</sup> <a name="TimestampLtzOutputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampLtzOutputFormatInput"></a>

```csharp
public string TimestampLtzOutputFormatInput { get; }
```

- *Type:* string

---

##### `TimestampNtzOutputFormatInput`<sup>Optional</sup> <a name="TimestampNtzOutputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampNtzOutputFormatInput"></a>

```csharp
public string TimestampNtzOutputFormatInput { get; }
```

- *Type:* string

---

##### `TimestampOutputFormatInput`<sup>Optional</sup> <a name="TimestampOutputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampOutputFormatInput"></a>

```csharp
public string TimestampOutputFormatInput { get; }
```

- *Type:* string

---

##### `TimestampTypeMappingInput`<sup>Optional</sup> <a name="TimestampTypeMappingInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampTypeMappingInput"></a>

```csharp
public string TimestampTypeMappingInput { get; }
```

- *Type:* string

---

##### `TimestampTzOutputFormatInput`<sup>Optional</sup> <a name="TimestampTzOutputFormatInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampTzOutputFormatInput"></a>

```csharp
public string TimestampTzOutputFormatInput { get; }
```

- *Type:* string

---

##### `TimezoneInput`<sup>Optional</sup> <a name="TimezoneInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timezoneInput"></a>

```csharp
public string TimezoneInput { get; }
```

- *Type:* string

---

##### `TraceLevelInput`<sup>Optional</sup> <a name="TraceLevelInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.traceLevelInput"></a>

```csharp
public string TraceLevelInput { get; }
```

- *Type:* string

---

##### `TransactionAbortOnErrorInput`<sup>Optional</sup> <a name="TransactionAbortOnErrorInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.transactionAbortOnErrorInput"></a>

```csharp
public bool|IResolvable TransactionAbortOnErrorInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `TransactionDefaultIsolationLevelInput`<sup>Optional</sup> <a name="TransactionDefaultIsolationLevelInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.transactionDefaultIsolationLevelInput"></a>

```csharp
public string TransactionDefaultIsolationLevelInput { get; }
```

- *Type:* string

---

##### `TwoDigitCenturyStartInput`<sup>Optional</sup> <a name="TwoDigitCenturyStartInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.twoDigitCenturyStartInput"></a>

```csharp
public double TwoDigitCenturyStartInput { get; }
```

- *Type:* double

---

##### `UnsupportedDdlActionInput`<sup>Optional</sup> <a name="UnsupportedDdlActionInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.unsupportedDdlActionInput"></a>

```csharp
public string UnsupportedDdlActionInput { get; }
```

- *Type:* string

---

##### `UseCachedResultInput`<sup>Optional</sup> <a name="UseCachedResultInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.useCachedResultInput"></a>

```csharp
public bool|IResolvable UseCachedResultInput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `UserTaskManagedInitialWarehouseSizeInput`<sup>Optional</sup> <a name="UserTaskManagedInitialWarehouseSizeInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskManagedInitialWarehouseSizeInput"></a>

```csharp
public string UserTaskManagedInitialWarehouseSizeInput { get; }
```

- *Type:* string

---

##### `UserTaskMinimumTriggerIntervalInSecondsInput`<sup>Optional</sup> <a name="UserTaskMinimumTriggerIntervalInSecondsInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskMinimumTriggerIntervalInSecondsInput"></a>

```csharp
public double UserTaskMinimumTriggerIntervalInSecondsInput { get; }
```

- *Type:* double

---

##### `UserTaskTimeoutMsInput`<sup>Optional</sup> <a name="UserTaskTimeoutMsInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskTimeoutMsInput"></a>

```csharp
public double UserTaskTimeoutMsInput { get; }
```

- *Type:* double

---

##### `UseWorkspacesForSqlInput`<sup>Optional</sup> <a name="UseWorkspacesForSqlInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.useWorkspacesForSqlInput"></a>

```csharp
public string UseWorkspacesForSqlInput { get; }
```

- *Type:* string

---

##### `WeekOfYearPolicyInput`<sup>Optional</sup> <a name="WeekOfYearPolicyInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.weekOfYearPolicyInput"></a>

```csharp
public double WeekOfYearPolicyInput { get; }
```

- *Type:* double

---

##### `WeekStartInput`<sup>Optional</sup> <a name="WeekStartInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.weekStartInput"></a>

```csharp
public double WeekStartInput { get; }
```

- *Type:* double

---

##### `AbortDetachedQuery`<sup>Required</sup> <a name="AbortDetachedQuery" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.abortDetachedQuery"></a>

```csharp
public bool|IResolvable AbortDetachedQuery { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ActivePythonProfiler`<sup>Required</sup> <a name="ActivePythonProfiler" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.activePythonProfiler"></a>

```csharp
public string ActivePythonProfiler { get; }
```

- *Type:* string

---

##### `AllowBindValuesAccess`<sup>Required</sup> <a name="AllowBindValuesAccess" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowBindValuesAccess"></a>

```csharp
public bool|IResolvable AllowBindValuesAccess { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `AllowClientMfaCaching`<sup>Required</sup> <a name="AllowClientMfaCaching" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowClientMfaCaching"></a>

```csharp
public bool|IResolvable AllowClientMfaCaching { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `AllowedSpcsWorkloadTypes`<sup>Required</sup> <a name="AllowedSpcsWorkloadTypes" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowedSpcsWorkloadTypes"></a>

```csharp
public string AllowedSpcsWorkloadTypes { get; }
```

- *Type:* string

---

##### `AllowIdToken`<sup>Required</sup> <a name="AllowIdToken" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.allowIdToken"></a>

```csharp
public bool|IResolvable AllowIdToken { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `Autocommit`<sup>Required</sup> <a name="Autocommit" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.autocommit"></a>

```csharp
public bool|IResolvable Autocommit { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `BaseLocationPrefix`<sup>Required</sup> <a name="BaseLocationPrefix" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.baseLocationPrefix"></a>

```csharp
public string BaseLocationPrefix { get; }
```

- *Type:* string

---

##### `BinaryInputFormat`<sup>Required</sup> <a name="BinaryInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.binaryInputFormat"></a>

```csharp
public string BinaryInputFormat { get; }
```

- *Type:* string

---

##### `BinaryOutputFormat`<sup>Required</sup> <a name="BinaryOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.binaryOutputFormat"></a>

```csharp
public string BinaryOutputFormat { get; }
```

- *Type:* string

---

##### `Catalog`<sup>Required</sup> <a name="Catalog" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.catalog"></a>

```csharp
public string Catalog { get; }
```

- *Type:* string

---

##### `CatalogSync`<sup>Required</sup> <a name="CatalogSync" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.catalogSync"></a>

```csharp
public string CatalogSync { get; }
```

- *Type:* string

---

##### `ClientEnableLogInfoStatementParameters`<sup>Required</sup> <a name="ClientEnableLogInfoStatementParameters" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientEnableLogInfoStatementParameters"></a>

```csharp
public bool|IResolvable ClientEnableLogInfoStatementParameters { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientEncryptionKeySize`<sup>Required</sup> <a name="ClientEncryptionKeySize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientEncryptionKeySize"></a>

```csharp
public double ClientEncryptionKeySize { get; }
```

- *Type:* double

---

##### `ClientMemoryLimit`<sup>Required</sup> <a name="ClientMemoryLimit" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMemoryLimit"></a>

```csharp
public double ClientMemoryLimit { get; }
```

- *Type:* double

---

##### `ClientMetadataRequestUseConnectionCtx`<sup>Required</sup> <a name="ClientMetadataRequestUseConnectionCtx" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMetadataRequestUseConnectionCtx"></a>

```csharp
public bool|IResolvable ClientMetadataRequestUseConnectionCtx { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientMetadataUseSessionDatabase`<sup>Required</sup> <a name="ClientMetadataUseSessionDatabase" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientMetadataUseSessionDatabase"></a>

```csharp
public bool|IResolvable ClientMetadataUseSessionDatabase { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientPrefetchThreads`<sup>Required</sup> <a name="ClientPrefetchThreads" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientPrefetchThreads"></a>

```csharp
public double ClientPrefetchThreads { get; }
```

- *Type:* double

---

##### `ClientResultChunkSize`<sup>Required</sup> <a name="ClientResultChunkSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientResultChunkSize"></a>

```csharp
public double ClientResultChunkSize { get; }
```

- *Type:* double

---

##### `ClientResultColumnCaseInsensitive`<sup>Required</sup> <a name="ClientResultColumnCaseInsensitive" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientResultColumnCaseInsensitive"></a>

```csharp
public bool|IResolvable ClientResultColumnCaseInsensitive { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientSessionKeepAlive`<sup>Required</sup> <a name="ClientSessionKeepAlive" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientSessionKeepAlive"></a>

```csharp
public bool|IResolvable ClientSessionKeepAlive { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ClientSessionKeepAliveHeartbeatFrequency`<sup>Required</sup> <a name="ClientSessionKeepAliveHeartbeatFrequency" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientSessionKeepAliveHeartbeatFrequency"></a>

```csharp
public double ClientSessionKeepAliveHeartbeatFrequency { get; }
```

- *Type:* double

---

##### `ClientTimestampTypeMapping`<sup>Required</sup> <a name="ClientTimestampTypeMapping" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.clientTimestampTypeMapping"></a>

```csharp
public string ClientTimestampTypeMapping { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `CortexCodeCliDailyEstCreditLimitPerUser`<sup>Required</sup> <a name="CortexCodeCliDailyEstCreditLimitPerUser" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeCliDailyEstCreditLimitPerUser"></a>

```csharp
public double CortexCodeCliDailyEstCreditLimitPerUser { get; }
```

- *Type:* double

---

##### `CortexCodeDesktopDailyEstCreditLimitPerUser`<sup>Required</sup> <a name="CortexCodeDesktopDailyEstCreditLimitPerUser" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeDesktopDailyEstCreditLimitPerUser"></a>

```csharp
public double CortexCodeDesktopDailyEstCreditLimitPerUser { get; }
```

- *Type:* double

---

##### `CortexCodeSnowsightDailyEstCreditLimitPerUser`<sup>Required</sup> <a name="CortexCodeSnowsightDailyEstCreditLimitPerUser" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexCodeSnowsightDailyEstCreditLimitPerUser"></a>

```csharp
public double CortexCodeSnowsightDailyEstCreditLimitPerUser { get; }
```

- *Type:* double

---

##### `CortexEnabledCrossRegion`<sup>Required</sup> <a name="CortexEnabledCrossRegion" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexEnabledCrossRegion"></a>

```csharp
public string CortexEnabledCrossRegion { get; }
```

- *Type:* string

---

##### `CortexModelsAllowlist`<sup>Required</sup> <a name="CortexModelsAllowlist" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.cortexModelsAllowlist"></a>

```csharp
public string CortexModelsAllowlist { get; }
```

- *Type:* string

---

##### `CsvTimestampFormat`<sup>Required</sup> <a name="CsvTimestampFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.csvTimestampFormat"></a>

```csharp
public string CsvTimestampFormat { get; }
```

- *Type:* string

---

##### `DataMetricSchedule`<sup>Required</sup> <a name="DataMetricSchedule" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dataMetricSchedule"></a>

```csharp
public string DataMetricSchedule { get; }
```

- *Type:* string

---

##### `DataRetentionTimeInDays`<sup>Required</sup> <a name="DataRetentionTimeInDays" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dataRetentionTimeInDays"></a>

```csharp
public double DataRetentionTimeInDays { get; }
```

- *Type:* double

---

##### `DateInputFormat`<sup>Required</sup> <a name="DateInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dateInputFormat"></a>

```csharp
public string DateInputFormat { get; }
```

- *Type:* string

---

##### `DateOutputFormat`<sup>Required</sup> <a name="DateOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.dateOutputFormat"></a>

```csharp
public string DateOutputFormat { get; }
```

- *Type:* string

---

##### `DefaultDbtVersion`<sup>Required</sup> <a name="DefaultDbtVersion" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultDbtVersion"></a>

```csharp
public string DefaultDbtVersion { get; }
```

- *Type:* string

---

##### `DefaultDdlCollation`<sup>Required</sup> <a name="DefaultDdlCollation" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultDdlCollation"></a>

```csharp
public string DefaultDdlCollation { get; }
```

- *Type:* string

---

##### `DefaultNotebookComputePoolCpu`<sup>Required</sup> <a name="DefaultNotebookComputePoolCpu" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNotebookComputePoolCpu"></a>

```csharp
public string DefaultNotebookComputePoolCpu { get; }
```

- *Type:* string

---

##### `DefaultNotebookComputePoolGpu`<sup>Required</sup> <a name="DefaultNotebookComputePoolGpu" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNotebookComputePoolGpu"></a>

```csharp
public string DefaultNotebookComputePoolGpu { get; }
```

- *Type:* string

---

##### `DefaultNullOrdering`<sup>Required</sup> <a name="DefaultNullOrdering" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultNullOrdering"></a>

```csharp
public string DefaultNullOrdering { get; }
```

- *Type:* string

---

##### `DefaultStreamlitComputePool`<sup>Required</sup> <a name="DefaultStreamlitComputePool" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultStreamlitComputePool"></a>

```csharp
public string DefaultStreamlitComputePool { get; }
```

- *Type:* string

---

##### `DefaultStreamlitNotebookWarehouse`<sup>Required</sup> <a name="DefaultStreamlitNotebookWarehouse" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.defaultStreamlitNotebookWarehouse"></a>

```csharp
public string DefaultStreamlitNotebookWarehouse { get; }
```

- *Type:* string

---

##### `DisableUiDownloadButton`<sup>Required</sup> <a name="DisableUiDownloadButton" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disableUiDownloadButton"></a>

```csharp
public bool|IResolvable DisableUiDownloadButton { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `DisableUserPrivilegeGrants`<sup>Required</sup> <a name="DisableUserPrivilegeGrants" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disableUserPrivilegeGrants"></a>

```csharp
public bool|IResolvable DisableUserPrivilegeGrants { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `DisallowedSpcsWorkloadTypes`<sup>Required</sup> <a name="DisallowedSpcsWorkloadTypes" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.disallowedSpcsWorkloadTypes"></a>

```csharp
public string DisallowedSpcsWorkloadTypes { get; }
```

- *Type:* string

---

##### `EnableAutomaticSensitiveDataClassificationLog`<sup>Required</sup> <a name="EnableAutomaticSensitiveDataClassificationLog" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableAutomaticSensitiveDataClassificationLog"></a>

```csharp
public bool|IResolvable EnableAutomaticSensitiveDataClassificationLog { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableBudgetEventLogging`<sup>Required</sup> <a name="EnableBudgetEventLogging" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableBudgetEventLogging"></a>

```csharp
public bool|IResolvable EnableBudgetEventLogging { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableCortexAnalyst`<sup>Required</sup> <a name="EnableCortexAnalyst" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableCortexAnalyst"></a>

```csharp
public bool|IResolvable EnableCortexAnalyst { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableDataCompaction`<sup>Required</sup> <a name="EnableDataCompaction" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableDataCompaction"></a>

```csharp
public bool|IResolvable EnableDataCompaction { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableEgressCostOptimizer`<sup>Required</sup> <a name="EnableEgressCostOptimizer" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableEgressCostOptimizer"></a>

```csharp
public bool|IResolvable EnableEgressCostOptimizer { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableGetDdlUseDataTypeAlias`<sup>Required</sup> <a name="EnableGetDdlUseDataTypeAlias" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableGetDdlUseDataTypeAlias"></a>

```csharp
public bool|IResolvable EnableGetDdlUseDataTypeAlias { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableIcebergMergeOnRead`<sup>Required</sup> <a name="EnableIcebergMergeOnRead" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableIcebergMergeOnRead"></a>

```csharp
public bool|IResolvable EnableIcebergMergeOnRead { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableIdentifierFirstLogin`<sup>Required</sup> <a name="EnableIdentifierFirstLogin" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableIdentifierFirstLogin"></a>

```csharp
public bool|IResolvable EnableIdentifierFirstLogin { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableInternalStagesPrivatelink`<sup>Required</sup> <a name="EnableInternalStagesPrivatelink" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableInternalStagesPrivatelink"></a>

```csharp
public bool|IResolvable EnableInternalStagesPrivatelink { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableNotebookCreationInPersonalDb`<sup>Required</sup> <a name="EnableNotebookCreationInPersonalDb" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableNotebookCreationInPersonalDb"></a>

```csharp
public bool|IResolvable EnableNotebookCreationInPersonalDb { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnablePerAccountAppServicePrivatelinkUrl`<sup>Required</sup> <a name="EnablePerAccountAppServicePrivatelinkUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enablePerAccountAppServicePrivatelinkUrl"></a>

```csharp
public bool|IResolvable EnablePerAccountAppServicePrivatelinkUrl { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement`<sup>Required</sup> <a name="EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableSpcsBlockStorageSnowflakeFullEncryptionEnforcement"></a>

```csharp
public bool|IResolvable EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableTagPropagationEventLogging`<sup>Required</sup> <a name="EnableTagPropagationEventLogging" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTagPropagationEventLogging"></a>

```csharp
public bool|IResolvable EnableTagPropagationEventLogging { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableTriSecretAndRekeyOptOutForImageRepository`<sup>Required</sup> <a name="EnableTriSecretAndRekeyOptOutForImageRepository" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTriSecretAndRekeyOptOutForImageRepository"></a>

```csharp
public bool|IResolvable EnableTriSecretAndRekeyOptOutForImageRepository { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableTriSecretAndRekeyOptOutForSpcsBlockStorage`<sup>Required</sup> <a name="EnableTriSecretAndRekeyOptOutForSpcsBlockStorage" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableTriSecretAndRekeyOptOutForSpcsBlockStorage"></a>

```csharp
public bool|IResolvable EnableTriSecretAndRekeyOptOutForSpcsBlockStorage { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableUnhandledExceptionsReporting`<sup>Required</sup> <a name="EnableUnhandledExceptionsReporting" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnhandledExceptionsReporting"></a>

```csharp
public bool|IResolvable EnableUnhandledExceptionsReporting { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableUnloadPhysicalTypeOptimization`<sup>Required</sup> <a name="EnableUnloadPhysicalTypeOptimization" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnloadPhysicalTypeOptimization"></a>

```csharp
public bool|IResolvable EnableUnloadPhysicalTypeOptimization { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableUnredactedQuerySyntaxError`<sup>Required</sup> <a name="EnableUnredactedQuerySyntaxError" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnredactedQuerySyntaxError"></a>

```csharp
public bool|IResolvable EnableUnredactedQuerySyntaxError { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnableUnredactedSecureObjectError`<sup>Required</sup> <a name="EnableUnredactedSecureObjectError" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enableUnredactedSecureObjectError"></a>

```csharp
public bool|IResolvable EnableUnredactedSecureObjectError { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EnforceNetworkRulesForInternalStages`<sup>Required</sup> <a name="EnforceNetworkRulesForInternalStages" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.enforceNetworkRulesForInternalStages"></a>

```csharp
public bool|IResolvable EnforceNetworkRulesForInternalStages { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ErrorOnNondeterministicMerge`<sup>Required</sup> <a name="ErrorOnNondeterministicMerge" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.errorOnNondeterministicMerge"></a>

```csharp
public bool|IResolvable ErrorOnNondeterministicMerge { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ErrorOnNondeterministicUpdate`<sup>Required</sup> <a name="ErrorOnNondeterministicUpdate" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.errorOnNondeterministicUpdate"></a>

```csharp
public bool|IResolvable ErrorOnNondeterministicUpdate { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `EventTable`<sup>Required</sup> <a name="EventTable" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.eventTable"></a>

```csharp
public string EventTable { get; }
```

- *Type:* string

---

##### `ExternalOauthAddPrivilegedRolesToBlockedList`<sup>Required</sup> <a name="ExternalOauthAddPrivilegedRolesToBlockedList" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.externalOauthAddPrivilegedRolesToBlockedList"></a>

```csharp
public bool|IResolvable ExternalOauthAddPrivilegedRolesToBlockedList { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ExternalVolume`<sup>Required</sup> <a name="ExternalVolume" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.externalVolume"></a>

```csharp
public string ExternalVolume { get; }
```

- *Type:* string

---

##### `GeographyOutputFormat`<sup>Required</sup> <a name="GeographyOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.geographyOutputFormat"></a>

```csharp
public string GeographyOutputFormat { get; }
```

- *Type:* string

---

##### `GeometryOutputFormat`<sup>Required</sup> <a name="GeometryOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.geometryOutputFormat"></a>

```csharp
public string GeometryOutputFormat { get; }
```

- *Type:* string

---

##### `HybridTableLockTimeout`<sup>Required</sup> <a name="HybridTableLockTimeout" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.hybridTableLockTimeout"></a>

```csharp
public double HybridTableLockTimeout { get; }
```

- *Type:* double

---

##### `IcebergVersionDefault`<sup>Required</sup> <a name="IcebergVersionDefault" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.icebergVersionDefault"></a>

```csharp
public double IcebergVersionDefault { get; }
```

- *Type:* double

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.id"></a>

```csharp
public string Id { get; }
```

- *Type:* string

---

##### `InitialReplicationSizeLimitInTb`<sup>Required</sup> <a name="InitialReplicationSizeLimitInTb" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.initialReplicationSizeLimitInTb"></a>

```csharp
public string InitialReplicationSizeLimitInTb { get; }
```

- *Type:* string

---

##### `JdbcTreatDecimalAsInt`<sup>Required</sup> <a name="JdbcTreatDecimalAsInt" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcTreatDecimalAsInt"></a>

```csharp
public bool|IResolvable JdbcTreatDecimalAsInt { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `JdbcTreatTimestampNtzAsUtc`<sup>Required</sup> <a name="JdbcTreatTimestampNtzAsUtc" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcTreatTimestampNtzAsUtc"></a>

```csharp
public bool|IResolvable JdbcTreatTimestampNtzAsUtc { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `JdbcUseSessionTimezone`<sup>Required</sup> <a name="JdbcUseSessionTimezone" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jdbcUseSessionTimezone"></a>

```csharp
public bool|IResolvable JdbcUseSessionTimezone { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `JsonIndent`<sup>Required</sup> <a name="JsonIndent" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jsonIndent"></a>

```csharp
public double JsonIndent { get; }
```

- *Type:* double

---

##### `JsTreatIntegerAsBigint`<sup>Required</sup> <a name="JsTreatIntegerAsBigint" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.jsTreatIntegerAsBigint"></a>

```csharp
public bool|IResolvable JsTreatIntegerAsBigint { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ListingAutoFulfillmentReplicationRefreshSchedule`<sup>Required</sup> <a name="ListingAutoFulfillmentReplicationRefreshSchedule" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.listingAutoFulfillmentReplicationRefreshSchedule"></a>

```csharp
public string ListingAutoFulfillmentReplicationRefreshSchedule { get; }
```

- *Type:* string

---

##### `LockTimeout`<sup>Required</sup> <a name="LockTimeout" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.lockTimeout"></a>

```csharp
public double LockTimeout { get; }
```

- *Type:* double

---

##### `LogEventLevel`<sup>Required</sup> <a name="LogEventLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.logEventLevel"></a>

```csharp
public string LogEventLevel { get; }
```

- *Type:* string

---

##### `LogLevel`<sup>Required</sup> <a name="LogLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.logLevel"></a>

```csharp
public string LogLevel { get; }
```

- *Type:* string

---

##### `MaxConcurrencyLevel`<sup>Required</sup> <a name="MaxConcurrencyLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.maxConcurrencyLevel"></a>

```csharp
public double MaxConcurrencyLevel { get; }
```

- *Type:* double

---

##### `MaxDataExtensionTimeInDays`<sup>Required</sup> <a name="MaxDataExtensionTimeInDays" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.maxDataExtensionTimeInDays"></a>

```csharp
public double MaxDataExtensionTimeInDays { get; }
```

- *Type:* double

---

##### `MetricLevel`<sup>Required</sup> <a name="MetricLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.metricLevel"></a>

```csharp
public string MetricLevel { get; }
```

- *Type:* string

---

##### `MinDataRetentionTimeInDays`<sup>Required</sup> <a name="MinDataRetentionTimeInDays" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.minDataRetentionTimeInDays"></a>

```csharp
public double MinDataRetentionTimeInDays { get; }
```

- *Type:* double

---

##### `MultiStatementCount`<sup>Required</sup> <a name="MultiStatementCount" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.multiStatementCount"></a>

```csharp
public double MultiStatementCount { get; }
```

- *Type:* double

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.name"></a>

```csharp
public string Name { get; }
```

- *Type:* string

---

##### `NetworkPolicy`<sup>Required</sup> <a name="NetworkPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.networkPolicy"></a>

```csharp
public string NetworkPolicy { get; }
```

- *Type:* string

---

##### `NoorderSequenceAsDefault`<sup>Required</sup> <a name="NoorderSequenceAsDefault" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.noorderSequenceAsDefault"></a>

```csharp
public bool|IResolvable NoorderSequenceAsDefault { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `OauthAddPrivilegedRolesToBlockedList`<sup>Required</sup> <a name="OauthAddPrivilegedRolesToBlockedList" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.oauthAddPrivilegedRolesToBlockedList"></a>

```csharp
public bool|IResolvable OauthAddPrivilegedRolesToBlockedList { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `OdbcTreatDecimalAsInt`<sup>Required</sup> <a name="OdbcTreatDecimalAsInt" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.odbcTreatDecimalAsInt"></a>

```csharp
public bool|IResolvable OdbcTreatDecimalAsInt { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PasswordPolicy`<sup>Required</sup> <a name="PasswordPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.passwordPolicy"></a>

```csharp
public string PasswordPolicy { get; }
```

- *Type:* string

---

##### `PeriodicDataRekeying`<sup>Required</sup> <a name="PeriodicDataRekeying" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.periodicDataRekeying"></a>

```csharp
public bool|IResolvable PeriodicDataRekeying { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PipeExecutionPaused`<sup>Required</sup> <a name="PipeExecutionPaused" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pipeExecutionPaused"></a>

```csharp
public bool|IResolvable PipeExecutionPaused { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PreventUnloadToInlineUrl`<sup>Required</sup> <a name="PreventUnloadToInlineUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.preventUnloadToInlineUrl"></a>

```csharp
public bool|IResolvable PreventUnloadToInlineUrl { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PreventUnloadToInternalStages`<sup>Required</sup> <a name="PreventUnloadToInternalStages" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.preventUnloadToInternalStages"></a>

```csharp
public bool|IResolvable PreventUnloadToInternalStages { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `PythonProfilerModules`<sup>Required</sup> <a name="PythonProfilerModules" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pythonProfilerModules"></a>

```csharp
public string PythonProfilerModules { get; }
```

- *Type:* string

---

##### `PythonProfilerTargetStage`<sup>Required</sup> <a name="PythonProfilerTargetStage" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.pythonProfilerTargetStage"></a>

```csharp
public string PythonProfilerTargetStage { get; }
```

- *Type:* string

---

##### `QueryTag`<sup>Required</sup> <a name="QueryTag" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.queryTag"></a>

```csharp
public string QueryTag { get; }
```

- *Type:* string

---

##### `QuotedIdentifiersIgnoreCase`<sup>Required</sup> <a name="QuotedIdentifiersIgnoreCase" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.quotedIdentifiersIgnoreCase"></a>

```csharp
public bool|IResolvable QuotedIdentifiersIgnoreCase { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ReadConsistencyMode`<sup>Required</sup> <a name="ReadConsistencyMode" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.readConsistencyMode"></a>

```csharp
public string ReadConsistencyMode { get; }
```

- *Type:* string

---

##### `ReplaceInvalidCharacters`<sup>Required</sup> <a name="ReplaceInvalidCharacters" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.replaceInvalidCharacters"></a>

```csharp
public bool|IResolvable ReplaceInvalidCharacters { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `RequireStorageIntegrationForStageCreation`<sup>Required</sup> <a name="RequireStorageIntegrationForStageCreation" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.requireStorageIntegrationForStageCreation"></a>

```csharp
public bool|IResolvable RequireStorageIntegrationForStageCreation { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `RequireStorageIntegrationForStageOperation`<sup>Required</sup> <a name="RequireStorageIntegrationForStageOperation" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.requireStorageIntegrationForStageOperation"></a>

```csharp
public bool|IResolvable RequireStorageIntegrationForStageOperation { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `ResourceMonitor`<sup>Required</sup> <a name="ResourceMonitor" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.resourceMonitor"></a>

```csharp
public string ResourceMonitor { get; }
```

- *Type:* string

---

##### `RowsPerResultset`<sup>Required</sup> <a name="RowsPerResultset" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.rowsPerResultset"></a>

```csharp
public double RowsPerResultset { get; }
```

- *Type:* double

---

##### `RowTimestampDefault`<sup>Required</sup> <a name="RowTimestampDefault" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.rowTimestampDefault"></a>

```csharp
public bool|IResolvable RowTimestampDefault { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `S3StageVpceDnsName`<sup>Required</sup> <a name="S3StageVpceDnsName" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.s3StageVpceDnsName"></a>

```csharp
public string S3StageVpceDnsName { get; }
```

- *Type:* string

---

##### `SearchPath`<sup>Required</sup> <a name="SearchPath" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.searchPath"></a>

```csharp
public string SearchPath { get; }
```

- *Type:* string

---

##### `ServerlessTaskMaxStatementSize`<sup>Required</sup> <a name="ServerlessTaskMaxStatementSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serverlessTaskMaxStatementSize"></a>

```csharp
public string ServerlessTaskMaxStatementSize { get; }
```

- *Type:* string

---

##### `ServerlessTaskMinStatementSize`<sup>Required</sup> <a name="ServerlessTaskMinStatementSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serverlessTaskMinStatementSize"></a>

```csharp
public string ServerlessTaskMinStatementSize { get; }
```

- *Type:* string

---

##### `ServiceCallerTokenValiditySecs`<sup>Required</sup> <a name="ServiceCallerTokenValiditySecs" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.serviceCallerTokenValiditySecs"></a>

```csharp
public double ServiceCallerTokenValiditySecs { get; }
```

- *Type:* double

---

##### `SessionPolicy`<sup>Required</sup> <a name="SessionPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.sessionPolicy"></a>

```csharp
public string SessionPolicy { get; }
```

- *Type:* string

---

##### `SimulatedDataSharingConsumer`<sup>Required</sup> <a name="SimulatedDataSharingConsumer" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.simulatedDataSharingConsumer"></a>

```csharp
public string SimulatedDataSharingConsumer { get; }
```

- *Type:* string

---

##### `SqlTraceQueryText`<sup>Required</sup> <a name="SqlTraceQueryText" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.sqlTraceQueryText"></a>

```csharp
public string SqlTraceQueryText { get; }
```

- *Type:* string

---

##### `SsoLoginPage`<sup>Required</sup> <a name="SsoLoginPage" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.ssoLoginPage"></a>

```csharp
public bool|IResolvable SsoLoginPage { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `StatementQueuedTimeoutInSeconds`<sup>Required</sup> <a name="StatementQueuedTimeoutInSeconds" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.statementQueuedTimeoutInSeconds"></a>

```csharp
public double StatementQueuedTimeoutInSeconds { get; }
```

- *Type:* double

---

##### `StatementTimeoutInSeconds`<sup>Required</sup> <a name="StatementTimeoutInSeconds" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.statementTimeoutInSeconds"></a>

```csharp
public double StatementTimeoutInSeconds { get; }
```

- *Type:* double

---

##### `StorageSerializationPolicy`<sup>Required</sup> <a name="StorageSerializationPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.storageSerializationPolicy"></a>

```csharp
public string StorageSerializationPolicy { get; }
```

- *Type:* string

---

##### `StrictJsonOutput`<sup>Required</sup> <a name="StrictJsonOutput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.strictJsonOutput"></a>

```csharp
public bool|IResolvable StrictJsonOutput { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `SuspendTaskAfterNumFailures`<sup>Required</sup> <a name="SuspendTaskAfterNumFailures" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.suspendTaskAfterNumFailures"></a>

```csharp
public double SuspendTaskAfterNumFailures { get; }
```

- *Type:* double

---

##### `TaskAutoRetryAttempts`<sup>Required</sup> <a name="TaskAutoRetryAttempts" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.taskAutoRetryAttempts"></a>

```csharp
public double TaskAutoRetryAttempts { get; }
```

- *Type:* double

---

##### `TimeInputFormat`<sup>Required</sup> <a name="TimeInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeInputFormat"></a>

```csharp
public string TimeInputFormat { get; }
```

- *Type:* string

---

##### `TimeOutputFormat`<sup>Required</sup> <a name="TimeOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timeOutputFormat"></a>

```csharp
public string TimeOutputFormat { get; }
```

- *Type:* string

---

##### `TimestampDayIsAlways24H`<sup>Required</sup> <a name="TimestampDayIsAlways24H" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampDayIsAlways24H"></a>

```csharp
public bool|IResolvable TimestampDayIsAlways24H { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `TimestampInputFormat`<sup>Required</sup> <a name="TimestampInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampInputFormat"></a>

```csharp
public string TimestampInputFormat { get; }
```

- *Type:* string

---

##### `TimestampLtzOutputFormat`<sup>Required</sup> <a name="TimestampLtzOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampLtzOutputFormat"></a>

```csharp
public string TimestampLtzOutputFormat { get; }
```

- *Type:* string

---

##### `TimestampNtzOutputFormat`<sup>Required</sup> <a name="TimestampNtzOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampNtzOutputFormat"></a>

```csharp
public string TimestampNtzOutputFormat { get; }
```

- *Type:* string

---

##### `TimestampOutputFormat`<sup>Required</sup> <a name="TimestampOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampOutputFormat"></a>

```csharp
public string TimestampOutputFormat { get; }
```

- *Type:* string

---

##### `TimestampTypeMapping`<sup>Required</sup> <a name="TimestampTypeMapping" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampTypeMapping"></a>

```csharp
public string TimestampTypeMapping { get; }
```

- *Type:* string

---

##### `TimestampTzOutputFormat`<sup>Required</sup> <a name="TimestampTzOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timestampTzOutputFormat"></a>

```csharp
public string TimestampTzOutputFormat { get; }
```

- *Type:* string

---

##### `Timezone`<sup>Required</sup> <a name="Timezone" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.timezone"></a>

```csharp
public string Timezone { get; }
```

- *Type:* string

---

##### `TraceLevel`<sup>Required</sup> <a name="TraceLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.traceLevel"></a>

```csharp
public string TraceLevel { get; }
```

- *Type:* string

---

##### `TransactionAbortOnError`<sup>Required</sup> <a name="TransactionAbortOnError" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.transactionAbortOnError"></a>

```csharp
public bool|IResolvable TransactionAbortOnError { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `TransactionDefaultIsolationLevel`<sup>Required</sup> <a name="TransactionDefaultIsolationLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.transactionDefaultIsolationLevel"></a>

```csharp
public string TransactionDefaultIsolationLevel { get; }
```

- *Type:* string

---

##### `TwoDigitCenturyStart`<sup>Required</sup> <a name="TwoDigitCenturyStart" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.twoDigitCenturyStart"></a>

```csharp
public double TwoDigitCenturyStart { get; }
```

- *Type:* double

---

##### `UnsupportedDdlAction`<sup>Required</sup> <a name="UnsupportedDdlAction" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.unsupportedDdlAction"></a>

```csharp
public string UnsupportedDdlAction { get; }
```

- *Type:* string

---

##### `UseCachedResult`<sup>Required</sup> <a name="UseCachedResult" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.useCachedResult"></a>

```csharp
public bool|IResolvable UseCachedResult { get; }
```

- *Type:* bool|Io.Cdktn.IResolvable

---

##### `UserTaskManagedInitialWarehouseSize`<sup>Required</sup> <a name="UserTaskManagedInitialWarehouseSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskManagedInitialWarehouseSize"></a>

```csharp
public string UserTaskManagedInitialWarehouseSize { get; }
```

- *Type:* string

---

##### `UserTaskMinimumTriggerIntervalInSeconds`<sup>Required</sup> <a name="UserTaskMinimumTriggerIntervalInSeconds" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskMinimumTriggerIntervalInSeconds"></a>

```csharp
public double UserTaskMinimumTriggerIntervalInSeconds { get; }
```

- *Type:* double

---

##### `UserTaskTimeoutMs`<sup>Required</sup> <a name="UserTaskTimeoutMs" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.userTaskTimeoutMs"></a>

```csharp
public double UserTaskTimeoutMs { get; }
```

- *Type:* double

---

##### `UseWorkspacesForSql`<sup>Required</sup> <a name="UseWorkspacesForSql" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.useWorkspacesForSql"></a>

```csharp
public string UseWorkspacesForSql { get; }
```

- *Type:* string

---

##### `WeekOfYearPolicy`<sup>Required</sup> <a name="WeekOfYearPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.weekOfYearPolicy"></a>

```csharp
public double WeekOfYearPolicy { get; }
```

- *Type:* double

---

##### `WeekStart`<sup>Required</sup> <a name="WeekStart" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.weekStart"></a>

```csharp
public double WeekStart { get; }
```

- *Type:* double

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.tfResourceType">TfResourceType</a></code> | <code>string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccount.property.tfResourceType"></a>

```csharp
public string TfResourceType { get; }
```

- *Type:* string

---

## Structs <a name="Structs" id="Structs"></a>

### CurrentOrganizationAccountConfig <a name="CurrentOrganizationAccountConfig" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new CurrentOrganizationAccountConfig {
    SSHProvisionerConnection|WinrmProvisionerConnection Connection = null,
    double|TerraformCount Count = null,
    ITerraformDependable[] DependsOn = null,
    ITerraformIterator ForEach = null,
    TerraformResourceLifecycle Lifecycle = null,
    TerraformProvider Provider = null,
    (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners = null,
    string Name,
    bool|IResolvable AbortDetachedQuery = null,
    string ActivePythonProfiler = null,
    bool|IResolvable AllowBindValuesAccess = null,
    bool|IResolvable AllowClientMfaCaching = null,
    string AllowedSpcsWorkloadTypes = null,
    bool|IResolvable AllowIdToken = null,
    bool|IResolvable Autocommit = null,
    string BaseLocationPrefix = null,
    string BinaryInputFormat = null,
    string BinaryOutputFormat = null,
    string Catalog = null,
    string CatalogSync = null,
    bool|IResolvable ClientEnableLogInfoStatementParameters = null,
    double ClientEncryptionKeySize = null,
    double ClientMemoryLimit = null,
    bool|IResolvable ClientMetadataRequestUseConnectionCtx = null,
    bool|IResolvable ClientMetadataUseSessionDatabase = null,
    double ClientPrefetchThreads = null,
    double ClientResultChunkSize = null,
    bool|IResolvable ClientResultColumnCaseInsensitive = null,
    bool|IResolvable ClientSessionKeepAlive = null,
    double ClientSessionKeepAliveHeartbeatFrequency = null,
    string ClientTimestampTypeMapping = null,
    string Comment = null,
    double CortexCodeCliDailyEstCreditLimitPerUser = null,
    double CortexCodeDesktopDailyEstCreditLimitPerUser = null,
    double CortexCodeSnowsightDailyEstCreditLimitPerUser = null,
    string CortexEnabledCrossRegion = null,
    string CortexModelsAllowlist = null,
    string CsvTimestampFormat = null,
    string DataMetricSchedule = null,
    double DataRetentionTimeInDays = null,
    string DateInputFormat = null,
    string DateOutputFormat = null,
    string DefaultDbtVersion = null,
    string DefaultDdlCollation = null,
    string DefaultNotebookComputePoolCpu = null,
    string DefaultNotebookComputePoolGpu = null,
    string DefaultNullOrdering = null,
    string DefaultStreamlitComputePool = null,
    string DefaultStreamlitNotebookWarehouse = null,
    bool|IResolvable DisableUiDownloadButton = null,
    bool|IResolvable DisableUserPrivilegeGrants = null,
    string DisallowedSpcsWorkloadTypes = null,
    bool|IResolvable EnableAutomaticSensitiveDataClassificationLog = null,
    bool|IResolvable EnableBudgetEventLogging = null,
    bool|IResolvable EnableCortexAnalyst = null,
    bool|IResolvable EnableDataCompaction = null,
    bool|IResolvable EnableEgressCostOptimizer = null,
    bool|IResolvable EnableGetDdlUseDataTypeAlias = null,
    bool|IResolvable EnableIcebergMergeOnRead = null,
    bool|IResolvable EnableIdentifierFirstLogin = null,
    bool|IResolvable EnableInternalStagesPrivatelink = null,
    bool|IResolvable EnableNotebookCreationInPersonalDb = null,
    bool|IResolvable EnablePerAccountAppServicePrivatelinkUrl = null,
    bool|IResolvable EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement = null,
    bool|IResolvable EnableTagPropagationEventLogging = null,
    bool|IResolvable EnableTriSecretAndRekeyOptOutForImageRepository = null,
    bool|IResolvable EnableTriSecretAndRekeyOptOutForSpcsBlockStorage = null,
    bool|IResolvable EnableUnhandledExceptionsReporting = null,
    bool|IResolvable EnableUnloadPhysicalTypeOptimization = null,
    bool|IResolvable EnableUnredactedQuerySyntaxError = null,
    bool|IResolvable EnableUnredactedSecureObjectError = null,
    bool|IResolvable EnforceNetworkRulesForInternalStages = null,
    bool|IResolvable ErrorOnNondeterministicMerge = null,
    bool|IResolvable ErrorOnNondeterministicUpdate = null,
    string EventTable = null,
    bool|IResolvable ExternalOauthAddPrivilegedRolesToBlockedList = null,
    string ExternalVolume = null,
    string GeographyOutputFormat = null,
    string GeometryOutputFormat = null,
    double HybridTableLockTimeout = null,
    double IcebergVersionDefault = null,
    string Id = null,
    string InitialReplicationSizeLimitInTb = null,
    bool|IResolvable JdbcTreatDecimalAsInt = null,
    bool|IResolvable JdbcTreatTimestampNtzAsUtc = null,
    bool|IResolvable JdbcUseSessionTimezone = null,
    double JsonIndent = null,
    bool|IResolvable JsTreatIntegerAsBigint = null,
    string ListingAutoFulfillmentReplicationRefreshSchedule = null,
    double LockTimeout = null,
    string LogEventLevel = null,
    string LogLevel = null,
    double MaxConcurrencyLevel = null,
    double MaxDataExtensionTimeInDays = null,
    string MetricLevel = null,
    double MinDataRetentionTimeInDays = null,
    double MultiStatementCount = null,
    string NetworkPolicy = null,
    bool|IResolvable NoorderSequenceAsDefault = null,
    bool|IResolvable OauthAddPrivilegedRolesToBlockedList = null,
    bool|IResolvable OdbcTreatDecimalAsInt = null,
    string PasswordPolicy = null,
    bool|IResolvable PeriodicDataRekeying = null,
    bool|IResolvable PipeExecutionPaused = null,
    bool|IResolvable PreventUnloadToInlineUrl = null,
    bool|IResolvable PreventUnloadToInternalStages = null,
    string PythonProfilerModules = null,
    string PythonProfilerTargetStage = null,
    string QueryTag = null,
    bool|IResolvable QuotedIdentifiersIgnoreCase = null,
    string ReadConsistencyMode = null,
    bool|IResolvable ReplaceInvalidCharacters = null,
    bool|IResolvable RequireStorageIntegrationForStageCreation = null,
    bool|IResolvable RequireStorageIntegrationForStageOperation = null,
    string ResourceMonitor = null,
    double RowsPerResultset = null,
    bool|IResolvable RowTimestampDefault = null,
    string S3StageVpceDnsName = null,
    string SearchPath = null,
    string ServerlessTaskMaxStatementSize = null,
    string ServerlessTaskMinStatementSize = null,
    double ServiceCallerTokenValiditySecs = null,
    string SessionPolicy = null,
    string SimulatedDataSharingConsumer = null,
    string SqlTraceQueryText = null,
    bool|IResolvable SsoLoginPage = null,
    double StatementQueuedTimeoutInSeconds = null,
    double StatementTimeoutInSeconds = null,
    string StorageSerializationPolicy = null,
    bool|IResolvable StrictJsonOutput = null,
    double SuspendTaskAfterNumFailures = null,
    double TaskAutoRetryAttempts = null,
    string TimeInputFormat = null,
    string TimeOutputFormat = null,
    CurrentOrganizationAccountTimeouts Timeouts = null,
    bool|IResolvable TimestampDayIsAlways24H = null,
    string TimestampInputFormat = null,
    string TimestampLtzOutputFormat = null,
    string TimestampNtzOutputFormat = null,
    string TimestampOutputFormat = null,
    string TimestampTypeMapping = null,
    string TimestampTzOutputFormat = null,
    string Timezone = null,
    string TraceLevel = null,
    bool|IResolvable TransactionAbortOnError = null,
    string TransactionDefaultIsolationLevel = null,
    double TwoDigitCenturyStart = null,
    string UnsupportedDdlAction = null,
    bool|IResolvable UseCachedResult = null,
    string UserTaskManagedInitialWarehouseSize = null,
    double UserTaskMinimumTriggerIntervalInSeconds = null,
    double UserTaskTimeoutMs = null,
    string UseWorkspacesForSql = null,
    double WeekOfYearPolicy = null,
    double WeekStart = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.connection">Connection</a></code> | <code>Io.Cdktn.SSHProvisionerConnection\|Io.Cdktn.WinrmProvisionerConnection</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.count">Count</a></code> | <code>double\|Io.Cdktn.TerraformCount</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dependsOn">DependsOn</a></code> | <code>Io.Cdktn.ITerraformDependable[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.forEach">ForEach</a></code> | <code>Io.Cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.lifecycle">Lifecycle</a></code> | <code>Io.Cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.provider">Provider</a></code> | <code>Io.Cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.provisioners">Provisioners</a></code> | <code>Io.Cdktn.FileProvisioner\|Io.Cdktn.LocalExecProvisioner\|Io.Cdktn.RemoteExecProvisioner[]</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.name">Name</a></code> | <code>string</code> | The identifier (i.e. name) for the organization account within currently used organization. The field name is validated during import and create operations to ensure that it matches the current organization account name. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.abortDetachedQuery">AbortDetachedQuery</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies the action that Snowflake performs for in-progress queries if connectivity is lost due to abrupt termination of a session (e.g. network outage, browser termination, service interruption). For more information, check [ABORT_DETACHED_QUERY docs](https://docs.snowflake.com/en/sql-reference/parameters#abort-detached-query). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.activePythonProfiler">ActivePythonProfiler</a></code> | <code>string</code> | Sets the profiler to use for the session when [profiling Python handler code](https://docs.snowflake.com/en/developer-guide/stored-procedure/python/procedure-python-profiler). Valid values are (case-insensitive): `LINE` \| `MEMORY`. For more information, check [ACTIVE_PYTHON_PROFILER docs](https://docs.snowflake.com/en/sql-reference/parameters#active-python-profiler). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.allowBindValuesAccess">AllowBindValuesAccess</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Used to allow clients to access bind variable values. For more information, check [ALLOW_BIND_VALUES_ACCESS docs](https://docs.snowflake.com/en/sql-reference/parameters#allow-bind-values-access). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.allowClientMfaCaching">AllowClientMfaCaching</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether an MFA token can be saved in the client-side operating system keystore to promote continuous, secure connectivity without users needing to respond to an MFA prompt at the start of each connection attempt to Snowflake. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.allowedSpcsWorkloadTypes">AllowedSpcsWorkloadTypes</a></code> | <code>string</code> | Used to specify the workload types that are allowed in your account to deploy to Snowpark Container Services. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.allowIdToken">AllowIdToken</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether a connection token can be saved in the client-side operating system keystore to promote continuous, secure connectivity without users needing to enter login credentials at the start of each connection attempt to Snowflake. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.autocommit">Autocommit</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether autocommit is enabled for the session. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.baseLocationPrefix">BaseLocationPrefix</a></code> | <code>string</code> | Specifies a prefix for Snowflake to use in the write path for Snowflake-managed Apache Iceberg™ tables. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.binaryInputFormat">BinaryInputFormat</a></code> | <code>string</code> | The format of VARCHAR values passed as input to VARCHAR-to-BINARY conversion functions. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.binaryOutputFormat">BinaryOutputFormat</a></code> | <code>string</code> | The format for VARCHAR values returned as output by BINARY-to-VARCHAR conversion functions. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.catalog">Catalog</a></code> | <code>string</code> | The parameter that specifies the default catalog to use for Iceberg tables. For more information, check [CATALOG docs](https://docs.snowflake.com/en/sql-reference/parameters#catalog). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.catalogSync">CatalogSync</a></code> | <code>string</code> | Specifies the name of your catalog integration for [Snowflake Open Catalog](https://other-docs.snowflake.com/en/opencatalog/overview). Snowflake syncs tables that use the specified catalog integration with your Snowflake Open Catalog account. For more information, see [Sync a Snowflake-managed table with Snowflake Open Catalog](https://docs.snowflake.com/en/user-guide/tables-iceberg-open-catalog-sync). For more information, check [CATALOG_SYNC docs](https://docs.snowflake.com/en/sql-reference/parameters#catalog-sync). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientEnableLogInfoStatementParameters">ClientEnableLogInfoStatementParameters</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Enables users to log the data values bound to [PreparedStatements](https://docs.snowflake.com/en/developer-guide/jdbc/jdbc-api.html#label-jdbc-api-preparedstatement). For more information, check [CLIENT_ENABLE_LOG_INFO_STATEMENT_PARAMETERS docs](https://docs.snowflake.com/en/sql-reference/parameters#client-enable-log-info-statement-parameters). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientEncryptionKeySize">ClientEncryptionKeySize</a></code> | <code>double</code> | Specifies the AES encryption key size, in bits, used by Snowflake to encrypt/decrypt files stored on internal stages (for loading/unloading data) when you use the SNOWFLAKE_FULL encryption type. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientMemoryLimit">ClientMemoryLimit</a></code> | <code>double</code> | Parameter that specifies the maximum amount of memory the JDBC driver or ODBC driver should use for the result set from queries (in MB). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientMetadataRequestUseConnectionCtx">ClientMetadataRequestUseConnectionCtx</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | For specific ODBC functions and JDBC methods, this parameter can change the default search scope from all databases/schemas to the current database/schema. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientMetadataUseSessionDatabase">ClientMetadataUseSessionDatabase</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | For specific ODBC functions and JDBC methods, this parameter can change the default search scope from all databases to the current database. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientPrefetchThreads">ClientPrefetchThreads</a></code> | <code>double</code> | Parameter that specifies the number of threads used by the client to pre-fetch large result sets. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientResultChunkSize">ClientResultChunkSize</a></code> | <code>double</code> | Parameter that specifies the maximum size of each set (or chunk) of query results to download (in MB). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientResultColumnCaseInsensitive">ClientResultColumnCaseInsensitive</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Parameter that indicates whether to match column name case-insensitively in ResultSet.get* methods in JDBC. For more information, check [CLIENT_RESULT_COLUMN_CASE_INSENSITIVE docs](https://docs.snowflake.com/en/sql-reference/parameters#client-result-column-case-insensitive). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientSessionKeepAlive">ClientSessionKeepAlive</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Parameter that indicates whether to force a user to log in again after a period of inactivity in the session. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientSessionKeepAliveHeartbeatFrequency">ClientSessionKeepAliveHeartbeatFrequency</a></code> | <code>double</code> | Number of seconds in-between client attempts to update the token for the session. For more information, check [CLIENT_SESSION_KEEP_ALIVE_HEARTBEAT_FREQUENCY docs](https://docs.snowflake.com/en/sql-reference/parameters#client-session-keep-alive-heartbeat-frequency). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientTimestampTypeMapping">ClientTimestampTypeMapping</a></code> | <code>string</code> | Specifies the [TIMESTAMP_* variation](https://docs.snowflake.com/en/sql-reference/data-types-datetime.html#label-datatypes-timestamp-variations) to use when binding timestamp variables for JDBC or ODBC applications that use the bind API to load data. Valid values are (case-insensitive): `TIMESTAMP_LTZ` \| `TIMESTAMP_NTZ`. For more information, check [CLIENT_TIMESTAMP_TYPE_MAPPING docs](https://docs.snowflake.com/en/sql-reference/parameters#client-timestamp-type-mapping). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.comment">Comment</a></code> | <code>string</code> | Specifies a comment for the organization account. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexCodeCliDailyEstCreditLimitPerUser">CortexCodeCliDailyEstCreditLimitPerUser</a></code> | <code>double</code> | Daily estimated credit limit per user for Cortex Code CLI usage. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexCodeDesktopDailyEstCreditLimitPerUser">CortexCodeDesktopDailyEstCreditLimitPerUser</a></code> | <code>double</code> | Daily estimated credit limit per user for Cortex Code Desktop usage. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexCodeSnowsightDailyEstCreditLimitPerUser">CortexCodeSnowsightDailyEstCreditLimitPerUser</a></code> | <code>double</code> | Daily estimated credit limit per user for Cortex Code Snowsight usage. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexEnabledCrossRegion">CortexEnabledCrossRegion</a></code> | <code>string</code> | Specifies the regions where an inference request may be processed in case the request cannot be processed in the region where request is originally placed. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexModelsAllowlist">CortexModelsAllowlist</a></code> | <code>string</code> | Specifies the models that users in the account can access. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.csvTimestampFormat">CsvTimestampFormat</a></code> | <code>string</code> | Specifies the format for TIMESTAMP values in CSV files downloaded from Snowsight. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dataMetricSchedule">DataMetricSchedule</a></code> | <code>string</code> | Specifies the schedule to run the data metric functions associated to the table. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dataRetentionTimeInDays">DataRetentionTimeInDays</a></code> | <code>double</code> | Specifies the number of days for which Time Travel actions (CLONE and UNDROP) can be performed on the database, as well as specifying the default Time Travel retention time for all schemas created in the database. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dateInputFormat">DateInputFormat</a></code> | <code>string</code> | Specifies the input format for the DATE data type. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dateOutputFormat">DateOutputFormat</a></code> | <code>string</code> | Specifies the display format for the DATE data type. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultDbtVersion">DefaultDbtVersion</a></code> | <code>string</code> | Used to set the default version for all future dbt project objects created in an account. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultDdlCollation">DefaultDdlCollation</a></code> | <code>string</code> | Specifies a default collation specification for all schemas and tables added to the database. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultNotebookComputePoolCpu">DefaultNotebookComputePoolCpu</a></code> | <code>string</code> | Sets the preferred CPU compute pool used for Notebooks on CPU Container Runtime. For more information, check [DEFAULT_NOTEBOOK_COMPUTE_POOL_CPU docs](https://docs.snowflake.com/en/sql-reference/parameters#default-notebook-compute-pool-cpu). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultNotebookComputePoolGpu">DefaultNotebookComputePoolGpu</a></code> | <code>string</code> | Sets the preferred GPU compute pool used for Notebooks on GPU Container Runtime. For more information, check [DEFAULT_NOTEBOOK_COMPUTE_POOL_GPU docs](https://docs.snowflake.com/en/sql-reference/parameters#default-notebook-compute-pool-gpu). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultNullOrdering">DefaultNullOrdering</a></code> | <code>string</code> | Specifies the default ordering of NULL values in a result set ([more details](https://docs.snowflake.com/en/sql-reference/parameters#default-null-ordering)). Valid values are (case-insensitive): `FIRST` \| `LAST`. For more information, check [DEFAULT_NULL_ORDERING docs](https://docs.snowflake.com/en/sql-reference/parameters#default-null-ordering). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultStreamlitComputePool">DefaultStreamlitComputePool</a></code> | <code>string</code> | Specifies the name of the default compute pool to use when creating container-runtime Streamlit apps. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultStreamlitNotebookWarehouse">DefaultStreamlitNotebookWarehouse</a></code> | <code>string</code> | Specifies the name of the default warehouse to use when creating a notebook. For more information, check [DEFAULT_STREAMLIT_NOTEBOOK_WAREHOUSE docs](https://docs.snowflake.com/en/sql-reference/parameters#default-streamlit-notebook-warehouse). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.disableUiDownloadButton">DisableUiDownloadButton</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Controls whether users in an account see a button to download data in Snowsight or the Classic Console, such as a table returned from running a query in a worksheet. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.disableUserPrivilegeGrants">DisableUserPrivilegeGrants</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Controls whether users in an account can grant privileges directly to other users. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.disallowedSpcsWorkloadTypes">DisallowedSpcsWorkloadTypes</a></code> | <code>string</code> | Used to specify the workload types that are disallowed in your account to deploy to Snowpark Container Services. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableAutomaticSensitiveDataClassificationLog">EnableAutomaticSensitiveDataClassificationLog</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Controls whether events from [automatic sensitive data classification](https://docs.snowflake.com/en/user-guide/classify-auto) are logged in the user event table. For more information, check [ENABLE_AUTOMATIC_SENSITIVE_DATA_CLASSIFICATION_LOG docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-automatic-sensitive-data-classification-log). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableBudgetEventLogging">EnableBudgetEventLogging</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Controls whether events from budgets are logged to the event table. For more information, check [ENABLE_BUDGET_EVENT_LOGGING docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-budget-event-logging). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableCortexAnalyst">EnableCortexAnalyst</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Controls whether Cortex Analyst is enabled for the account. For more information, check [ENABLE_CORTEX_ANALYST docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-cortex-analyst). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableDataCompaction">EnableDataCompaction</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether Snowflake should enable data compaction on Snowflake-managed Apache Iceberg™ tables. For more information, check [ENABLE_DATA_COMPACTION docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-data-compaction). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableEgressCostOptimizer">EnableEgressCostOptimizer</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Enables or disables the Listing Cross-cloud auto-fulfillment Egress cost optimizer. For more information, check [ENABLE_EGRESS_COST_OPTIMIZER docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-egress-cost-optimizer). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableGetDdlUseDataTypeAlias">EnableGetDdlUseDataTypeAlias</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether the output returned by the GET_DDL function contains data type synonyms specified in the original DDL statement. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableIcebergMergeOnRead">EnableIcebergMergeOnRead</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to enable merge-on-read behavior for Snowflake-managed Apache Iceberg™ tables. For more information, check [ENABLE_ICEBERG_MERGE_ON_READ docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-iceberg-merge-on-read). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableIdentifierFirstLogin">EnableIdentifierFirstLogin</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Determines the login flow for users. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableInternalStagesPrivatelink">EnableInternalStagesPrivatelink</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether the [SYSTEM$GET_PRIVATELINK_CONFIG](https://docs.snowflake.com/en/sql-reference/functions/system_get_privatelink_config) function returns the private-internal-stages key in the query result. The corresponding value in the query result is used during the configuration process for private connectivity to internal stages. For more information, check [ENABLE_INTERNAL_STAGES_PRIVATELINK docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-internal-stages-privatelink). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableNotebookCreationInPersonalDb">EnableNotebookCreationInPersonalDb</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Used to enable or disable private notebooks on a Snowflake account. For more information, check [ENABLE_NOTEBOOK_CREATION_IN_PERSONAL_DB docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-notebook-creation-in-personal-db). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enablePerAccountAppServicePrivatelinkUrl">EnablePerAccountAppServicePrivatelinkUrl</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether Snowflake generates a per-account private connectivity URL for the Snowflake App Service. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableSpcsBlockStorageSnowflakeFullEncryptionEnforcement">EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Used to enable enforcement of SNOWFLAKE_FULL encryption for Snowpark Container Services block-storage volumes and snapshots. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableTagPropagationEventLogging">EnableTagPropagationEventLogging</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Controls whether Snowflake collects telemetry data for tag propagation. For more information, check [ENABLE_TAG_PROPAGATION_EVENT_LOGGING docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-tag-propagation-event-logging). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableTriSecretAndRekeyOptOutForImageRepository">EnableTriSecretAndRekeyOptOutForImageRepository</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies choice for the [image repository](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/working-with-registry-repository.html#label-registry-and-repository-image-repository) to opt out of Tri-Secret Secure and [Periodic rekeying](https://docs.snowflake.com/en/user-guide/security-encryption-manage.html#label-periodic-rekeying). For more information, check [ENABLE_TRI_SECRET_AND_REKEY_OPT_OUT_FOR_IMAGE_REPOSITORY docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-tri-secret-and-rekey-opt-out-for-image-repository). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableTriSecretAndRekeyOptOutForSpcsBlockStorage">EnableTriSecretAndRekeyOptOutForSpcsBlockStorage</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies the choice for the [Snowpark Container Services block storage volume](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/block-storage-volume) to opt out of Tri-Secret Secure and [Periodic rekeying](https://docs.snowflake.com/en/user-guide/security-encryption-manage.html#label-periodic-rekeying). For more information, check [ENABLE_TRI_SECRET_AND_REKEY_OPT_OUT_FOR_SPCS_BLOCK_STORAGE docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-tri-secret-and-rekey-opt-out-for-spcs-block-storage). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableUnhandledExceptionsReporting">EnableUnhandledExceptionsReporting</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether Snowflake may capture – in an event table – log messages or trace event data for unhandled exceptions in procedure or UDF handler code. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableUnloadPhysicalTypeOptimization">EnableUnloadPhysicalTypeOptimization</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to set the schema for unloaded Parquet files based on the logical column data types (i.e. the types in the unload SQL query or source table) or on the unloaded column values (i.e. the smallest data types and precision that support the values in the output columns of the unload SQL statement or source table). For more information, check [ENABLE_UNLOAD_PHYSICAL_TYPE_OPTIMIZATION docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-unload-physical-type-optimization). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableUnredactedQuerySyntaxError">EnableUnredactedQuerySyntaxError</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Controls whether query text is redacted if a SQL query fails due to a syntax or parsing error. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableUnredactedSecureObjectError">EnableUnredactedSecureObjectError</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Controls whether error messages related to secure objects are redacted in metadata. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enforceNetworkRulesForInternalStages">EnforceNetworkRulesForInternalStages</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether a network policy that uses network rules can restrict access to AWS internal stages. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.errorOnNondeterministicMerge">ErrorOnNondeterministicMerge</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to return an error when the [MERGE](https://docs.snowflake.com/en/sql-reference/sql/merge) command is used to update or delete a target row that joins multiple source rows and the system cannot determine the action to perform on the target row. For more information, check [ERROR_ON_NONDETERMINISTIC_MERGE docs](https://docs.snowflake.com/en/sql-reference/parameters#error-on-nondeterministic-merge). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.errorOnNondeterministicUpdate">ErrorOnNondeterministicUpdate</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to return an error when the [UPDATE](https://docs.snowflake.com/en/sql-reference/sql/update) command is used to update a target row that joins multiple source rows and the system cannot determine the action to perform on the target row. For more information, check [ERROR_ON_NONDETERMINISTIC_UPDATE docs](https://docs.snowflake.com/en/sql-reference/parameters#error-on-nondeterministic-update). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.eventTable">EventTable</a></code> | <code>string</code> | Specifies the name of the event table for logging messages from stored procedures and UDFs contained by the object with which the event table is associated. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.externalOauthAddPrivilegedRolesToBlockedList">ExternalOauthAddPrivilegedRolesToBlockedList</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Determines whether the ACCOUNTADMIN, ORGADMIN, GLOBALORGADMIN, and SECURITYADMIN roles can be used as the primary role when creating a Snowflake session based on the access token from the External OAuth authorization server. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.externalVolume">ExternalVolume</a></code> | <code>string</code> | The parameter that specifies the default external volume to use for Iceberg tables. For more information, check [EXTERNAL_VOLUME docs](https://docs.snowflake.com/en/sql-reference/parameters#external-volume). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.geographyOutputFormat">GeographyOutputFormat</a></code> | <code>string</code> | Display format for [GEOGRAPHY values](https://docs.snowflake.com/en/sql-reference/data-types-geospatial.html#label-data-types-geography). Valid values are (case-insensitive): `GeoJSON` \| `WKT` \| `WKB` \| `EWKT` \| `EWKB`. For more information, check [GEOGRAPHY_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#geography-output-format). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.geometryOutputFormat">GeometryOutputFormat</a></code> | <code>string</code> | Display format for [GEOMETRY values](https://docs.snowflake.com/en/sql-reference/data-types-geospatial.html#label-data-types-geometry). Valid values are (case-insensitive): `GeoJSON` \| `WKT` \| `WKB` \| `EWKT` \| `EWKB`. For more information, check [GEOMETRY_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#geometry-output-format). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.hybridTableLockTimeout">HybridTableLockTimeout</a></code> | <code>double</code> | Number of seconds to wait while trying to acquire row-level locks on a hybrid table, before timing out and aborting the statement. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.icebergVersionDefault">IcebergVersionDefault</a></code> | <code>double</code> | Specifies the Iceberg specification version to conform to when creating new Snowflake-managed Iceberg tables. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.id">Id</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#id \| CurrentOrganizationAccount#id}. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.initialReplicationSizeLimitInTb">InitialReplicationSizeLimitInTb</a></code> | <code>string</code> | Sets the maximum estimated size limit for the initial replication of a primary database to a secondary database (in TB). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jdbcTreatDecimalAsInt">JdbcTreatDecimalAsInt</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies how JDBC processes columns that have a scale of zero (0). For more information, check [JDBC_TREAT_DECIMAL_AS_INT docs](https://docs.snowflake.com/en/sql-reference/parameters#jdbc-treat-decimal-as-int). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jdbcTreatTimestampNtzAsUtc">JdbcTreatTimestampNtzAsUtc</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies how JDBC processes TIMESTAMP_NTZ values ([more details](https://docs.snowflake.com/en/sql-reference/parameters#jdbc-treat-timestamp-ntz-as-utc)). For more information, check [JDBC_TREAT_TIMESTAMP_NTZ_AS_UTC docs](https://docs.snowflake.com/en/sql-reference/parameters#jdbc-treat-timestamp-ntz-as-utc). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jdbcUseSessionTimezone">JdbcUseSessionTimezone</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether the JDBC Driver uses the time zone of the JVM or the time zone of the session (specified by the [TIMEZONE](https://docs.snowflake.com/en/sql-reference/parameters#label-timezone) parameter) for the getDate(), getTime(), and getTimestamp() methods of the ResultSet class. For more information, check [JDBC_USE_SESSION_TIMEZONE docs](https://docs.snowflake.com/en/sql-reference/parameters#jdbc-use-session-timezone). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jsonIndent">JsonIndent</a></code> | <code>double</code> | Specifies the number of blank spaces to indent each new element in JSON output in the session. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jsTreatIntegerAsBigint">JsTreatIntegerAsBigint</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies how the Snowflake Node.js Driver processes numeric columns that have a scale of zero (0), for example INTEGER or NUMBER(p, 0). For more information, check [JS_TREAT_INTEGER_AS_BIGINT docs](https://docs.snowflake.com/en/sql-reference/parameters#js-treat-integer-as-bigint). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.listingAutoFulfillmentReplicationRefreshSchedule">ListingAutoFulfillmentReplicationRefreshSchedule</a></code> | <code>string</code> | Sets the time interval used to refresh the application package based data products to other regions. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.lockTimeout">LockTimeout</a></code> | <code>double</code> | Number of seconds to wait while trying to lock a resource, before timing out and aborting the statement. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.logEventLevel">LogEventLevel</a></code> | <code>string</code> | Specifies the severity level of log events (rows with record type EVENT) that should be ingested and made available in the active event table. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.logLevel">LogLevel</a></code> | <code>string</code> | Specifies the severity level of messages that should be ingested and made available in the active event table. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.maxConcurrencyLevel">MaxConcurrencyLevel</a></code> | <code>double</code> | Specifies the concurrency level for SQL statements (that is, queries and DML) executed by a warehouse. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.maxDataExtensionTimeInDays">MaxDataExtensionTimeInDays</a></code> | <code>double</code> | Object parameter that specifies the maximum number of days for which Snowflake can extend the data retention period for tables in the database to prevent streams on the tables from becoming stale. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.metricLevel">MetricLevel</a></code> | <code>string</code> | Controls how metrics data is ingested into the event table. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.minDataRetentionTimeInDays">MinDataRetentionTimeInDays</a></code> | <code>double</code> | Minimum number of days for which Snowflake retains historical data for performing Time Travel actions (SELECT, CLONE, UNDROP) on an object. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.multiStatementCount">MultiStatementCount</a></code> | <code>double</code> | Number of statements to execute when using the multi-statement capability. For more information, check [MULTI_STATEMENT_COUNT docs](https://docs.snowflake.com/en/sql-reference/parameters#multi-statement-count). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.networkPolicy">NetworkPolicy</a></code> | <code>string</code> | Specifies the network policy to enforce for your account. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.noorderSequenceAsDefault">NoorderSequenceAsDefault</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether the ORDER or NOORDER property is set by default when you create a new sequence or add a new table column. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.oauthAddPrivilegedRolesToBlockedList">OauthAddPrivilegedRolesToBlockedList</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Determines whether the ACCOUNTADMIN, ORGADMIN, GLOBALORGADMIN, and SECURITYADMIN roles can be used as the primary role when creating a Snowflake session based on the access token from Snowflake’s authorization server. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.odbcTreatDecimalAsInt">OdbcTreatDecimalAsInt</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies how ODBC processes columns that have a scale of zero (0). For more information, check [ODBC_TREAT_DECIMAL_AS_INT docs](https://docs.snowflake.com/en/sql-reference/parameters#odbc-treat-decimal-as-int). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.passwordPolicy">PasswordPolicy</a></code> | <code>string</code> | Specifies [password policy](https://docs.snowflake.com/en/user-guide/password-authentication#label-using-password-policies) for the current account. For more information about this resource, see [docs](./password_policy). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.periodicDataRekeying">PeriodicDataRekeying</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | It enables/disables re-encryption of table data with new keys on a yearly basis to provide additional levels of data protection ([more details](https://docs.snowflake.com/en/sql-reference/parameters#periodic-data-rekeying)). For more information, check [PERIODIC_DATA_REKEYING docs](https://docs.snowflake.com/en/sql-reference/parameters#periodic-data-rekeying). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.pipeExecutionPaused">PipeExecutionPaused</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to pause a running pipe, primarily in preparation for transferring ownership of the pipe to a different role. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.preventUnloadToInlineUrl">PreventUnloadToInlineUrl</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to prevent ad hoc data unload operations to external cloud storage locations (that is, [COPY INTO location](https://docs.snowflake.com/en/sql-reference/sql/copy-into-location) statements that specify the cloud storage URL and access settings directly in the statement). For an example, see [Unloading data from a table directly to files in an external location](https://docs.snowflake.com/en/sql-reference/sql/copy-into-location.html#label-copy-into-location-ad-hoc). For more information, check [PREVENT_UNLOAD_TO_INLINE_URL docs](https://docs.snowflake.com/en/sql-reference/parameters#prevent-unload-to-inline-url). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.preventUnloadToInternalStages">PreventUnloadToInternalStages</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to prevent data unload operations to internal (Snowflake) stages using [COPY INTO location](https://docs.snowflake.com/en/sql-reference/sql/copy-into-location) statements. For more information, check [PREVENT_UNLOAD_TO_INTERNAL_STAGES docs](https://docs.snowflake.com/en/sql-reference/parameters#prevent-unload-to-internal-stages). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.pythonProfilerModules">PythonProfilerModules</a></code> | <code>string</code> | Specifies the list of Python modules to include in a report when [profiling Python handler code](https://docs.snowflake.com/en/developer-guide/stored-procedure/python/procedure-python-profiler). For more information, check [PYTHON_PROFILER_MODULES docs](https://docs.snowflake.com/en/sql-reference/parameters#python-profiler-modules). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.pythonProfilerTargetStage">PythonProfilerTargetStage</a></code> | <code>string</code> | Specifies the fully-qualified name of the stage in which to save a report when [profiling Python handler code](https://docs.snowflake.com/en/developer-guide/stored-procedure/python/procedure-python-profiler). For more information, check [PYTHON_PROFILER_TARGET_STAGE docs](https://docs.snowflake.com/en/sql-reference/parameters#python-profiler-target-stage). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.queryTag">QueryTag</a></code> | <code>string</code> | Optional string that can be used to tag queries and other SQL statements executed within a session. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.quotedIdentifiersIgnoreCase">QuotedIdentifiersIgnoreCase</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | If true, the case of quoted identifiers is ignored. For more information, check [QUOTED_IDENTIFIERS_IGNORE_CASE docs](https://docs.snowflake.com/en/sql-reference/parameters#quoted-identifiers-ignore-case). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.readConsistencyMode">ReadConsistencyMode</a></code> | <code>string</code> | Defines the level of consistency guarantees that are required for sessions with near-concurrent changes. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.replaceInvalidCharacters">ReplaceInvalidCharacters</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to replace invalid UTF-8 characters with the Unicode replacement character in query results for an Iceberg table. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.requireStorageIntegrationForStageCreation">RequireStorageIntegrationForStageCreation</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to require a storage integration object as cloud credentials when creating a named external stage (using [CREATE STAGE](https://docs.snowflake.com/en/sql-reference/sql/create-stage)) to access a private cloud storage location. For more information, check [REQUIRE_STORAGE_INTEGRATION_FOR_STAGE_CREATION docs](https://docs.snowflake.com/en/sql-reference/parameters#require-storage-integration-for-stage-creation). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.requireStorageIntegrationForStageOperation">RequireStorageIntegrationForStageOperation</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to require using a named external stage that references a storage integration object as cloud credentials when loading data from or unloading data to a private cloud storage location. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.resourceMonitor">ResourceMonitor</a></code> | <code>string</code> | Parameter that specifies the name of the resource monitor used to control all virtual warehouses created in the account. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.rowsPerResultset">RowsPerResultset</a></code> | <code>double</code> | Specifies the maximum number of rows returned in a result set. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.rowTimestampDefault">RowTimestampDefault</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Use this parameter to set row timestamps by default for new tables in a container. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.s3StageVpceDnsName">S3StageVpceDnsName</a></code> | <code>string</code> | Specifies the DNS name of an Amazon S3 interface endpoint. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.searchPath">SearchPath</a></code> | <code>string</code> | Specifies the path to search to resolve unqualified object names in queries. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.serverlessTaskMaxStatementSize">ServerlessTaskMaxStatementSize</a></code> | <code>string</code> | Specifies the maximum allowed warehouse size for [Serverless tasks](https://docs.snowflake.com/en/user-guide/tasks-intro.html#label-tasks-compute-resources-serverless). Valid values are (case-insensitive): `XSMALL` \| `SMALL` \| `MEDIUM` \| `LARGE` \| `XLARGE` \| `XXLARGE` \| `XXXLARGE` \| `X4LARGE` \| `X5LARGE` \| `X6LARGE`. For more information, check [SERVERLESS_TASK_MAX_STATEMENT_SIZE docs](https://docs.snowflake.com/en/sql-reference/parameters#serverless-task-max-statement-size). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.serverlessTaskMinStatementSize">ServerlessTaskMinStatementSize</a></code> | <code>string</code> | Specifies the minimum allowed warehouse size for [Serverless tasks](https://docs.snowflake.com/en/user-guide/tasks-intro.html#label-tasks-compute-resources-serverless). Valid values are (case-insensitive): `XSMALL` \| `SMALL` \| `MEDIUM` \| `LARGE` \| `XLARGE` \| `XXLARGE` \| `XXXLARGE` \| `X4LARGE` \| `X5LARGE` \| `X6LARGE`. For more information, check [SERVERLESS_TASK_MIN_STATEMENT_SIZE docs](https://docs.snowflake.com/en/sql-reference/parameters#serverless-task-min-statement-size). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.serviceCallerTokenValiditySecs">ServiceCallerTokenValiditySecs</a></code> | <code>double</code> | Controls how long a caller's rights login token is valid for Snowpark Container Services. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.sessionPolicy">SessionPolicy</a></code> | <code>string</code> | Specifies [session policy](https://docs.snowflake.com/en/user-guide/session-policies-using) for the current account. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.simulatedDataSharingConsumer">SimulatedDataSharingConsumer</a></code> | <code>string</code> | Specifies the name of a consumer account to simulate for testing/validating shared data, particularly shared secure views. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.sqlTraceQueryText">SqlTraceQueryText</a></code> | <code>string</code> | Used to specify whether to capture the SQL text of a traced SQL statement. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.ssoLoginPage">SsoLoginPage</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | This deprecated parameter disables preview mode for testing SSO (after enabling federated authentication) before rolling it out to users. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.statementQueuedTimeoutInSeconds">StatementQueuedTimeoutInSeconds</a></code> | <code>double</code> | Amount of time, in seconds, a SQL statement (query, DDL, DML, etc.) remains queued for a warehouse before it is canceled by the system. This parameter can be used in conjunction with the [MAX_CONCURRENCY_LEVEL](https://docs.snowflake.com/en/sql-reference/parameters#label-max-concurrency-level) parameter to ensure a warehouse is never backlogged. For more information, check [STATEMENT_QUEUED_TIMEOUT_IN_SECONDS docs](https://docs.snowflake.com/en/sql-reference/parameters#statement-queued-timeout-in-seconds). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.statementTimeoutInSeconds">StatementTimeoutInSeconds</a></code> | <code>double</code> | Amount of time, in seconds, after which a running SQL statement (query, DDL, DML, etc.) is canceled by the system. For more information, check [STATEMENT_TIMEOUT_IN_SECONDS docs](https://docs.snowflake.com/en/sql-reference/parameters#statement-timeout-in-seconds). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.storageSerializationPolicy">StorageSerializationPolicy</a></code> | <code>string</code> | The storage serialization policy for Iceberg tables that use Snowflake as the catalog. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.strictJsonOutput">StrictJsonOutput</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | This parameter specifies whether JSON output in a session is compatible with the general standard (as described by [http://json.org](http://json.org)). By design, Snowflake allows JSON input that contains non-standard values; however, these non-standard values might result in Snowflake outputting JSON that is incompatible with other platforms and languages. This parameter, when enabled, ensures that Snowflake outputs valid/compatible JSON. For more information, check [STRICT_JSON_OUTPUT docs](https://docs.snowflake.com/en/sql-reference/parameters#strict-json-output). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.suspendTaskAfterNumFailures">SuspendTaskAfterNumFailures</a></code> | <code>double</code> | How many times a task must fail in a row before it is automatically suspended. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.taskAutoRetryAttempts">TaskAutoRetryAttempts</a></code> | <code>double</code> | Maximum automatic retries allowed for a user task. For more information, check [TASK_AUTO_RETRY_ATTEMPTS docs](https://docs.snowflake.com/en/sql-reference/parameters#task-auto-retry-attempts). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timeInputFormat">TimeInputFormat</a></code> | <code>string</code> | Specifies the input format for the TIME data type. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timeOutputFormat">TimeOutputFormat</a></code> | <code>string</code> | Specifies the display format for the TIME data type. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timeouts">Timeouts</a></code> | <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts">CurrentOrganizationAccountTimeouts</a></code> | timeouts block. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampDayIsAlways24H">TimestampDayIsAlways24H</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether the [DATEADD](https://docs.snowflake.com/en/sql-reference/functions/dateadd) function (and its aliases) always consider a day to be exactly 24 hours for expressions that span multiple days. For more information, check [TIMESTAMP_DAY_IS_ALWAYS_24H docs](https://docs.snowflake.com/en/sql-reference/parameters#timestamp-day-is-always-24h). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampInputFormat">TimestampInputFormat</a></code> | <code>string</code> | Specifies the input format for the TIMESTAMP data type alias. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampLtzOutputFormat">TimestampLtzOutputFormat</a></code> | <code>string</code> | Specifies the display format for the TIMESTAMP_LTZ data type. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampNtzOutputFormat">TimestampNtzOutputFormat</a></code> | <code>string</code> | Specifies the display format for the TIMESTAMP_NTZ data type. For more information, check [TIMESTAMP_NTZ_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#timestamp-ntz-output-format). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampOutputFormat">TimestampOutputFormat</a></code> | <code>string</code> | Specifies the display format for the TIMESTAMP data type alias. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampTypeMapping">TimestampTypeMapping</a></code> | <code>string</code> | Specifies the TIMESTAMP_* variation that the TIMESTAMP data type alias maps to. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampTzOutputFormat">TimestampTzOutputFormat</a></code> | <code>string</code> | Specifies the display format for the TIMESTAMP_TZ data type. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timezone">Timezone</a></code> | <code>string</code> | Specifies the time zone for the session. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.traceLevel">TraceLevel</a></code> | <code>string</code> | Controls how trace events are ingested into the event table. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.transactionAbortOnError">TransactionAbortOnError</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies the action to perform when a statement issued within a non-autocommit transaction returns with an error. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.transactionDefaultIsolationLevel">TransactionDefaultIsolationLevel</a></code> | <code>string</code> | Specifies the isolation level for transactions in the user session. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.twoDigitCenturyStart">TwoDigitCenturyStart</a></code> | <code>double</code> | Specifies the “century start” year for 2-digit years (i.e. the earliest year such dates can represent). This parameter prevents ambiguous dates when importing or converting data with the `YY` date format component (i.e. years represented as 2 digits). For more information, check [TWO_DIGIT_CENTURY_START docs](https://docs.snowflake.com/en/sql-reference/parameters#two-digit-century-start). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.unsupportedDdlAction">UnsupportedDdlAction</a></code> | <code>string</code> | Determines if an unsupported (i.e. non-default) value specified for a constraint property returns an error. Valid values are (case-insensitive): `IGNORE` \| `FAIL`. For more information, check [UNSUPPORTED_DDL_ACTION docs](https://docs.snowflake.com/en/sql-reference/parameters#unsupported-ddl-action). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.useCachedResult">UseCachedResult</a></code> | <code>bool\|Io.Cdktn.IResolvable</code> | Specifies whether to reuse persisted query results, if available, when a matching query is submitted. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.userTaskManagedInitialWarehouseSize">UserTaskManagedInitialWarehouseSize</a></code> | <code>string</code> | The initial size of warehouse to use for managed warehouses in the absence of history. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.userTaskMinimumTriggerIntervalInSeconds">UserTaskMinimumTriggerIntervalInSeconds</a></code> | <code>double</code> | Minimum amount of time between Triggered Task executions in seconds. For more information, check [USER_TASK_MINIMUM_TRIGGER_INTERVAL_IN_SECONDS docs](https://docs.snowflake.com/en/sql-reference/parameters#user-task-minimum-trigger-interval-in-seconds). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.userTaskTimeoutMs">UserTaskTimeoutMs</a></code> | <code>double</code> | User task execution timeout in milliseconds. For more information, check [USER_TASK_TIMEOUT_MS docs](https://docs.snowflake.com/en/sql-reference/parameters#user-task-timeout-ms). |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.useWorkspacesForSql">UseWorkspacesForSql</a></code> | <code>string</code> | Controls whether the Workspaces editor is the default SQL editing experience for the account. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.weekOfYearPolicy">WeekOfYearPolicy</a></code> | <code>double</code> | Specifies how the weeks in a given year are computed. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.weekStart">WeekStart</a></code> | <code>double</code> | Specifies the first day of the week (used by week-related date functions). |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.connection"></a>

```csharp
public SSHProvisionerConnection|WinrmProvisionerConnection Connection { get; set; }
```

- *Type:* Io.Cdktn.SSHProvisionerConnection|Io.Cdktn.WinrmProvisionerConnection

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.count"></a>

```csharp
public double|TerraformCount Count { get; set; }
```

- *Type:* double|Io.Cdktn.TerraformCount

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dependsOn"></a>

```csharp
public ITerraformDependable[] DependsOn { get; set; }
```

- *Type:* Io.Cdktn.ITerraformDependable[]

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.forEach"></a>

```csharp
public ITerraformIterator ForEach { get; set; }
```

- *Type:* Io.Cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.lifecycle"></a>

```csharp
public TerraformResourceLifecycle Lifecycle { get; set; }
```

- *Type:* Io.Cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.provider"></a>

```csharp
public TerraformProvider Provider { get; set; }
```

- *Type:* Io.Cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.provisioners"></a>

```csharp
public (FileProvisioner|LocalExecProvisioner|RemoteExecProvisioner)[] Provisioners { get; set; }
```

- *Type:* Io.Cdktn.FileProvisioner|Io.Cdktn.LocalExecProvisioner|Io.Cdktn.RemoteExecProvisioner[]

---

##### `Name`<sup>Required</sup> <a name="Name" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.name"></a>

```csharp
public string Name { get; set; }
```

- *Type:* string

The identifier (i.e. name) for the organization account within currently used organization. The field name is validated during import and create operations to ensure that it matches the current organization account name.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#name | CurrentOrganizationAccount#name}

---

##### `AbortDetachedQuery`<sup>Optional</sup> <a name="AbortDetachedQuery" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.abortDetachedQuery"></a>

```csharp
public bool|IResolvable AbortDetachedQuery { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies the action that Snowflake performs for in-progress queries if connectivity is lost due to abrupt termination of a session (e.g. network outage, browser termination, service interruption). For more information, check [ABORT_DETACHED_QUERY docs](https://docs.snowflake.com/en/sql-reference/parameters#abort-detached-query).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#abort_detached_query | CurrentOrganizationAccount#abort_detached_query}

---

##### `ActivePythonProfiler`<sup>Optional</sup> <a name="ActivePythonProfiler" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.activePythonProfiler"></a>

```csharp
public string ActivePythonProfiler { get; set; }
```

- *Type:* string

Sets the profiler to use for the session when [profiling Python handler code](https://docs.snowflake.com/en/developer-guide/stored-procedure/python/procedure-python-profiler). Valid values are (case-insensitive): `LINE` | `MEMORY`. For more information, check [ACTIVE_PYTHON_PROFILER docs](https://docs.snowflake.com/en/sql-reference/parameters#active-python-profiler).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#active_python_profiler | CurrentOrganizationAccount#active_python_profiler}

---

##### `AllowBindValuesAccess`<sup>Optional</sup> <a name="AllowBindValuesAccess" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.allowBindValuesAccess"></a>

```csharp
public bool|IResolvable AllowBindValuesAccess { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Used to allow clients to access bind variable values. For more information, check [ALLOW_BIND_VALUES_ACCESS docs](https://docs.snowflake.com/en/sql-reference/parameters#allow-bind-values-access).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#allow_bind_values_access | CurrentOrganizationAccount#allow_bind_values_access}

---

##### `AllowClientMfaCaching`<sup>Optional</sup> <a name="AllowClientMfaCaching" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.allowClientMfaCaching"></a>

```csharp
public bool|IResolvable AllowClientMfaCaching { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether an MFA token can be saved in the client-side operating system keystore to promote continuous, secure connectivity without users needing to respond to an MFA prompt at the start of each connection attempt to Snowflake.

For details and the list of supported Snowflake-provided clients, see [Using MFA token caching to minimize the number of prompts during authentication — optional.](https://docs.snowflake.com/en/user-guide/security-mfa.html#label-mfa-token-caching) For more information, check [ALLOW_CLIENT_MFA_CACHING docs](https://docs.snowflake.com/en/sql-reference/parameters#allow-client-mfa-caching).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#allow_client_mfa_caching | CurrentOrganizationAccount#allow_client_mfa_caching}

---

##### `AllowedSpcsWorkloadTypes`<sup>Optional</sup> <a name="AllowedSpcsWorkloadTypes" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.allowedSpcsWorkloadTypes"></a>

```csharp
public string AllowedSpcsWorkloadTypes { get; set; }
```

- *Type:* string

Used to specify the workload types that are allowed in your account to deploy to Snowpark Container Services.

For more information, check [ALLOWED_SPCS_WORKLOAD_TYPES docs](https://docs.snowflake.com/en/sql-reference/parameters#allowed-spcs-workload-types).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#allowed_spcs_workload_types | CurrentOrganizationAccount#allowed_spcs_workload_types}

---

##### `AllowIdToken`<sup>Optional</sup> <a name="AllowIdToken" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.allowIdToken"></a>

```csharp
public bool|IResolvable AllowIdToken { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether a connection token can be saved in the client-side operating system keystore to promote continuous, secure connectivity without users needing to enter login credentials at the start of each connection attempt to Snowflake.

For details and the list of supported Snowflake-provided clients, see [Using connection caching to minimize the number of prompts for authentication — optional.](https://docs.snowflake.com/en/user-guide/admin-security-fed-auth-use.html#label-browser-based-sso-connection-caching) For more information, check [ALLOW_ID_TOKEN docs](https://docs.snowflake.com/en/sql-reference/parameters#allow-id-token).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#allow_id_token | CurrentOrganizationAccount#allow_id_token}

---

##### `Autocommit`<sup>Optional</sup> <a name="Autocommit" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.autocommit"></a>

```csharp
public bool|IResolvable Autocommit { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether autocommit is enabled for the session.

Autocommit determines whether a DML statement, when executed without an active transaction, is automatically committed after the statement successfully completes. For more information, see [Transactions](https://docs.snowflake.com/en/sql-reference/transactions). For more information, check [AUTOCOMMIT docs](https://docs.snowflake.com/en/sql-reference/parameters#autocommit).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#autocommit | CurrentOrganizationAccount#autocommit}

---

##### `BaseLocationPrefix`<sup>Optional</sup> <a name="BaseLocationPrefix" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.baseLocationPrefix"></a>

```csharp
public string BaseLocationPrefix { get; set; }
```

- *Type:* string

Specifies a prefix for Snowflake to use in the write path for Snowflake-managed Apache Iceberg™ tables.

For more information, see [data and metadata directories for Iceberg tables](https://docs.snowflake.com/en/user-guide/tables-iceberg-storage.html#label-tables-iceberg-configure-external-volume-base-location). For more information, check [BASE_LOCATION_PREFIX docs](https://docs.snowflake.com/en/sql-reference/parameters#base-location-prefix).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#base_location_prefix | CurrentOrganizationAccount#base_location_prefix}

---

##### `BinaryInputFormat`<sup>Optional</sup> <a name="BinaryInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.binaryInputFormat"></a>

```csharp
public string BinaryInputFormat { get; set; }
```

- *Type:* string

The format of VARCHAR values passed as input to VARCHAR-to-BINARY conversion functions.

For more information, see [Binary input and output](https://docs.snowflake.com/en/sql-reference/binary-input-output). Valid values are (case-insensitive): `HEX` | `BASE64` | `UTF8`. For more information, check [BINARY_INPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#binary-input-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#binary_input_format | CurrentOrganizationAccount#binary_input_format}

---

##### `BinaryOutputFormat`<sup>Optional</sup> <a name="BinaryOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.binaryOutputFormat"></a>

```csharp
public string BinaryOutputFormat { get; set; }
```

- *Type:* string

The format for VARCHAR values returned as output by BINARY-to-VARCHAR conversion functions.

For more information, see [Binary input and output](https://docs.snowflake.com/en/sql-reference/binary-input-output). Valid values are (case-insensitive): `HEX` | `BASE64`. For more information, check [BINARY_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#binary-output-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#binary_output_format | CurrentOrganizationAccount#binary_output_format}

---

##### `Catalog`<sup>Optional</sup> <a name="Catalog" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.catalog"></a>

```csharp
public string Catalog { get; set; }
```

- *Type:* string

The parameter that specifies the default catalog to use for Iceberg tables. For more information, check [CATALOG docs](https://docs.snowflake.com/en/sql-reference/parameters#catalog).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#catalog | CurrentOrganizationAccount#catalog}

---

##### `CatalogSync`<sup>Optional</sup> <a name="CatalogSync" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.catalogSync"></a>

```csharp
public string CatalogSync { get; set; }
```

- *Type:* string

Specifies the name of your catalog integration for [Snowflake Open Catalog](https://other-docs.snowflake.com/en/opencatalog/overview). Snowflake syncs tables that use the specified catalog integration with your Snowflake Open Catalog account. For more information, see [Sync a Snowflake-managed table with Snowflake Open Catalog](https://docs.snowflake.com/en/user-guide/tables-iceberg-open-catalog-sync). For more information, check [CATALOG_SYNC docs](https://docs.snowflake.com/en/sql-reference/parameters#catalog-sync).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#catalog_sync | CurrentOrganizationAccount#catalog_sync}

---

##### `ClientEnableLogInfoStatementParameters`<sup>Optional</sup> <a name="ClientEnableLogInfoStatementParameters" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientEnableLogInfoStatementParameters"></a>

```csharp
public bool|IResolvable ClientEnableLogInfoStatementParameters { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Enables users to log the data values bound to [PreparedStatements](https://docs.snowflake.com/en/developer-guide/jdbc/jdbc-api.html#label-jdbc-api-preparedstatement). For more information, check [CLIENT_ENABLE_LOG_INFO_STATEMENT_PARAMETERS docs](https://docs.snowflake.com/en/sql-reference/parameters#client-enable-log-info-statement-parameters).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_enable_log_info_statement_parameters | CurrentOrganizationAccount#client_enable_log_info_statement_parameters}

---

##### `ClientEncryptionKeySize`<sup>Optional</sup> <a name="ClientEncryptionKeySize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientEncryptionKeySize"></a>

```csharp
public double ClientEncryptionKeySize { get; set; }
```

- *Type:* double

Specifies the AES encryption key size, in bits, used by Snowflake to encrypt/decrypt files stored on internal stages (for loading/unloading data) when you use the SNOWFLAKE_FULL encryption type.

For more information, check [CLIENT_ENCRYPTION_KEY_SIZE docs](https://docs.snowflake.com/en/sql-reference/parameters#client-encryption-key-size).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_encryption_key_size | CurrentOrganizationAccount#client_encryption_key_size}

---

##### `ClientMemoryLimit`<sup>Optional</sup> <a name="ClientMemoryLimit" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientMemoryLimit"></a>

```csharp
public double ClientMemoryLimit { get; set; }
```

- *Type:* double

Parameter that specifies the maximum amount of memory the JDBC driver or ODBC driver should use for the result set from queries (in MB).

For more information, check [CLIENT_MEMORY_LIMIT docs](https://docs.snowflake.com/en/sql-reference/parameters#client-memory-limit).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_memory_limit | CurrentOrganizationAccount#client_memory_limit}

---

##### `ClientMetadataRequestUseConnectionCtx`<sup>Optional</sup> <a name="ClientMetadataRequestUseConnectionCtx" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientMetadataRequestUseConnectionCtx"></a>

```csharp
public bool|IResolvable ClientMetadataRequestUseConnectionCtx { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

For specific ODBC functions and JDBC methods, this parameter can change the default search scope from all databases/schemas to the current database/schema.

The narrower search typically returns fewer rows and executes more quickly. For more information, check [CLIENT_METADATA_REQUEST_USE_CONNECTION_CTX docs](https://docs.snowflake.com/en/sql-reference/parameters#client-metadata-request-use-connection-ctx).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_metadata_request_use_connection_ctx | CurrentOrganizationAccount#client_metadata_request_use_connection_ctx}

---

##### `ClientMetadataUseSessionDatabase`<sup>Optional</sup> <a name="ClientMetadataUseSessionDatabase" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientMetadataUseSessionDatabase"></a>

```csharp
public bool|IResolvable ClientMetadataUseSessionDatabase { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

For specific ODBC functions and JDBC methods, this parameter can change the default search scope from all databases to the current database.

The narrower search typically returns fewer rows and executes more quickly ([more details on the usage](https://docs.snowflake.com/en/sql-reference/parameters#client-metadata-use-session-database)). For more information, check [CLIENT_METADATA_USE_SESSION_DATABASE docs](https://docs.snowflake.com/en/sql-reference/parameters#client-metadata-use-session-database).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_metadata_use_session_database | CurrentOrganizationAccount#client_metadata_use_session_database}

---

##### `ClientPrefetchThreads`<sup>Optional</sup> <a name="ClientPrefetchThreads" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientPrefetchThreads"></a>

```csharp
public double ClientPrefetchThreads { get; set; }
```

- *Type:* double

Parameter that specifies the number of threads used by the client to pre-fetch large result sets.

The driver will attempt to honor the parameter value, but defines the minimum and maximum values (depending on your system’s resources) to improve performance. For more information, check [CLIENT_PREFETCH_THREADS docs](https://docs.snowflake.com/en/sql-reference/parameters#client-prefetch-threads).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_prefetch_threads | CurrentOrganizationAccount#client_prefetch_threads}

---

##### `ClientResultChunkSize`<sup>Optional</sup> <a name="ClientResultChunkSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientResultChunkSize"></a>

```csharp
public double ClientResultChunkSize { get; set; }
```

- *Type:* double

Parameter that specifies the maximum size of each set (or chunk) of query results to download (in MB).

The JDBC driver downloads query results in chunks. For more information, check [CLIENT_RESULT_CHUNK_SIZE docs](https://docs.snowflake.com/en/sql-reference/parameters#client-result-chunk-size).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_result_chunk_size | CurrentOrganizationAccount#client_result_chunk_size}

---

##### `ClientResultColumnCaseInsensitive`<sup>Optional</sup> <a name="ClientResultColumnCaseInsensitive" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientResultColumnCaseInsensitive"></a>

```csharp
public bool|IResolvable ClientResultColumnCaseInsensitive { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Parameter that indicates whether to match column name case-insensitively in ResultSet.get* methods in JDBC. For more information, check [CLIENT_RESULT_COLUMN_CASE_INSENSITIVE docs](https://docs.snowflake.com/en/sql-reference/parameters#client-result-column-case-insensitive).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_result_column_case_insensitive | CurrentOrganizationAccount#client_result_column_case_insensitive}

---

##### `ClientSessionKeepAlive`<sup>Optional</sup> <a name="ClientSessionKeepAlive" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientSessionKeepAlive"></a>

```csharp
public bool|IResolvable ClientSessionKeepAlive { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Parameter that indicates whether to force a user to log in again after a period of inactivity in the session.

For more information, check [CLIENT_SESSION_KEEP_ALIVE docs](https://docs.snowflake.com/en/sql-reference/parameters#client-session-keep-alive).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_session_keep_alive | CurrentOrganizationAccount#client_session_keep_alive}

---

##### `ClientSessionKeepAliveHeartbeatFrequency`<sup>Optional</sup> <a name="ClientSessionKeepAliveHeartbeatFrequency" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientSessionKeepAliveHeartbeatFrequency"></a>

```csharp
public double ClientSessionKeepAliveHeartbeatFrequency { get; set; }
```

- *Type:* double

Number of seconds in-between client attempts to update the token for the session. For more information, check [CLIENT_SESSION_KEEP_ALIVE_HEARTBEAT_FREQUENCY docs](https://docs.snowflake.com/en/sql-reference/parameters#client-session-keep-alive-heartbeat-frequency).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_session_keep_alive_heartbeat_frequency | CurrentOrganizationAccount#client_session_keep_alive_heartbeat_frequency}

---

##### `ClientTimestampTypeMapping`<sup>Optional</sup> <a name="ClientTimestampTypeMapping" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.clientTimestampTypeMapping"></a>

```csharp
public string ClientTimestampTypeMapping { get; set; }
```

- *Type:* string

Specifies the [TIMESTAMP_* variation](https://docs.snowflake.com/en/sql-reference/data-types-datetime.html#label-datatypes-timestamp-variations) to use when binding timestamp variables for JDBC or ODBC applications that use the bind API to load data. Valid values are (case-insensitive): `TIMESTAMP_LTZ` | `TIMESTAMP_NTZ`. For more information, check [CLIENT_TIMESTAMP_TYPE_MAPPING docs](https://docs.snowflake.com/en/sql-reference/parameters#client-timestamp-type-mapping).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#client_timestamp_type_mapping | CurrentOrganizationAccount#client_timestamp_type_mapping}

---

##### `Comment`<sup>Optional</sup> <a name="Comment" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.comment"></a>

```csharp
public string Comment { get; set; }
```

- *Type:* string

Specifies a comment for the organization account.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#comment | CurrentOrganizationAccount#comment}

---

##### `CortexCodeCliDailyEstCreditLimitPerUser`<sup>Optional</sup> <a name="CortexCodeCliDailyEstCreditLimitPerUser" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexCodeCliDailyEstCreditLimitPerUser"></a>

```csharp
public double CortexCodeCliDailyEstCreditLimitPerUser { get; set; }
```

- *Type:* double

Daily estimated credit limit per user for Cortex Code CLI usage.

Set to `-1` for the default (unlimited), `0` to block usage, or a positive value to cap a user's estimated credit usage over a rolling 24-hour window. For more information, see [Cortex Code credit usage limits](https://docs.snowflake.com/en/user-guide/cortex-code/credit-usage-limit). For more information, check [CORTEX_CODE_CLI_DAILY_EST_CREDIT_LIMIT_PER_USER docs](https://docs.snowflake.com/en/sql-reference/parameters#cortex-code-cli-daily-est-credit-limit-per-user).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#cortex_code_cli_daily_est_credit_limit_per_user | CurrentOrganizationAccount#cortex_code_cli_daily_est_credit_limit_per_user}

---

##### `CortexCodeDesktopDailyEstCreditLimitPerUser`<sup>Optional</sup> <a name="CortexCodeDesktopDailyEstCreditLimitPerUser" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexCodeDesktopDailyEstCreditLimitPerUser"></a>

```csharp
public double CortexCodeDesktopDailyEstCreditLimitPerUser { get; set; }
```

- *Type:* double

Daily estimated credit limit per user for Cortex Code Desktop usage.

Set to `-1` for the default (unlimited), `0` to block usage, or a positive value to cap a user's estimated credit usage over a rolling 24-hour window. For more information, see [Cortex Code credit usage limits](https://docs.snowflake.com/en/user-guide/cortex-code/credit-usage-limit). For more information, check [CORTEX_CODE_DESKTOP_DAILY_EST_CREDIT_LIMIT_PER_USER docs](https://docs.snowflake.com/en/sql-reference/parameters#cortex-code-desktop-daily-est-credit-limit-per-user).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#cortex_code_desktop_daily_est_credit_limit_per_user | CurrentOrganizationAccount#cortex_code_desktop_daily_est_credit_limit_per_user}

---

##### `CortexCodeSnowsightDailyEstCreditLimitPerUser`<sup>Optional</sup> <a name="CortexCodeSnowsightDailyEstCreditLimitPerUser" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexCodeSnowsightDailyEstCreditLimitPerUser"></a>

```csharp
public double CortexCodeSnowsightDailyEstCreditLimitPerUser { get; set; }
```

- *Type:* double

Daily estimated credit limit per user for Cortex Code Snowsight usage.

Set to `-1` for the default (unlimited), `0` to block usage, or a positive value to cap a user's estimated credit usage over a rolling 24-hour window. For more information, see [Cortex Code credit usage limits](https://docs.snowflake.com/en/user-guide/cortex-code/credit-usage-limit). For more information, check [CORTEX_CODE_SNOWSIGHT_DAILY_EST_CREDIT_LIMIT_PER_USER docs](https://docs.snowflake.com/en/sql-reference/parameters#cortex-code-snowsight-daily-est-credit-limit-per-user).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#cortex_code_snowsight_daily_est_credit_limit_per_user | CurrentOrganizationAccount#cortex_code_snowsight_daily_est_credit_limit_per_user}

---

##### `CortexEnabledCrossRegion`<sup>Optional</sup> <a name="CortexEnabledCrossRegion" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexEnabledCrossRegion"></a>

```csharp
public string CortexEnabledCrossRegion { get; set; }
```

- *Type:* string

Specifies the regions where an inference request may be processed in case the request cannot be processed in the region where request is originally placed.

Specifying DISABLED disables cross-region inferencing. For examples and details, see [Cross-region inference](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cross-region-inference). For more information, check [CORTEX_ENABLED_CROSS_REGION docs](https://docs.snowflake.com/en/sql-reference/parameters#cortex-enabled-cross-region).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#cortex_enabled_cross_region | CurrentOrganizationAccount#cortex_enabled_cross_region}

---

##### `CortexModelsAllowlist`<sup>Optional</sup> <a name="CortexModelsAllowlist" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.cortexModelsAllowlist"></a>

```csharp
public string CortexModelsAllowlist { get; set; }
```

- *Type:* string

Specifies the models that users in the account can access.

Use this parameter to allowlist models for all users in the account. If you need to provide specific users with access beyond what you’ve specified in the allowlist, use role-based access control instead. For more information, see [Model allowlist](https://docs.snowflake.com/en/user-guide/snowflake-cortex/aisql.html#label-cortex-llm-allowlist). For more information, check [CORTEX_MODELS_ALLOWLIST docs](https://docs.snowflake.com/en/sql-reference/parameters#cortex-models-allowlist).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#cortex_models_allowlist | CurrentOrganizationAccount#cortex_models_allowlist}

---

##### `CsvTimestampFormat`<sup>Optional</sup> <a name="CsvTimestampFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.csvTimestampFormat"></a>

```csharp
public string CsvTimestampFormat { get; set; }
```

- *Type:* string

Specifies the format for TIMESTAMP values in CSV files downloaded from Snowsight.

If this parameter is not set, [TIMESTAMP_LTZ_OUTPUT_FORMAT](https://docs.snowflake.com/en/sql-reference/parameters#label-timestamp-ltz-output-format) will be used for TIMESTAMP_LTZ values, [TIMESTAMP_TZ_OUTPUT_FORMAT](https://docs.snowflake.com/en/sql-reference/parameters#label-timestamp-tz-output-format) will be used for TIMESTAMP_TZ and [TIMESTAMP_NTZ_OUTPUT_FORMAT](https://docs.snowflake.com/en/sql-reference/parameters#label-timestamp-ntz-output-format) for TIMESTAMP_NTZ values. For more information, see [Date and time input and output formats](https://docs.snowflake.com/en/sql-reference/date-time-input-output) or [Download your query results](https://docs.snowflake.com/en/user-guide/ui-snowsight-query.html#label-snowsight-download-query-results). For more information, check [CSV_TIMESTAMP_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#csv-timestamp-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#csv_timestamp_format | CurrentOrganizationAccount#csv_timestamp_format}

---

##### `DataMetricSchedule`<sup>Optional</sup> <a name="DataMetricSchedule" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dataMetricSchedule"></a>

```csharp
public string DataMetricSchedule { get; set; }
```

- *Type:* string

Specifies the schedule to run the data metric functions associated to the table.

All data metric functions on the table or view follow the same schedule. For more information, check [DATA_METRIC_SCHEDULE docs](https://docs.snowflake.com/en/sql-reference/parameters#data-metric-schedule).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#data_metric_schedule | CurrentOrganizationAccount#data_metric_schedule}

---

##### `DataRetentionTimeInDays`<sup>Optional</sup> <a name="DataRetentionTimeInDays" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dataRetentionTimeInDays"></a>

```csharp
public double DataRetentionTimeInDays { get; set; }
```

- *Type:* double

Specifies the number of days for which Time Travel actions (CLONE and UNDROP) can be performed on the database, as well as specifying the default Time Travel retention time for all schemas created in the database.

For more details, see [Understanding & Using Time Travel](https://docs.snowflake.com/en/user-guide/data-time-travel). For more information, check [DATA_RETENTION_TIME_IN_DAYS docs](https://docs.snowflake.com/en/sql-reference/parameters#data-retention-time-in-days).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#data_retention_time_in_days | CurrentOrganizationAccount#data_retention_time_in_days}

---

##### `DateInputFormat`<sup>Optional</sup> <a name="DateInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dateInputFormat"></a>

```csharp
public string DateInputFormat { get; set; }
```

- *Type:* string

Specifies the input format for the DATE data type.

For more information, see [Date and time input and output formats](https://docs.snowflake.com/en/sql-reference/date-time-input-output). For more information, check [DATE_INPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#date-input-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#date_input_format | CurrentOrganizationAccount#date_input_format}

---

##### `DateOutputFormat`<sup>Optional</sup> <a name="DateOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.dateOutputFormat"></a>

```csharp
public string DateOutputFormat { get; set; }
```

- *Type:* string

Specifies the display format for the DATE data type.

For more information, see [Date and time input and output formats](https://docs.snowflake.com/en/sql-reference/date-time-input-output). For more information, check [DATE_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#date-output-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#date_output_format | CurrentOrganizationAccount#date_output_format}

---

##### `DefaultDbtVersion`<sup>Optional</sup> <a name="DefaultDbtVersion" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultDbtVersion"></a>

```csharp
public string DefaultDbtVersion { get; set; }
```

- *Type:* string

Used to set the default version for all future dbt project objects created in an account.

For more information, check [DEFAULT_DBT_VERSION docs](https://docs.snowflake.com/en/sql-reference/parameters#default-dbt-version).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#default_dbt_version | CurrentOrganizationAccount#default_dbt_version}

---

##### `DefaultDdlCollation`<sup>Optional</sup> <a name="DefaultDdlCollation" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultDdlCollation"></a>

```csharp
public string DefaultDdlCollation { get; set; }
```

- *Type:* string

Specifies a default collation specification for all schemas and tables added to the database.

It can be overridden on schema or table level. For more information, see [collation specification](https://docs.snowflake.com/en/sql-reference/collation#label-collation-specification). For more information, check [DEFAULT_DDL_COLLATION docs](https://docs.snowflake.com/en/sql-reference/parameters#default-ddl-collation).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#default_ddl_collation | CurrentOrganizationAccount#default_ddl_collation}

---

##### `DefaultNotebookComputePoolCpu`<sup>Optional</sup> <a name="DefaultNotebookComputePoolCpu" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultNotebookComputePoolCpu"></a>

```csharp
public string DefaultNotebookComputePoolCpu { get; set; }
```

- *Type:* string

Sets the preferred CPU compute pool used for Notebooks on CPU Container Runtime. For more information, check [DEFAULT_NOTEBOOK_COMPUTE_POOL_CPU docs](https://docs.snowflake.com/en/sql-reference/parameters#default-notebook-compute-pool-cpu).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#default_notebook_compute_pool_cpu | CurrentOrganizationAccount#default_notebook_compute_pool_cpu}

---

##### `DefaultNotebookComputePoolGpu`<sup>Optional</sup> <a name="DefaultNotebookComputePoolGpu" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultNotebookComputePoolGpu"></a>

```csharp
public string DefaultNotebookComputePoolGpu { get; set; }
```

- *Type:* string

Sets the preferred GPU compute pool used for Notebooks on GPU Container Runtime. For more information, check [DEFAULT_NOTEBOOK_COMPUTE_POOL_GPU docs](https://docs.snowflake.com/en/sql-reference/parameters#default-notebook-compute-pool-gpu).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#default_notebook_compute_pool_gpu | CurrentOrganizationAccount#default_notebook_compute_pool_gpu}

---

##### `DefaultNullOrdering`<sup>Optional</sup> <a name="DefaultNullOrdering" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultNullOrdering"></a>

```csharp
public string DefaultNullOrdering { get; set; }
```

- *Type:* string

Specifies the default ordering of NULL values in a result set ([more details](https://docs.snowflake.com/en/sql-reference/parameters#default-null-ordering)). Valid values are (case-insensitive): `FIRST` | `LAST`. For more information, check [DEFAULT_NULL_ORDERING docs](https://docs.snowflake.com/en/sql-reference/parameters#default-null-ordering).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#default_null_ordering | CurrentOrganizationAccount#default_null_ordering}

---

##### `DefaultStreamlitComputePool`<sup>Optional</sup> <a name="DefaultStreamlitComputePool" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultStreamlitComputePool"></a>

```csharp
public string DefaultStreamlitComputePool { get; set; }
```

- *Type:* string

Specifies the name of the default compute pool to use when creating container-runtime Streamlit apps.

For more information, check [DEFAULT_STREAMLIT_COMPUTE_POOL docs](https://docs.snowflake.com/en/sql-reference/parameters#default-streamlit-compute-pool).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#default_streamlit_compute_pool | CurrentOrganizationAccount#default_streamlit_compute_pool}

---

##### `DefaultStreamlitNotebookWarehouse`<sup>Optional</sup> <a name="DefaultStreamlitNotebookWarehouse" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.defaultStreamlitNotebookWarehouse"></a>

```csharp
public string DefaultStreamlitNotebookWarehouse { get; set; }
```

- *Type:* string

Specifies the name of the default warehouse to use when creating a notebook. For more information, check [DEFAULT_STREAMLIT_NOTEBOOK_WAREHOUSE docs](https://docs.snowflake.com/en/sql-reference/parameters#default-streamlit-notebook-warehouse).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#default_streamlit_notebook_warehouse | CurrentOrganizationAccount#default_streamlit_notebook_warehouse}

---

##### `DisableUiDownloadButton`<sup>Optional</sup> <a name="DisableUiDownloadButton" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.disableUiDownloadButton"></a>

```csharp
public bool|IResolvable DisableUiDownloadButton { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Controls whether users in an account see a button to download data in Snowsight or the Classic Console, such as a table returned from running a query in a worksheet.

If the button to download is hidden in Snowsight or the Classic Console, users can still download or export data using [third-party software](https://docs.snowflake.com/en/user-guide/ecosystem). For more information, check [DISABLE_UI_DOWNLOAD_BUTTON docs](https://docs.snowflake.com/en/sql-reference/parameters#disable-ui-download-button).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#disable_ui_download_button | CurrentOrganizationAccount#disable_ui_download_button}

---

##### `DisableUserPrivilegeGrants`<sup>Optional</sup> <a name="DisableUserPrivilegeGrants" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.disableUserPrivilegeGrants"></a>

```csharp
public bool|IResolvable DisableUserPrivilegeGrants { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Controls whether users in an account can grant privileges directly to other users.

Disabling user privilege grants (that is, setting DISABLE_USER_PRIVILEGE_GRANTS to TRUE) does not affect existing grants to users. Existing grants to users continue to confer privileges to those users. For more information, see [GRANT <privileges> … TO USER](https://docs.snowflake.com/en/sql-reference/sql/grant-privilege-user). For more information, check [DISABLE_USER_PRIVILEGE_GRANTS docs](https://docs.snowflake.com/en/sql-reference/parameters#disable-user-privilege-grants).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#disable_user_privilege_grants | CurrentOrganizationAccount#disable_user_privilege_grants}

---

##### `DisallowedSpcsWorkloadTypes`<sup>Optional</sup> <a name="DisallowedSpcsWorkloadTypes" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.disallowedSpcsWorkloadTypes"></a>

```csharp
public string DisallowedSpcsWorkloadTypes { get; set; }
```

- *Type:* string

Used to specify the workload types that are disallowed in your account to deploy to Snowpark Container Services.

For more information, check [DISALLOWED_SPCS_WORKLOAD_TYPES docs](https://docs.snowflake.com/en/sql-reference/parameters#disallowed-spcs-workload-types).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#disallowed_spcs_workload_types | CurrentOrganizationAccount#disallowed_spcs_workload_types}

---

##### `EnableAutomaticSensitiveDataClassificationLog`<sup>Optional</sup> <a name="EnableAutomaticSensitiveDataClassificationLog" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableAutomaticSensitiveDataClassificationLog"></a>

```csharp
public bool|IResolvable EnableAutomaticSensitiveDataClassificationLog { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Controls whether events from [automatic sensitive data classification](https://docs.snowflake.com/en/user-guide/classify-auto) are logged in the user event table. For more information, check [ENABLE_AUTOMATIC_SENSITIVE_DATA_CLASSIFICATION_LOG docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-automatic-sensitive-data-classification-log).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_automatic_sensitive_data_classification_log | CurrentOrganizationAccount#enable_automatic_sensitive_data_classification_log}

---

##### `EnableBudgetEventLogging`<sup>Optional</sup> <a name="EnableBudgetEventLogging" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableBudgetEventLogging"></a>

```csharp
public bool|IResolvable EnableBudgetEventLogging { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Controls whether events from budgets are logged to the event table. For more information, check [ENABLE_BUDGET_EVENT_LOGGING docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-budget-event-logging).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_budget_event_logging | CurrentOrganizationAccount#enable_budget_event_logging}

---

##### `EnableCortexAnalyst`<sup>Optional</sup> <a name="EnableCortexAnalyst" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableCortexAnalyst"></a>

```csharp
public bool|IResolvable EnableCortexAnalyst { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Controls whether Cortex Analyst is enabled for the account. For more information, check [ENABLE_CORTEX_ANALYST docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-cortex-analyst).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_cortex_analyst | CurrentOrganizationAccount#enable_cortex_analyst}

---

##### `EnableDataCompaction`<sup>Optional</sup> <a name="EnableDataCompaction" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableDataCompaction"></a>

```csharp
public bool|IResolvable EnableDataCompaction { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether Snowflake should enable data compaction on Snowflake-managed Apache Iceberg™ tables. For more information, check [ENABLE_DATA_COMPACTION docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-data-compaction).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_data_compaction | CurrentOrganizationAccount#enable_data_compaction}

---

##### `EnableEgressCostOptimizer`<sup>Optional</sup> <a name="EnableEgressCostOptimizer" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableEgressCostOptimizer"></a>

```csharp
public bool|IResolvable EnableEgressCostOptimizer { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Enables or disables the Listing Cross-cloud auto-fulfillment Egress cost optimizer. For more information, check [ENABLE_EGRESS_COST_OPTIMIZER docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-egress-cost-optimizer).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_egress_cost_optimizer | CurrentOrganizationAccount#enable_egress_cost_optimizer}

---

##### `EnableGetDdlUseDataTypeAlias`<sup>Optional</sup> <a name="EnableGetDdlUseDataTypeAlias" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableGetDdlUseDataTypeAlias"></a>

```csharp
public bool|IResolvable EnableGetDdlUseDataTypeAlias { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether the output returned by the GET_DDL function contains data type synonyms specified in the original DDL statement.

Data type synonyms are also called data type aliases. For more information, check [ENABLE_GET_DDL_USE_DATA_TYPE_ALIAS docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-get-ddl-use-data-type-alias).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_get_ddl_use_data_type_alias | CurrentOrganizationAccount#enable_get_ddl_use_data_type_alias}

---

##### `EnableIcebergMergeOnRead`<sup>Optional</sup> <a name="EnableIcebergMergeOnRead" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableIcebergMergeOnRead"></a>

```csharp
public bool|IResolvable EnableIcebergMergeOnRead { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to enable merge-on-read behavior for Snowflake-managed Apache Iceberg™ tables. For more information, check [ENABLE_ICEBERG_MERGE_ON_READ docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-iceberg-merge-on-read).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_iceberg_merge_on_read | CurrentOrganizationAccount#enable_iceberg_merge_on_read}

---

##### `EnableIdentifierFirstLogin`<sup>Optional</sup> <a name="EnableIdentifierFirstLogin" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableIdentifierFirstLogin"></a>

```csharp
public bool|IResolvable EnableIdentifierFirstLogin { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Determines the login flow for users.

When enabled, Snowflake prompts users for their username or email address before presenting authentication methods. For details, see [Identifier-first login](https://docs.snowflake.com/en/user-guide/identifier-first-login). For more information, check [ENABLE_IDENTIFIER_FIRST_LOGIN docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-identifier-first-login).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_identifier_first_login | CurrentOrganizationAccount#enable_identifier_first_login}

---

##### `EnableInternalStagesPrivatelink`<sup>Optional</sup> <a name="EnableInternalStagesPrivatelink" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableInternalStagesPrivatelink"></a>

```csharp
public bool|IResolvable EnableInternalStagesPrivatelink { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether the [SYSTEM$GET_PRIVATELINK_CONFIG](https://docs.snowflake.com/en/sql-reference/functions/system_get_privatelink_config) function returns the private-internal-stages key in the query result. The corresponding value in the query result is used during the configuration process for private connectivity to internal stages. For more information, check [ENABLE_INTERNAL_STAGES_PRIVATELINK docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-internal-stages-privatelink).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_internal_stages_privatelink | CurrentOrganizationAccount#enable_internal_stages_privatelink}

---

##### `EnableNotebookCreationInPersonalDb`<sup>Optional</sup> <a name="EnableNotebookCreationInPersonalDb" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableNotebookCreationInPersonalDb"></a>

```csharp
public bool|IResolvable EnableNotebookCreationInPersonalDb { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Used to enable or disable private notebooks on a Snowflake account. For more information, check [ENABLE_NOTEBOOK_CREATION_IN_PERSONAL_DB docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-notebook-creation-in-personal-db).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_notebook_creation_in_personal_db | CurrentOrganizationAccount#enable_notebook_creation_in_personal_db}

---

##### `EnablePerAccountAppServicePrivatelinkUrl`<sup>Optional</sup> <a name="EnablePerAccountAppServicePrivatelinkUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enablePerAccountAppServicePrivatelinkUrl"></a>

```csharp
public bool|IResolvable EnablePerAccountAppServicePrivatelinkUrl { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether Snowflake generates a per-account private connectivity URL for the Snowflake App Service.

For more information, see [Snowflake documentation](https://docs.snowflake.com/en/sql-reference/parameters#enable-per-account-app-service-privatelink-url). For more information, check [ENABLE_PER_ACCOUNT_APP_SERVICE_PRIVATELINK_URL docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-per-account-app-service-privatelink-url).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_per_account_app_service_privatelink_url | CurrentOrganizationAccount#enable_per_account_app_service_privatelink_url}

---

##### `EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement`<sup>Optional</sup> <a name="EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableSpcsBlockStorageSnowflakeFullEncryptionEnforcement"></a>

```csharp
public bool|IResolvable EnableSpcsBlockStorageSnowflakeFullEncryptionEnforcement { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Used to enable enforcement of SNOWFLAKE_FULL encryption for Snowpark Container Services block-storage volumes and snapshots.

For more information, check [ENABLE_SPCS_BLOCK_STORAGE_SNOWFLAKE_FULL_ENCRYPTION_ENFORCEMENT docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-spcs-block-storage-snowflake-full-encryption-enforcement).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_spcs_block_storage_snowflake_full_encryption_enforcement | CurrentOrganizationAccount#enable_spcs_block_storage_snowflake_full_encryption_enforcement}

---

##### `EnableTagPropagationEventLogging`<sup>Optional</sup> <a name="EnableTagPropagationEventLogging" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableTagPropagationEventLogging"></a>

```csharp
public bool|IResolvable EnableTagPropagationEventLogging { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Controls whether Snowflake collects telemetry data for tag propagation. For more information, check [ENABLE_TAG_PROPAGATION_EVENT_LOGGING docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-tag-propagation-event-logging).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_tag_propagation_event_logging | CurrentOrganizationAccount#enable_tag_propagation_event_logging}

---

##### `EnableTriSecretAndRekeyOptOutForImageRepository`<sup>Optional</sup> <a name="EnableTriSecretAndRekeyOptOutForImageRepository" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableTriSecretAndRekeyOptOutForImageRepository"></a>

```csharp
public bool|IResolvable EnableTriSecretAndRekeyOptOutForImageRepository { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies choice for the [image repository](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/working-with-registry-repository.html#label-registry-and-repository-image-repository) to opt out of Tri-Secret Secure and [Periodic rekeying](https://docs.snowflake.com/en/user-guide/security-encryption-manage.html#label-periodic-rekeying). For more information, check [ENABLE_TRI_SECRET_AND_REKEY_OPT_OUT_FOR_IMAGE_REPOSITORY docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-tri-secret-and-rekey-opt-out-for-image-repository).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_tri_secret_and_rekey_opt_out_for_image_repository | CurrentOrganizationAccount#enable_tri_secret_and_rekey_opt_out_for_image_repository}

---

##### `EnableTriSecretAndRekeyOptOutForSpcsBlockStorage`<sup>Optional</sup> <a name="EnableTriSecretAndRekeyOptOutForSpcsBlockStorage" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableTriSecretAndRekeyOptOutForSpcsBlockStorage"></a>

```csharp
public bool|IResolvable EnableTriSecretAndRekeyOptOutForSpcsBlockStorage { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies the choice for the [Snowpark Container Services block storage volume](https://docs.snowflake.com/en/developer-guide/snowpark-container-services/block-storage-volume) to opt out of Tri-Secret Secure and [Periodic rekeying](https://docs.snowflake.com/en/user-guide/security-encryption-manage.html#label-periodic-rekeying). For more information, check [ENABLE_TRI_SECRET_AND_REKEY_OPT_OUT_FOR_SPCS_BLOCK_STORAGE docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-tri-secret-and-rekey-opt-out-for-spcs-block-storage).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_tri_secret_and_rekey_opt_out_for_spcs_block_storage | CurrentOrganizationAccount#enable_tri_secret_and_rekey_opt_out_for_spcs_block_storage}

---

##### `EnableUnhandledExceptionsReporting`<sup>Optional</sup> <a name="EnableUnhandledExceptionsReporting" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableUnhandledExceptionsReporting"></a>

```csharp
public bool|IResolvable EnableUnhandledExceptionsReporting { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether Snowflake may capture – in an event table – log messages or trace event data for unhandled exceptions in procedure or UDF handler code.

For more information, see [Capturing messages from unhandled exceptions](https://docs.snowflake.com/en/developer-guide/logging-tracing/unhandled-exception-messages). For more information, check [ENABLE_UNHANDLED_EXCEPTIONS_REPORTING docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-unhandled-exceptions-reporting).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_unhandled_exceptions_reporting | CurrentOrganizationAccount#enable_unhandled_exceptions_reporting}

---

##### `EnableUnloadPhysicalTypeOptimization`<sup>Optional</sup> <a name="EnableUnloadPhysicalTypeOptimization" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableUnloadPhysicalTypeOptimization"></a>

```csharp
public bool|IResolvable EnableUnloadPhysicalTypeOptimization { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to set the schema for unloaded Parquet files based on the logical column data types (i.e. the types in the unload SQL query or source table) or on the unloaded column values (i.e. the smallest data types and precision that support the values in the output columns of the unload SQL statement or source table). For more information, check [ENABLE_UNLOAD_PHYSICAL_TYPE_OPTIMIZATION docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-unload-physical-type-optimization).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_unload_physical_type_optimization | CurrentOrganizationAccount#enable_unload_physical_type_optimization}

---

##### `EnableUnredactedQuerySyntaxError`<sup>Optional</sup> <a name="EnableUnredactedQuerySyntaxError" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableUnredactedQuerySyntaxError"></a>

```csharp
public bool|IResolvable EnableUnredactedQuerySyntaxError { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Controls whether query text is redacted if a SQL query fails due to a syntax or parsing error.

If FALSE, the content of a failed query is redacted in the views, pages, and functions that provide a query history. Only users with a role that is granted or inherits the AUDIT privilege can set the ENABLE_UNREDACTED_QUERY_SYNTAX_ERROR parameter. When using the ALTER USER command to set the parameter to TRUE for a particular user, modify the user that you want to see the query text, not the user who executed the query (if those are different users). For more information, check [ENABLE_UNREDACTED_QUERY_SYNTAX_ERROR docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-unredacted-query-syntax-error).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_unredacted_query_syntax_error | CurrentOrganizationAccount#enable_unredacted_query_syntax_error}

---

##### `EnableUnredactedSecureObjectError`<sup>Optional</sup> <a name="EnableUnredactedSecureObjectError" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enableUnredactedSecureObjectError"></a>

```csharp
public bool|IResolvable EnableUnredactedSecureObjectError { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Controls whether error messages related to secure objects are redacted in metadata.

For more information, see [Secure objects: Redaction of information in error messages](https://docs.snowflake.com/en/release-notes/bcr-bundles/un-bundled/bcr-1858). Only users with a role that is granted or inherits the AUDIT privilege can set the ENABLE_UNREDACTED_SECURE_OBJECT_ERROR parameter. When using the ALTER USER command to set the parameter to TRUE for a particular user, modify the user that you want to see the redacted error messages in metadata, not the user who caused the error. For more information, check [ENABLE_UNREDACTED_SECURE_OBJECT_ERROR docs](https://docs.snowflake.com/en/sql-reference/parameters#enable-unredacted-secure-object-error).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enable_unredacted_secure_object_error | CurrentOrganizationAccount#enable_unredacted_secure_object_error}

---

##### `EnforceNetworkRulesForInternalStages`<sup>Optional</sup> <a name="EnforceNetworkRulesForInternalStages" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.enforceNetworkRulesForInternalStages"></a>

```csharp
public bool|IResolvable EnforceNetworkRulesForInternalStages { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether a network policy that uses network rules can restrict access to AWS internal stages.

This parameter has no effect on network policies that do not use network rules. This account-level parameter affects both account-level and user-level network policies. For details about using network policies and network rules to restrict access to AWS internal stages, including the use of this parameter, see [Protecting internal stages on AWS](https://docs.snowflake.com/en/user-guide/network-policies.html#label-network-policies-rules-stages). For more information, check [ENFORCE_NETWORK_RULES_FOR_INTERNAL_STAGES docs](https://docs.snowflake.com/en/sql-reference/parameters#enforce-network-rules-for-internal-stages).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#enforce_network_rules_for_internal_stages | CurrentOrganizationAccount#enforce_network_rules_for_internal_stages}

---

##### `ErrorOnNondeterministicMerge`<sup>Optional</sup> <a name="ErrorOnNondeterministicMerge" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.errorOnNondeterministicMerge"></a>

```csharp
public bool|IResolvable ErrorOnNondeterministicMerge { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to return an error when the [MERGE](https://docs.snowflake.com/en/sql-reference/sql/merge) command is used to update or delete a target row that joins multiple source rows and the system cannot determine the action to perform on the target row. For more information, check [ERROR_ON_NONDETERMINISTIC_MERGE docs](https://docs.snowflake.com/en/sql-reference/parameters#error-on-nondeterministic-merge).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#error_on_nondeterministic_merge | CurrentOrganizationAccount#error_on_nondeterministic_merge}

---

##### `ErrorOnNondeterministicUpdate`<sup>Optional</sup> <a name="ErrorOnNondeterministicUpdate" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.errorOnNondeterministicUpdate"></a>

```csharp
public bool|IResolvable ErrorOnNondeterministicUpdate { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to return an error when the [UPDATE](https://docs.snowflake.com/en/sql-reference/sql/update) command is used to update a target row that joins multiple source rows and the system cannot determine the action to perform on the target row. For more information, check [ERROR_ON_NONDETERMINISTIC_UPDATE docs](https://docs.snowflake.com/en/sql-reference/parameters#error-on-nondeterministic-update).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#error_on_nondeterministic_update | CurrentOrganizationAccount#error_on_nondeterministic_update}

---

##### `EventTable`<sup>Optional</sup> <a name="EventTable" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.eventTable"></a>

```csharp
public string EventTable { get; set; }
```

- *Type:* string

Specifies the name of the event table for logging messages from stored procedures and UDFs contained by the object with which the event table is associated.

Associating an event table with a database is available in [Enterprise Edition or higher](https://docs.snowflake.com/en/user-guide/intro-editions). For more information, check [EVENT_TABLE docs](https://docs.snowflake.com/en/sql-reference/parameters#event-table).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#event_table | CurrentOrganizationAccount#event_table}

---

##### `ExternalOauthAddPrivilegedRolesToBlockedList`<sup>Optional</sup> <a name="ExternalOauthAddPrivilegedRolesToBlockedList" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.externalOauthAddPrivilegedRolesToBlockedList"></a>

```csharp
public bool|IResolvable ExternalOauthAddPrivilegedRolesToBlockedList { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Determines whether the ACCOUNTADMIN, ORGADMIN, GLOBALORGADMIN, and SECURITYADMIN roles can be used as the primary role when creating a Snowflake session based on the access token from the External OAuth authorization server.

For more information, check [EXTERNAL_OAUTH_ADD_PRIVILEGED_ROLES_TO_BLOCKED_LIST docs](https://docs.snowflake.com/en/sql-reference/parameters#external-oauth-add-privileged-roles-to-blocked-list).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#external_oauth_add_privileged_roles_to_blocked_list | CurrentOrganizationAccount#external_oauth_add_privileged_roles_to_blocked_list}

---

##### `ExternalVolume`<sup>Optional</sup> <a name="ExternalVolume" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.externalVolume"></a>

```csharp
public string ExternalVolume { get; set; }
```

- *Type:* string

The parameter that specifies the default external volume to use for Iceberg tables. For more information, check [EXTERNAL_VOLUME docs](https://docs.snowflake.com/en/sql-reference/parameters#external-volume).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#external_volume | CurrentOrganizationAccount#external_volume}

---

##### `GeographyOutputFormat`<sup>Optional</sup> <a name="GeographyOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.geographyOutputFormat"></a>

```csharp
public string GeographyOutputFormat { get; set; }
```

- *Type:* string

Display format for [GEOGRAPHY values](https://docs.snowflake.com/en/sql-reference/data-types-geospatial.html#label-data-types-geography). Valid values are (case-insensitive): `GeoJSON` | `WKT` | `WKB` | `EWKT` | `EWKB`. For more information, check [GEOGRAPHY_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#geography-output-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#geography_output_format | CurrentOrganizationAccount#geography_output_format}

---

##### `GeometryOutputFormat`<sup>Optional</sup> <a name="GeometryOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.geometryOutputFormat"></a>

```csharp
public string GeometryOutputFormat { get; set; }
```

- *Type:* string

Display format for [GEOMETRY values](https://docs.snowflake.com/en/sql-reference/data-types-geospatial.html#label-data-types-geometry). Valid values are (case-insensitive): `GeoJSON` | `WKT` | `WKB` | `EWKT` | `EWKB`. For more information, check [GEOMETRY_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#geometry-output-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#geometry_output_format | CurrentOrganizationAccount#geometry_output_format}

---

##### `HybridTableLockTimeout`<sup>Optional</sup> <a name="HybridTableLockTimeout" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.hybridTableLockTimeout"></a>

```csharp
public double HybridTableLockTimeout { get; set; }
```

- *Type:* double

Number of seconds to wait while trying to acquire row-level locks on a hybrid table, before timing out and aborting the statement.

For more information, check [HYBRID_TABLE_LOCK_TIMEOUT docs](https://docs.snowflake.com/en/sql-reference/parameters#hybrid-table-lock-timeout).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#hybrid_table_lock_timeout | CurrentOrganizationAccount#hybrid_table_lock_timeout}

---

##### `IcebergVersionDefault`<sup>Optional</sup> <a name="IcebergVersionDefault" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.icebergVersionDefault"></a>

```csharp
public double IcebergVersionDefault { get; set; }
```

- *Type:* double

Specifies the Iceberg specification version to conform to when creating new Snowflake-managed Iceberg tables.

For more information, check [ICEBERG_VERSION_DEFAULT docs](https://docs.snowflake.com/en/sql-reference/parameters#iceberg-version-default).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#iceberg_version_default | CurrentOrganizationAccount#iceberg_version_default}

---

##### `Id`<sup>Optional</sup> <a name="Id" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.id"></a>

```csharp
public string Id { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#id | CurrentOrganizationAccount#id}.

Please be aware that the id field is automatically added to all resources in Terraform providers using a Terraform provider SDK version below 2.
If you experience problems setting this value it might not be settable. Please take a look at the provider documentation to ensure it should be settable.

---

##### `InitialReplicationSizeLimitInTb`<sup>Optional</sup> <a name="InitialReplicationSizeLimitInTb" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.initialReplicationSizeLimitInTb"></a>

```csharp
public string InitialReplicationSizeLimitInTb { get; set; }
```

- *Type:* string

Sets the maximum estimated size limit for the initial replication of a primary database to a secondary database (in TB).

Set this parameter on any account that stores a secondary database. This size limit helps prevent accounts from accidentally incurring large database replication charges. To remove the size limit, set the value to 0.0. It is required to pass numbers with scale of at least 1 (e.g. 20.5, 32.25, 33.333, etc.). For more information, check [INITIAL_REPLICATION_SIZE_LIMIT_IN_TB docs](https://docs.snowflake.com/en/sql-reference/parameters#initial-replication-size-limit-in-tb).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#initial_replication_size_limit_in_tb | CurrentOrganizationAccount#initial_replication_size_limit_in_tb}

---

##### `JdbcTreatDecimalAsInt`<sup>Optional</sup> <a name="JdbcTreatDecimalAsInt" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jdbcTreatDecimalAsInt"></a>

```csharp
public bool|IResolvable JdbcTreatDecimalAsInt { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies how JDBC processes columns that have a scale of zero (0). For more information, check [JDBC_TREAT_DECIMAL_AS_INT docs](https://docs.snowflake.com/en/sql-reference/parameters#jdbc-treat-decimal-as-int).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#jdbc_treat_decimal_as_int | CurrentOrganizationAccount#jdbc_treat_decimal_as_int}

---

##### `JdbcTreatTimestampNtzAsUtc`<sup>Optional</sup> <a name="JdbcTreatTimestampNtzAsUtc" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jdbcTreatTimestampNtzAsUtc"></a>

```csharp
public bool|IResolvable JdbcTreatTimestampNtzAsUtc { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies how JDBC processes TIMESTAMP_NTZ values ([more details](https://docs.snowflake.com/en/sql-reference/parameters#jdbc-treat-timestamp-ntz-as-utc)). For more information, check [JDBC_TREAT_TIMESTAMP_NTZ_AS_UTC docs](https://docs.snowflake.com/en/sql-reference/parameters#jdbc-treat-timestamp-ntz-as-utc).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#jdbc_treat_timestamp_ntz_as_utc | CurrentOrganizationAccount#jdbc_treat_timestamp_ntz_as_utc}

---

##### `JdbcUseSessionTimezone`<sup>Optional</sup> <a name="JdbcUseSessionTimezone" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jdbcUseSessionTimezone"></a>

```csharp
public bool|IResolvable JdbcUseSessionTimezone { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether the JDBC Driver uses the time zone of the JVM or the time zone of the session (specified by the [TIMEZONE](https://docs.snowflake.com/en/sql-reference/parameters#label-timezone) parameter) for the getDate(), getTime(), and getTimestamp() methods of the ResultSet class. For more information, check [JDBC_USE_SESSION_TIMEZONE docs](https://docs.snowflake.com/en/sql-reference/parameters#jdbc-use-session-timezone).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#jdbc_use_session_timezone | CurrentOrganizationAccount#jdbc_use_session_timezone}

---

##### `JsonIndent`<sup>Optional</sup> <a name="JsonIndent" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jsonIndent"></a>

```csharp
public double JsonIndent { get; set; }
```

- *Type:* double

Specifies the number of blank spaces to indent each new element in JSON output in the session.

Also specifies whether to insert newline characters after each element. For more information, check [JSON_INDENT docs](https://docs.snowflake.com/en/sql-reference/parameters#json-indent).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#json_indent | CurrentOrganizationAccount#json_indent}

---

##### `JsTreatIntegerAsBigint`<sup>Optional</sup> <a name="JsTreatIntegerAsBigint" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.jsTreatIntegerAsBigint"></a>

```csharp
public bool|IResolvable JsTreatIntegerAsBigint { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies how the Snowflake Node.js Driver processes numeric columns that have a scale of zero (0), for example INTEGER or NUMBER(p, 0). For more information, check [JS_TREAT_INTEGER_AS_BIGINT docs](https://docs.snowflake.com/en/sql-reference/parameters#js-treat-integer-as-bigint).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#js_treat_integer_as_bigint | CurrentOrganizationAccount#js_treat_integer_as_bigint}

---

##### `ListingAutoFulfillmentReplicationRefreshSchedule`<sup>Optional</sup> <a name="ListingAutoFulfillmentReplicationRefreshSchedule" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.listingAutoFulfillmentReplicationRefreshSchedule"></a>

```csharp
public string ListingAutoFulfillmentReplicationRefreshSchedule { get; set; }
```

- *Type:* string

Sets the time interval used to refresh the application package based data products to other regions.

For more information, check [LISTING_AUTO_FULFILLMENT_REPLICATION_REFRESH_SCHEDULE docs](https://docs.snowflake.com/en/sql-reference/parameters#listing-auto-fulfillment-replication-refresh-schedule).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#listing_auto_fulfillment_replication_refresh_schedule | CurrentOrganizationAccount#listing_auto_fulfillment_replication_refresh_schedule}

---

##### `LockTimeout`<sup>Optional</sup> <a name="LockTimeout" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.lockTimeout"></a>

```csharp
public double LockTimeout { get; set; }
```

- *Type:* double

Number of seconds to wait while trying to lock a resource, before timing out and aborting the statement.

For more information, check [LOCK_TIMEOUT docs](https://docs.snowflake.com/en/sql-reference/parameters#lock-timeout).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#lock_timeout | CurrentOrganizationAccount#lock_timeout}

---

##### `LogEventLevel`<sup>Optional</sup> <a name="LogEventLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.logEventLevel"></a>

```csharp
public string LogEventLevel { get; set; }
```

- *Type:* string

Specifies the severity level of log events (rows with record type EVENT) that should be ingested and made available in the active event table.

Log events at the specified level (and at more severe levels) are ingested. Valid values are (case-insensitive): `TRACE` | `DEBUG` | `INFO` | `WARN` | `ERROR` | `FATAL` | `OFF`. For more information, check [LOG_EVENT_LEVEL docs](https://docs.snowflake.com/en/sql-reference/parameters#log-event-level).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#log_event_level | CurrentOrganizationAccount#log_event_level}

---

##### `LogLevel`<sup>Optional</sup> <a name="LogLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.logLevel"></a>

```csharp
public string LogLevel { get; set; }
```

- *Type:* string

Specifies the severity level of messages that should be ingested and made available in the active event table.

Messages at the specified level (and at more severe levels) are ingested. Valid values are (case-insensitive): `TRACE` | `DEBUG` | `INFO` | `WARN` | `ERROR` | `FATAL` | `OFF`. For more information, check [LOG_LEVEL docs](https://docs.snowflake.com/en/sql-reference/parameters#log-level).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#log_level | CurrentOrganizationAccount#log_level}

---

##### `MaxConcurrencyLevel`<sup>Optional</sup> <a name="MaxConcurrencyLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.maxConcurrencyLevel"></a>

```csharp
public double MaxConcurrencyLevel { get; set; }
```

- *Type:* double

Specifies the concurrency level for SQL statements (that is, queries and DML) executed by a warehouse.

For more information, check [MAX_CONCURRENCY_LEVEL docs](https://docs.snowflake.com/en/sql-reference/parameters#max-concurrency-level).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#max_concurrency_level | CurrentOrganizationAccount#max_concurrency_level}

---

##### `MaxDataExtensionTimeInDays`<sup>Optional</sup> <a name="MaxDataExtensionTimeInDays" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.maxDataExtensionTimeInDays"></a>

```csharp
public double MaxDataExtensionTimeInDays { get; set; }
```

- *Type:* double

Object parameter that specifies the maximum number of days for which Snowflake can extend the data retention period for tables in the database to prevent streams on the tables from becoming stale.

For more information, check [MAX_DATA_EXTENSION_TIME_IN_DAYS docs](https://docs.snowflake.com/en/sql-reference/parameters#max-data-extension-time-in-days).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#max_data_extension_time_in_days | CurrentOrganizationAccount#max_data_extension_time_in_days}

---

##### `MetricLevel`<sup>Optional</sup> <a name="MetricLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.metricLevel"></a>

```csharp
public string MetricLevel { get; set; }
```

- *Type:* string

Controls how metrics data is ingested into the event table.

For more information about metric levels, see [Setting levels for logging, metrics, and tracing](https://docs.snowflake.com/en/developer-guide/logging-tracing/telemetry-levels). Valid values are (case-insensitive): `ALL` | `NONE`. For more information, check [METRIC_LEVEL docs](https://docs.snowflake.com/en/sql-reference/parameters#metric-level).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#metric_level | CurrentOrganizationAccount#metric_level}

---

##### `MinDataRetentionTimeInDays`<sup>Optional</sup> <a name="MinDataRetentionTimeInDays" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.minDataRetentionTimeInDays"></a>

```csharp
public double MinDataRetentionTimeInDays { get; set; }
```

- *Type:* double

Minimum number of days for which Snowflake retains historical data for performing Time Travel actions (SELECT, CLONE, UNDROP) on an object.

If a minimum number of days for data retention is set on an account, the data retention period for an object is determined by MAX([DATA_RETENTION_TIME_IN_DAYS](https://docs.snowflake.com/en/sql-reference/parameters#label-data-retention-time-in-days), MIN_DATA_RETENTION_TIME_IN_DAYS). For more information, check [MIN_DATA_RETENTION_TIME_IN_DAYS docs](https://docs.snowflake.com/en/sql-reference/parameters#min-data-retention-time-in-days).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#min_data_retention_time_in_days | CurrentOrganizationAccount#min_data_retention_time_in_days}

---

##### `MultiStatementCount`<sup>Optional</sup> <a name="MultiStatementCount" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.multiStatementCount"></a>

```csharp
public double MultiStatementCount { get; set; }
```

- *Type:* double

Number of statements to execute when using the multi-statement capability. For more information, check [MULTI_STATEMENT_COUNT docs](https://docs.snowflake.com/en/sql-reference/parameters#multi-statement-count).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#multi_statement_count | CurrentOrganizationAccount#multi_statement_count}

---

##### `NetworkPolicy`<sup>Optional</sup> <a name="NetworkPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.networkPolicy"></a>

```csharp
public string NetworkPolicy { get; set; }
```

- *Type:* string

Specifies the network policy to enforce for your account.

Network policies enable restricting access to your account based on users’ IP address. For more details, see [Controlling network traffic with network policies](https://docs.snowflake.com/en/user-guide/network-policies). For more information, check [NETWORK_POLICY docs](https://docs.snowflake.com/en/sql-reference/parameters#network-policy).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#network_policy | CurrentOrganizationAccount#network_policy}

---

##### `NoorderSequenceAsDefault`<sup>Optional</sup> <a name="NoorderSequenceAsDefault" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.noorderSequenceAsDefault"></a>

```csharp
public bool|IResolvable NoorderSequenceAsDefault { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether the ORDER or NOORDER property is set by default when you create a new sequence or add a new table column.

The ORDER and NOORDER properties determine whether or not the values are generated for the sequence or auto-incremented column in [increasing or decreasing order](https://docs.snowflake.com/en/user-guide/querying-sequences.html#label-querying-sequences-increasing-values). For more information, check [NOORDER_SEQUENCE_AS_DEFAULT docs](https://docs.snowflake.com/en/sql-reference/parameters#noorder-sequence-as-default).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#noorder_sequence_as_default | CurrentOrganizationAccount#noorder_sequence_as_default}

---

##### `OauthAddPrivilegedRolesToBlockedList`<sup>Optional</sup> <a name="OauthAddPrivilegedRolesToBlockedList" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.oauthAddPrivilegedRolesToBlockedList"></a>

```csharp
public bool|IResolvable OauthAddPrivilegedRolesToBlockedList { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Determines whether the ACCOUNTADMIN, ORGADMIN, GLOBALORGADMIN, and SECURITYADMIN roles can be used as the primary role when creating a Snowflake session based on the access token from Snowflake’s authorization server.

For more information, check [OAUTH_ADD_PRIVILEGED_ROLES_TO_BLOCKED_LIST docs](https://docs.snowflake.com/en/sql-reference/parameters#oauth-add-privileged-roles-to-blocked-list).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#oauth_add_privileged_roles_to_blocked_list | CurrentOrganizationAccount#oauth_add_privileged_roles_to_blocked_list}

---

##### `OdbcTreatDecimalAsInt`<sup>Optional</sup> <a name="OdbcTreatDecimalAsInt" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.odbcTreatDecimalAsInt"></a>

```csharp
public bool|IResolvable OdbcTreatDecimalAsInt { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies how ODBC processes columns that have a scale of zero (0). For more information, check [ODBC_TREAT_DECIMAL_AS_INT docs](https://docs.snowflake.com/en/sql-reference/parameters#odbc-treat-decimal-as-int).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#odbc_treat_decimal_as_int | CurrentOrganizationAccount#odbc_treat_decimal_as_int}

---

##### `PasswordPolicy`<sup>Optional</sup> <a name="PasswordPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.passwordPolicy"></a>

```csharp
public string PasswordPolicy { get; set; }
```

- *Type:* string

Specifies [password policy](https://docs.snowflake.com/en/user-guide/password-authentication#label-using-password-policies) for the current account. For more information about this resource, see [docs](./password_policy).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#password_policy | CurrentOrganizationAccount#password_policy}

---

##### `PeriodicDataRekeying`<sup>Optional</sup> <a name="PeriodicDataRekeying" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.periodicDataRekeying"></a>

```csharp
public bool|IResolvable PeriodicDataRekeying { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

It enables/disables re-encryption of table data with new keys on a yearly basis to provide additional levels of data protection ([more details](https://docs.snowflake.com/en/sql-reference/parameters#periodic-data-rekeying)). For more information, check [PERIODIC_DATA_REKEYING docs](https://docs.snowflake.com/en/sql-reference/parameters#periodic-data-rekeying).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#periodic_data_rekeying | CurrentOrganizationAccount#periodic_data_rekeying}

---

##### `PipeExecutionPaused`<sup>Optional</sup> <a name="PipeExecutionPaused" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.pipeExecutionPaused"></a>

```csharp
public bool|IResolvable PipeExecutionPaused { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to pause a running pipe, primarily in preparation for transferring ownership of the pipe to a different role.

For more information, check [PIPE_EXECUTION_PAUSED docs](https://docs.snowflake.com/en/sql-reference/parameters#pipe-execution-paused).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#pipe_execution_paused | CurrentOrganizationAccount#pipe_execution_paused}

---

##### `PreventUnloadToInlineUrl`<sup>Optional</sup> <a name="PreventUnloadToInlineUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.preventUnloadToInlineUrl"></a>

```csharp
public bool|IResolvable PreventUnloadToInlineUrl { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to prevent ad hoc data unload operations to external cloud storage locations (that is, [COPY INTO location](https://docs.snowflake.com/en/sql-reference/sql/copy-into-location) statements that specify the cloud storage URL and access settings directly in the statement). For an example, see [Unloading data from a table directly to files in an external location](https://docs.snowflake.com/en/sql-reference/sql/copy-into-location.html#label-copy-into-location-ad-hoc). For more information, check [PREVENT_UNLOAD_TO_INLINE_URL docs](https://docs.snowflake.com/en/sql-reference/parameters#prevent-unload-to-inline-url).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#prevent_unload_to_inline_url | CurrentOrganizationAccount#prevent_unload_to_inline_url}

---

##### `PreventUnloadToInternalStages`<sup>Optional</sup> <a name="PreventUnloadToInternalStages" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.preventUnloadToInternalStages"></a>

```csharp
public bool|IResolvable PreventUnloadToInternalStages { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to prevent data unload operations to internal (Snowflake) stages using [COPY INTO location](https://docs.snowflake.com/en/sql-reference/sql/copy-into-location) statements. For more information, check [PREVENT_UNLOAD_TO_INTERNAL_STAGES docs](https://docs.snowflake.com/en/sql-reference/parameters#prevent-unload-to-internal-stages).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#prevent_unload_to_internal_stages | CurrentOrganizationAccount#prevent_unload_to_internal_stages}

---

##### `PythonProfilerModules`<sup>Optional</sup> <a name="PythonProfilerModules" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.pythonProfilerModules"></a>

```csharp
public string PythonProfilerModules { get; set; }
```

- *Type:* string

Specifies the list of Python modules to include in a report when [profiling Python handler code](https://docs.snowflake.com/en/developer-guide/stored-procedure/python/procedure-python-profiler). For more information, check [PYTHON_PROFILER_MODULES docs](https://docs.snowflake.com/en/sql-reference/parameters#python-profiler-modules).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#python_profiler_modules | CurrentOrganizationAccount#python_profiler_modules}

---

##### `PythonProfilerTargetStage`<sup>Optional</sup> <a name="PythonProfilerTargetStage" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.pythonProfilerTargetStage"></a>

```csharp
public string PythonProfilerTargetStage { get; set; }
```

- *Type:* string

Specifies the fully-qualified name of the stage in which to save a report when [profiling Python handler code](https://docs.snowflake.com/en/developer-guide/stored-procedure/python/procedure-python-profiler). For more information, check [PYTHON_PROFILER_TARGET_STAGE docs](https://docs.snowflake.com/en/sql-reference/parameters#python-profiler-target-stage).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#python_profiler_target_stage | CurrentOrganizationAccount#python_profiler_target_stage}

---

##### `QueryTag`<sup>Optional</sup> <a name="QueryTag" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.queryTag"></a>

```csharp
public string QueryTag { get; set; }
```

- *Type:* string

Optional string that can be used to tag queries and other SQL statements executed within a session.

The tags are displayed in the output of the [QUERY_HISTORY, QUERY_HISTORY_BY_*](https://docs.snowflake.com/en/sql-reference/functions/query_history) functions. For more information, check [QUERY_TAG docs](https://docs.snowflake.com/en/sql-reference/parameters#query-tag).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#query_tag | CurrentOrganizationAccount#query_tag}

---

##### `QuotedIdentifiersIgnoreCase`<sup>Optional</sup> <a name="QuotedIdentifiersIgnoreCase" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.quotedIdentifiersIgnoreCase"></a>

```csharp
public bool|IResolvable QuotedIdentifiersIgnoreCase { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

If true, the case of quoted identifiers is ignored. For more information, check [QUOTED_IDENTIFIERS_IGNORE_CASE docs](https://docs.snowflake.com/en/sql-reference/parameters#quoted-identifiers-ignore-case).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#quoted_identifiers_ignore_case | CurrentOrganizationAccount#quoted_identifiers_ignore_case}

---

##### `ReadConsistencyMode`<sup>Optional</sup> <a name="ReadConsistencyMode" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.readConsistencyMode"></a>

```csharp
public string ReadConsistencyMode { get; set; }
```

- *Type:* string

Defines the level of consistency guarantees that are required for sessions with near-concurrent changes.

For more information, check [READ_CONSISTENCY_MODE docs](https://docs.snowflake.com/en/sql-reference/parameters#read-consistency-mode).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#read_consistency_mode | CurrentOrganizationAccount#read_consistency_mode}

---

##### `ReplaceInvalidCharacters`<sup>Optional</sup> <a name="ReplaceInvalidCharacters" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.replaceInvalidCharacters"></a>

```csharp
public bool|IResolvable ReplaceInvalidCharacters { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to replace invalid UTF-8 characters with the Unicode replacement character in query results for an Iceberg table.

You can only set this parameter for tables that use an external Iceberg catalog. For more information, check [REPLACE_INVALID_CHARACTERS docs](https://docs.snowflake.com/en/sql-reference/parameters#replace-invalid-characters).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#replace_invalid_characters | CurrentOrganizationAccount#replace_invalid_characters}

---

##### `RequireStorageIntegrationForStageCreation`<sup>Optional</sup> <a name="RequireStorageIntegrationForStageCreation" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.requireStorageIntegrationForStageCreation"></a>

```csharp
public bool|IResolvable RequireStorageIntegrationForStageCreation { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to require a storage integration object as cloud credentials when creating a named external stage (using [CREATE STAGE](https://docs.snowflake.com/en/sql-reference/sql/create-stage)) to access a private cloud storage location. For more information, check [REQUIRE_STORAGE_INTEGRATION_FOR_STAGE_CREATION docs](https://docs.snowflake.com/en/sql-reference/parameters#require-storage-integration-for-stage-creation).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#require_storage_integration_for_stage_creation | CurrentOrganizationAccount#require_storage_integration_for_stage_creation}

---

##### `RequireStorageIntegrationForStageOperation`<sup>Optional</sup> <a name="RequireStorageIntegrationForStageOperation" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.requireStorageIntegrationForStageOperation"></a>

```csharp
public bool|IResolvable RequireStorageIntegrationForStageOperation { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to require using a named external stage that references a storage integration object as cloud credentials when loading data from or unloading data to a private cloud storage location.

For more information, check [REQUIRE_STORAGE_INTEGRATION_FOR_STAGE_OPERATION docs](https://docs.snowflake.com/en/sql-reference/parameters#require-storage-integration-for-stage-operation).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#require_storage_integration_for_stage_operation | CurrentOrganizationAccount#require_storage_integration_for_stage_operation}

---

##### `ResourceMonitor`<sup>Optional</sup> <a name="ResourceMonitor" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.resourceMonitor"></a>

```csharp
public string ResourceMonitor { get; set; }
```

- *Type:* string

Parameter that specifies the name of the resource monitor used to control all virtual warehouses created in the account.

External changes for this field won't be detected. In case you want to apply external changes, you can re-create the resource manually using "terraform taint".

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#resource_monitor | CurrentOrganizationAccount#resource_monitor}

---

##### `RowsPerResultset`<sup>Optional</sup> <a name="RowsPerResultset" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.rowsPerResultset"></a>

```csharp
public double RowsPerResultset { get; set; }
```

- *Type:* double

Specifies the maximum number of rows returned in a result set.

A value of 0 specifies no maximum. For more information, check [ROWS_PER_RESULTSET docs](https://docs.snowflake.com/en/sql-reference/parameters#rows-per-resultset).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#rows_per_resultset | CurrentOrganizationAccount#rows_per_resultset}

---

##### `RowTimestampDefault`<sup>Optional</sup> <a name="RowTimestampDefault" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.rowTimestampDefault"></a>

```csharp
public bool|IResolvable RowTimestampDefault { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Use this parameter to set row timestamps by default for new tables in a container.

For more information, check [ROW_TIMESTAMP_DEFAULT docs](https://docs.snowflake.com/en/sql-reference/parameters#row-timestamp-default).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#row_timestamp_default | CurrentOrganizationAccount#row_timestamp_default}

---

##### `S3StageVpceDnsName`<sup>Optional</sup> <a name="S3StageVpceDnsName" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.s3StageVpceDnsName"></a>

```csharp
public string S3StageVpceDnsName { get; set; }
```

- *Type:* string

Specifies the DNS name of an Amazon S3 interface endpoint.

Requests sent to the internal stage of an account via [AWS PrivateLink for Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/privatelink-interface-endpoints.html) use this endpoint to connect. For more information, see [Accessing Internal stages with dedicated interface endpoints](https://docs.snowflake.com/en/user-guide/private-internal-stages-aws.html#label-aws-privatelink-internal-stage-network-isolation). For more information, check [S3_STAGE_VPCE_DNS_NAME docs](https://docs.snowflake.com/en/sql-reference/parameters#s3-stage-vpce-dns-name).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#s3_stage_vpce_dns_name | CurrentOrganizationAccount#s3_stage_vpce_dns_name}

---

##### `SearchPath`<sup>Optional</sup> <a name="SearchPath" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.searchPath"></a>

```csharp
public string SearchPath { get; set; }
```

- *Type:* string

Specifies the path to search to resolve unqualified object names in queries.

For more information, see [Name resolution in queries](https://docs.snowflake.com/en/sql-reference/name-resolution.html#label-object-name-resolution-search-path). Comma-separated list of identifiers. An identifier can be a fully or partially qualified schema name. For more information, check [SEARCH_PATH docs](https://docs.snowflake.com/en/sql-reference/parameters#search-path).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#search_path | CurrentOrganizationAccount#search_path}

---

##### `ServerlessTaskMaxStatementSize`<sup>Optional</sup> <a name="ServerlessTaskMaxStatementSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.serverlessTaskMaxStatementSize"></a>

```csharp
public string ServerlessTaskMaxStatementSize { get; set; }
```

- *Type:* string

Specifies the maximum allowed warehouse size for [Serverless tasks](https://docs.snowflake.com/en/user-guide/tasks-intro.html#label-tasks-compute-resources-serverless). Valid values are (case-insensitive): `XSMALL` | `SMALL` | `MEDIUM` | `LARGE` | `XLARGE` | `XXLARGE` | `XXXLARGE` | `X4LARGE` | `X5LARGE` | `X6LARGE`. For more information, check [SERVERLESS_TASK_MAX_STATEMENT_SIZE docs](https://docs.snowflake.com/en/sql-reference/parameters#serverless-task-max-statement-size).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#serverless_task_max_statement_size | CurrentOrganizationAccount#serverless_task_max_statement_size}

---

##### `ServerlessTaskMinStatementSize`<sup>Optional</sup> <a name="ServerlessTaskMinStatementSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.serverlessTaskMinStatementSize"></a>

```csharp
public string ServerlessTaskMinStatementSize { get; set; }
```

- *Type:* string

Specifies the minimum allowed warehouse size for [Serverless tasks](https://docs.snowflake.com/en/user-guide/tasks-intro.html#label-tasks-compute-resources-serverless). Valid values are (case-insensitive): `XSMALL` | `SMALL` | `MEDIUM` | `LARGE` | `XLARGE` | `XXLARGE` | `XXXLARGE` | `X4LARGE` | `X5LARGE` | `X6LARGE`. For more information, check [SERVERLESS_TASK_MIN_STATEMENT_SIZE docs](https://docs.snowflake.com/en/sql-reference/parameters#serverless-task-min-statement-size).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#serverless_task_min_statement_size | CurrentOrganizationAccount#serverless_task_min_statement_size}

---

##### `ServiceCallerTokenValiditySecs`<sup>Optional</sup> <a name="ServiceCallerTokenValiditySecs" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.serviceCallerTokenValiditySecs"></a>

```csharp
public double ServiceCallerTokenValiditySecs { get; set; }
```

- *Type:* double

Controls how long a caller's rights login token is valid for Snowpark Container Services.

For more information, check [SERVICE_CALLER_TOKEN_VALIDITY_SECS docs](https://docs.snowflake.com/en/sql-reference/parameters#service-caller-token-validity-secs).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#service_caller_token_validity_secs | CurrentOrganizationAccount#service_caller_token_validity_secs}

---

##### `SessionPolicy`<sup>Optional</sup> <a name="SessionPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.sessionPolicy"></a>

```csharp
public string SessionPolicy { get; set; }
```

- *Type:* string

Specifies [session policy](https://docs.snowflake.com/en/user-guide/session-policies-using) for the current account.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#session_policy | CurrentOrganizationAccount#session_policy}

---

##### `SimulatedDataSharingConsumer`<sup>Optional</sup> <a name="SimulatedDataSharingConsumer" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.simulatedDataSharingConsumer"></a>

```csharp
public string SimulatedDataSharingConsumer { get; set; }
```

- *Type:* string

Specifies the name of a consumer account to simulate for testing/validating shared data, particularly shared secure views.

When this parameter is set in a session, shared views return rows as if executed in the specified consumer account rather than the provider account. For more information, check [SIMULATED_DATA_SHARING_CONSUMER docs](https://docs.snowflake.com/en/sql-reference/parameters#simulated-data-sharing-consumer).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#simulated_data_sharing_consumer | CurrentOrganizationAccount#simulated_data_sharing_consumer}

---

##### `SqlTraceQueryText`<sup>Optional</sup> <a name="SqlTraceQueryText" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.sqlTraceQueryText"></a>

```csharp
public string SqlTraceQueryText { get; set; }
```

- *Type:* string

Used to specify whether to capture the SQL text of a traced SQL statement.

For more information, check [SQL_TRACE_QUERY_TEXT docs](https://docs.snowflake.com/en/sql-reference/parameters#sql-trace-query-text).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#sql_trace_query_text | CurrentOrganizationAccount#sql_trace_query_text}

---

##### `SsoLoginPage`<sup>Optional</sup> <a name="SsoLoginPage" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.ssoLoginPage"></a>

```csharp
public bool|IResolvable SsoLoginPage { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

This deprecated parameter disables preview mode for testing SSO (after enabling federated authentication) before rolling it out to users.

For more information, check [SSO_LOGIN_PAGE docs](https://docs.snowflake.com/en/sql-reference/parameters#sso-login-page).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#sso_login_page | CurrentOrganizationAccount#sso_login_page}

---

##### `StatementQueuedTimeoutInSeconds`<sup>Optional</sup> <a name="StatementQueuedTimeoutInSeconds" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.statementQueuedTimeoutInSeconds"></a>

```csharp
public double StatementQueuedTimeoutInSeconds { get; set; }
```

- *Type:* double

Amount of time, in seconds, a SQL statement (query, DDL, DML, etc.) remains queued for a warehouse before it is canceled by the system. This parameter can be used in conjunction with the [MAX_CONCURRENCY_LEVEL](https://docs.snowflake.com/en/sql-reference/parameters#label-max-concurrency-level) parameter to ensure a warehouse is never backlogged. For more information, check [STATEMENT_QUEUED_TIMEOUT_IN_SECONDS docs](https://docs.snowflake.com/en/sql-reference/parameters#statement-queued-timeout-in-seconds).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#statement_queued_timeout_in_seconds | CurrentOrganizationAccount#statement_queued_timeout_in_seconds}

---

##### `StatementTimeoutInSeconds`<sup>Optional</sup> <a name="StatementTimeoutInSeconds" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.statementTimeoutInSeconds"></a>

```csharp
public double StatementTimeoutInSeconds { get; set; }
```

- *Type:* double

Amount of time, in seconds, after which a running SQL statement (query, DDL, DML, etc.) is canceled by the system. For more information, check [STATEMENT_TIMEOUT_IN_SECONDS docs](https://docs.snowflake.com/en/sql-reference/parameters#statement-timeout-in-seconds).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#statement_timeout_in_seconds | CurrentOrganizationAccount#statement_timeout_in_seconds}

---

##### `StorageSerializationPolicy`<sup>Optional</sup> <a name="StorageSerializationPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.storageSerializationPolicy"></a>

```csharp
public string StorageSerializationPolicy { get; set; }
```

- *Type:* string

The storage serialization policy for Iceberg tables that use Snowflake as the catalog.

COMPATIBLE: Snowflake performs encoding and compression of data files that ensures interoperability with third-party compute engines. OPTIMIZED: Snowflake performs encoding and compression of data files that ensures the best table performance within Snowflake. Valid values are (case-insensitive): `COMPATIBLE` | `OPTIMIZED`. For more information, check [STORAGE_SERIALIZATION_POLICY docs](https://docs.snowflake.com/en/sql-reference/parameters#storage-serialization-policy).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#storage_serialization_policy | CurrentOrganizationAccount#storage_serialization_policy}

---

##### `StrictJsonOutput`<sup>Optional</sup> <a name="StrictJsonOutput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.strictJsonOutput"></a>

```csharp
public bool|IResolvable StrictJsonOutput { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

This parameter specifies whether JSON output in a session is compatible with the general standard (as described by [http://json.org](http://json.org)). By design, Snowflake allows JSON input that contains non-standard values; however, these non-standard values might result in Snowflake outputting JSON that is incompatible with other platforms and languages. This parameter, when enabled, ensures that Snowflake outputs valid/compatible JSON. For more information, check [STRICT_JSON_OUTPUT docs](https://docs.snowflake.com/en/sql-reference/parameters#strict-json-output).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#strict_json_output | CurrentOrganizationAccount#strict_json_output}

---

##### `SuspendTaskAfterNumFailures`<sup>Optional</sup> <a name="SuspendTaskAfterNumFailures" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.suspendTaskAfterNumFailures"></a>

```csharp
public double SuspendTaskAfterNumFailures { get; set; }
```

- *Type:* double

How many times a task must fail in a row before it is automatically suspended.

0 disables auto-suspending. For more information, check [SUSPEND_TASK_AFTER_NUM_FAILURES docs](https://docs.snowflake.com/en/sql-reference/parameters#suspend-task-after-num-failures).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#suspend_task_after_num_failures | CurrentOrganizationAccount#suspend_task_after_num_failures}

---

##### `TaskAutoRetryAttempts`<sup>Optional</sup> <a name="TaskAutoRetryAttempts" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.taskAutoRetryAttempts"></a>

```csharp
public double TaskAutoRetryAttempts { get; set; }
```

- *Type:* double

Maximum automatic retries allowed for a user task. For more information, check [TASK_AUTO_RETRY_ATTEMPTS docs](https://docs.snowflake.com/en/sql-reference/parameters#task-auto-retry-attempts).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#task_auto_retry_attempts | CurrentOrganizationAccount#task_auto_retry_attempts}

---

##### `TimeInputFormat`<sup>Optional</sup> <a name="TimeInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timeInputFormat"></a>

```csharp
public string TimeInputFormat { get; set; }
```

- *Type:* string

Specifies the input format for the TIME data type.

For more information, see [Date and time input and output formats](https://docs.snowflake.com/en/sql-reference/date-time-input-output). Any valid, supported time format or AUTO (AUTO specifies that Snowflake attempts to automatically detect the format of times stored in the system during the session). For more information, check [TIME_INPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#time-input-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#time_input_format | CurrentOrganizationAccount#time_input_format}

---

##### `TimeOutputFormat`<sup>Optional</sup> <a name="TimeOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timeOutputFormat"></a>

```csharp
public string TimeOutputFormat { get; set; }
```

- *Type:* string

Specifies the display format for the TIME data type.

For more information, see [Date and time input and output formats](https://docs.snowflake.com/en/sql-reference/date-time-input-output). For more information, check [TIME_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#time-output-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#time_output_format | CurrentOrganizationAccount#time_output_format}

---

##### `Timeouts`<sup>Optional</sup> <a name="Timeouts" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timeouts"></a>

```csharp
public CurrentOrganizationAccountTimeouts Timeouts { get; set; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts">CurrentOrganizationAccountTimeouts</a>

timeouts block.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#timeouts | CurrentOrganizationAccount#timeouts}

---

##### `TimestampDayIsAlways24H`<sup>Optional</sup> <a name="TimestampDayIsAlways24H" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampDayIsAlways24H"></a>

```csharp
public bool|IResolvable TimestampDayIsAlways24H { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether the [DATEADD](https://docs.snowflake.com/en/sql-reference/functions/dateadd) function (and its aliases) always consider a day to be exactly 24 hours for expressions that span multiple days. For more information, check [TIMESTAMP_DAY_IS_ALWAYS_24H docs](https://docs.snowflake.com/en/sql-reference/parameters#timestamp-day-is-always-24h).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#timestamp_day_is_always_24h | CurrentOrganizationAccount#timestamp_day_is_always_24h}

---

##### `TimestampInputFormat`<sup>Optional</sup> <a name="TimestampInputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampInputFormat"></a>

```csharp
public string TimestampInputFormat { get; set; }
```

- *Type:* string

Specifies the input format for the TIMESTAMP data type alias.

For more information, see [Date and time input and output formats](https://docs.snowflake.com/en/sql-reference/date-time-input-output). Any valid, supported timestamp format or AUTO (AUTO specifies that Snowflake attempts to automatically detect the format of timestamps stored in the system during the session). For more information, check [TIMESTAMP_INPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#timestamp-input-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#timestamp_input_format | CurrentOrganizationAccount#timestamp_input_format}

---

##### `TimestampLtzOutputFormat`<sup>Optional</sup> <a name="TimestampLtzOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampLtzOutputFormat"></a>

```csharp
public string TimestampLtzOutputFormat { get; set; }
```

- *Type:* string

Specifies the display format for the TIMESTAMP_LTZ data type.

If no format is specified, defaults to [TIMESTAMP_OUTPUT_FORMAT](https://docs.snowflake.com/en/sql-reference/parameters#label-timestamp-output-format). For more information, see [Date and time input and output formats](https://docs.snowflake.com/en/sql-reference/date-time-input-output). For more information, check [TIMESTAMP_LTZ_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#timestamp-ltz-output-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#timestamp_ltz_output_format | CurrentOrganizationAccount#timestamp_ltz_output_format}

---

##### `TimestampNtzOutputFormat`<sup>Optional</sup> <a name="TimestampNtzOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampNtzOutputFormat"></a>

```csharp
public string TimestampNtzOutputFormat { get; set; }
```

- *Type:* string

Specifies the display format for the TIMESTAMP_NTZ data type. For more information, check [TIMESTAMP_NTZ_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#timestamp-ntz-output-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#timestamp_ntz_output_format | CurrentOrganizationAccount#timestamp_ntz_output_format}

---

##### `TimestampOutputFormat`<sup>Optional</sup> <a name="TimestampOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampOutputFormat"></a>

```csharp
public string TimestampOutputFormat { get; set; }
```

- *Type:* string

Specifies the display format for the TIMESTAMP data type alias.

For more information, see [Date and time input and output formats](https://docs.snowflake.com/en/sql-reference/date-time-input-output). For more information, check [TIMESTAMP_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#timestamp-output-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#timestamp_output_format | CurrentOrganizationAccount#timestamp_output_format}

---

##### `TimestampTypeMapping`<sup>Optional</sup> <a name="TimestampTypeMapping" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampTypeMapping"></a>

```csharp
public string TimestampTypeMapping { get; set; }
```

- *Type:* string

Specifies the TIMESTAMP_* variation that the TIMESTAMP data type alias maps to.

Valid values are (case-insensitive): `TIMESTAMP_LTZ` | `TIMESTAMP_NTZ` | `TIMESTAMP_TZ`. For more information, check [TIMESTAMP_TYPE_MAPPING docs](https://docs.snowflake.com/en/sql-reference/parameters#timestamp-type-mapping).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#timestamp_type_mapping | CurrentOrganizationAccount#timestamp_type_mapping}

---

##### `TimestampTzOutputFormat`<sup>Optional</sup> <a name="TimestampTzOutputFormat" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timestampTzOutputFormat"></a>

```csharp
public string TimestampTzOutputFormat { get; set; }
```

- *Type:* string

Specifies the display format for the TIMESTAMP_TZ data type.

If no format is specified, defaults to [TIMESTAMP_OUTPUT_FORMAT](https://docs.snowflake.com/en/sql-reference/parameters#label-timestamp-output-format). For more information, see [Date and time input and output formats](https://docs.snowflake.com/en/sql-reference/date-time-input-output). For more information, check [TIMESTAMP_TZ_OUTPUT_FORMAT docs](https://docs.snowflake.com/en/sql-reference/parameters#timestamp-tz-output-format).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#timestamp_tz_output_format | CurrentOrganizationAccount#timestamp_tz_output_format}

---

##### `Timezone`<sup>Optional</sup> <a name="Timezone" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.timezone"></a>

```csharp
public string Timezone { get; set; }
```

- *Type:* string

Specifies the time zone for the session.

You can specify a [time zone name](https://data.iana.org/time-zones/tzdb-2021a/zone1970.tab) or a [link name](https://data.iana.org/time-zones/tzdb-2021a/backward) from release 2021a of the [IANA Time Zone Database](https://www.iana.org/time-zones) (e.g. America/Los_Angeles, Europe/London, UTC, Etc/GMT, etc.). For more information, check [TIMEZONE docs](https://docs.snowflake.com/en/sql-reference/parameters#timezone).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#timezone | CurrentOrganizationAccount#timezone}

---

##### `TraceLevel`<sup>Optional</sup> <a name="TraceLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.traceLevel"></a>

```csharp
public string TraceLevel { get; set; }
```

- *Type:* string

Controls how trace events are ingested into the event table.

Valid values are (case-insensitive): `ALWAYS` | `ON_EVENT` | `PROPAGATE` | `OFF`. For more information, check [TRACE_LEVEL docs](https://docs.snowflake.com/en/sql-reference/parameters#trace-level).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#trace_level | CurrentOrganizationAccount#trace_level}

---

##### `TransactionAbortOnError`<sup>Optional</sup> <a name="TransactionAbortOnError" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.transactionAbortOnError"></a>

```csharp
public bool|IResolvable TransactionAbortOnError { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies the action to perform when a statement issued within a non-autocommit transaction returns with an error.

For more information, check [TRANSACTION_ABORT_ON_ERROR docs](https://docs.snowflake.com/en/sql-reference/parameters#transaction-abort-on-error).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#transaction_abort_on_error | CurrentOrganizationAccount#transaction_abort_on_error}

---

##### `TransactionDefaultIsolationLevel`<sup>Optional</sup> <a name="TransactionDefaultIsolationLevel" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.transactionDefaultIsolationLevel"></a>

```csharp
public string TransactionDefaultIsolationLevel { get; set; }
```

- *Type:* string

Specifies the isolation level for transactions in the user session.

Valid values are (case-insensitive): `READ COMMITTED`. For more information, check [TRANSACTION_DEFAULT_ISOLATION_LEVEL docs](https://docs.snowflake.com/en/sql-reference/parameters#transaction-default-isolation-level).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#transaction_default_isolation_level | CurrentOrganizationAccount#transaction_default_isolation_level}

---

##### `TwoDigitCenturyStart`<sup>Optional</sup> <a name="TwoDigitCenturyStart" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.twoDigitCenturyStart"></a>

```csharp
public double TwoDigitCenturyStart { get; set; }
```

- *Type:* double

Specifies the “century start” year for 2-digit years (i.e. the earliest year such dates can represent). This parameter prevents ambiguous dates when importing or converting data with the `YY` date format component (i.e. years represented as 2 digits). For more information, check [TWO_DIGIT_CENTURY_START docs](https://docs.snowflake.com/en/sql-reference/parameters#two-digit-century-start).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#two_digit_century_start | CurrentOrganizationAccount#two_digit_century_start}

---

##### `UnsupportedDdlAction`<sup>Optional</sup> <a name="UnsupportedDdlAction" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.unsupportedDdlAction"></a>

```csharp
public string UnsupportedDdlAction { get; set; }
```

- *Type:* string

Determines if an unsupported (i.e. non-default) value specified for a constraint property returns an error. Valid values are (case-insensitive): `IGNORE` | `FAIL`. For more information, check [UNSUPPORTED_DDL_ACTION docs](https://docs.snowflake.com/en/sql-reference/parameters#unsupported-ddl-action).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#unsupported_ddl_action | CurrentOrganizationAccount#unsupported_ddl_action}

---

##### `UseCachedResult`<sup>Optional</sup> <a name="UseCachedResult" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.useCachedResult"></a>

```csharp
public bool|IResolvable UseCachedResult { get; set; }
```

- *Type:* bool|Io.Cdktn.IResolvable

Specifies whether to reuse persisted query results, if available, when a matching query is submitted.

For more information, check [USE_CACHED_RESULT docs](https://docs.snowflake.com/en/sql-reference/parameters#use-cached-result).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#use_cached_result | CurrentOrganizationAccount#use_cached_result}

---

##### `UserTaskManagedInitialWarehouseSize`<sup>Optional</sup> <a name="UserTaskManagedInitialWarehouseSize" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.userTaskManagedInitialWarehouseSize"></a>

```csharp
public string UserTaskManagedInitialWarehouseSize { get; set; }
```

- *Type:* string

The initial size of warehouse to use for managed warehouses in the absence of history.

Valid values are (case-insensitive): `XSMALL` | `SMALL` | `MEDIUM` | `LARGE` | `XLARGE` | `XXLARGE` | `XXXLARGE` | `X4LARGE` | `X5LARGE` | `X6LARGE`. For more information, check [USER_TASK_MANAGED_INITIAL_WAREHOUSE_SIZE docs](https://docs.snowflake.com/en/sql-reference/parameters#user-task-managed-initial-warehouse-size).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#user_task_managed_initial_warehouse_size | CurrentOrganizationAccount#user_task_managed_initial_warehouse_size}

---

##### `UserTaskMinimumTriggerIntervalInSeconds`<sup>Optional</sup> <a name="UserTaskMinimumTriggerIntervalInSeconds" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.userTaskMinimumTriggerIntervalInSeconds"></a>

```csharp
public double UserTaskMinimumTriggerIntervalInSeconds { get; set; }
```

- *Type:* double

Minimum amount of time between Triggered Task executions in seconds. For more information, check [USER_TASK_MINIMUM_TRIGGER_INTERVAL_IN_SECONDS docs](https://docs.snowflake.com/en/sql-reference/parameters#user-task-minimum-trigger-interval-in-seconds).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#user_task_minimum_trigger_interval_in_seconds | CurrentOrganizationAccount#user_task_minimum_trigger_interval_in_seconds}

---

##### `UserTaskTimeoutMs`<sup>Optional</sup> <a name="UserTaskTimeoutMs" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.userTaskTimeoutMs"></a>

```csharp
public double UserTaskTimeoutMs { get; set; }
```

- *Type:* double

User task execution timeout in milliseconds. For more information, check [USER_TASK_TIMEOUT_MS docs](https://docs.snowflake.com/en/sql-reference/parameters#user-task-timeout-ms).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#user_task_timeout_ms | CurrentOrganizationAccount#user_task_timeout_ms}

---

##### `UseWorkspacesForSql`<sup>Optional</sup> <a name="UseWorkspacesForSql" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.useWorkspacesForSql"></a>

```csharp
public string UseWorkspacesForSql { get; set; }
```

- *Type:* string

Controls whether the Workspaces editor is the default SQL editing experience for the account.

Valid values are `always` and `never`. For more information, check [USE_WORKSPACES_FOR_SQL docs](https://docs.snowflake.com/en/sql-reference/parameters#use-workspaces-for-sql).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#use_workspaces_for_sql | CurrentOrganizationAccount#use_workspaces_for_sql}

---

##### `WeekOfYearPolicy`<sup>Optional</sup> <a name="WeekOfYearPolicy" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.weekOfYearPolicy"></a>

```csharp
public double WeekOfYearPolicy { get; set; }
```

- *Type:* double

Specifies how the weeks in a given year are computed.

`0`: The semantics used are equivalent to the ISO semantics, in which a week belongs to a given year if at least 4 days of that week are in that year. `1`: January 1 is included in the first week of the year and December 31 is included in the last week of the year. For more information, check [WEEK_OF_YEAR_POLICY docs](https://docs.snowflake.com/en/sql-reference/parameters#week-of-year-policy).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#week_of_year_policy | CurrentOrganizationAccount#week_of_year_policy}

---

##### `WeekStart`<sup>Optional</sup> <a name="WeekStart" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountConfig.property.weekStart"></a>

```csharp
public double WeekStart { get; set; }
```

- *Type:* double

Specifies the first day of the week (used by week-related date functions).

`0`: Legacy Snowflake behavior is used (i.e. ISO-like semantics). `1` (Monday) to `7` (Sunday): All the week-related functions use weeks that start on the specified day of the week. For more information, check [WEEK_START docs](https://docs.snowflake.com/en/sql-reference/parameters#week-start).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#week_start | CurrentOrganizationAccount#week_start}

---

### CurrentOrganizationAccountShowOutput <a name="CurrentOrganizationAccountShowOutput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutput"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutput.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new CurrentOrganizationAccountShowOutput {

};
```


### CurrentOrganizationAccountTimeouts <a name="CurrentOrganizationAccountTimeouts" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new CurrentOrganizationAccountTimeouts {
    string Create = null,
    string Delete = null,
    string Read = null,
    string Update = null
};
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts.property.create">Create</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#create \| CurrentOrganizationAccount#create}. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts.property.delete">Delete</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#delete \| CurrentOrganizationAccount#delete}. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts.property.read">Read</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#read \| CurrentOrganizationAccount#read}. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts.property.update">Update</a></code> | <code>string</code> | Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#update \| CurrentOrganizationAccount#update}. |

---

##### `Create`<sup>Optional</sup> <a name="Create" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts.property.create"></a>

```csharp
public string Create { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#create | CurrentOrganizationAccount#create}.

---

##### `Delete`<sup>Optional</sup> <a name="Delete" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts.property.delete"></a>

```csharp
public string Delete { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#delete | CurrentOrganizationAccount#delete}.

---

##### `Read`<sup>Optional</sup> <a name="Read" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts.property.read"></a>

```csharp
public string Read { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#read | CurrentOrganizationAccount#read}.

---

##### `Update`<sup>Optional</sup> <a name="Update" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts.property.update"></a>

```csharp
public string Update { get; set; }
```

- *Type:* string

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/snowflakedb/snowflake/2.25.0/docs/resources/current_organization_account#update | CurrentOrganizationAccount#update}.

---

## Classes <a name="Classes" id="Classes"></a>

### CurrentOrganizationAccountShowOutputList <a name="CurrentOrganizationAccountShowOutputList" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList"></a>

- *Implements:* Io.Cdktn.ITerraformAddressable, Io.Cdktn.IResolvable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new CurrentOrganizationAccountShowOutputList(IInterpolatingParent TerraformResource, string TerraformAttribute, bool WrapsSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.Initializer.parameter.wrapsSet">WrapsSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `WrapsSet`<sup>Required</sup> <a name="WrapsSet" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.Initializer.parameter.wrapsSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.allWithMapKey">AllWithMapKey</a></code> | Creating an iterator for this complex list. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.get">Get</a></code> | *No description.* |

---

##### `AllWithMapKey` <a name="AllWithMapKey" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.allWithMapKey"></a>

```csharp
private DynamicListTerraformIterator AllWithMapKey(string MapKeyAttributeName)
```

Creating an iterator for this complex list.

The list will be converted into a map with the mapKeyAttributeName as the key.

###### `MapKeyAttributeName`<sup>Required</sup> <a name="MapKeyAttributeName" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.allWithMapKey.parameter.mapKeyAttributeName"></a>

- *Type:* string

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `Get` <a name="Get" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.get"></a>

```csharp
private CurrentOrganizationAccountShowOutputOutputReference Get(double Index)
```

###### `Index`<sup>Required</sup> <a name="Index" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.get.parameter.index"></a>

- *Type:* double

the index of the item to return.

---


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputList.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---


### CurrentOrganizationAccountShowOutputOutputReference <a name="CurrentOrganizationAccountShowOutputOutputReference" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new CurrentOrganizationAccountShowOutputOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute, double ComplexObjectIndex, bool ComplexObjectIsFromSet);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.Initializer.parameter.complexObjectIndex">ComplexObjectIndex</a></code> | <code>double</code> | the index of this item in the list. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet">ComplexObjectIsFromSet</a></code> | <code>bool</code> | whether the list is wrapping a set (will add tolist() to be able to access an item via an index). |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

##### `ComplexObjectIndex`<sup>Required</sup> <a name="ComplexObjectIndex" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.Initializer.parameter.complexObjectIndex"></a>

- *Type:* double

the index of this item in the list.

---

##### `ComplexObjectIsFromSet`<sup>Required</sup> <a name="ComplexObjectIsFromSet" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.Initializer.parameter.complexObjectIsFromSet"></a>

- *Type:* bool

whether the list is wrapping a set (will add tolist() to be able to access an item via an index).

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountLocator">AccountLocator</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountLocatorUrl">AccountLocatorUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountName">AccountName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountOldUrlLastUsed">AccountOldUrlLastUsed</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountOldUrlSavedOn">AccountOldUrlSavedOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountUrl">AccountUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.comment">Comment</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.consumptionBillingEntityName">ConsumptionBillingEntityName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.createdOn">CreatedOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.edition">Edition</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.isEventsAccount">IsEventsAccount</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.isOrgAdmin">IsOrgAdmin</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.isOrganizationAccount">IsOrganizationAccount</a></code> | <code>Io.Cdktn.IResolvable</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.managedAccounts">ManagedAccounts</a></code> | <code>double</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.marketplaceConsumerBillingEntityName">MarketplaceConsumerBillingEntityName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.marketplaceProviderBillingEntityName">MarketplaceProviderBillingEntityName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.oldAccountUrl">OldAccountUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.organizationName">OrganizationName</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.organizationOldUrl">OrganizationOldUrl</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.organizationOldUrlLastUsed">OrganizationOldUrlLastUsed</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.organizationOldUrlSavedOn">OrganizationOldUrlSavedOn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.snowflakeRegion">SnowflakeRegion</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.internalValue">InternalValue</a></code> | <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutput">CurrentOrganizationAccountShowOutput</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `AccountLocator`<sup>Required</sup> <a name="AccountLocator" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountLocator"></a>

```csharp
public string AccountLocator { get; }
```

- *Type:* string

---

##### `AccountLocatorUrl`<sup>Required</sup> <a name="AccountLocatorUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountLocatorUrl"></a>

```csharp
public string AccountLocatorUrl { get; }
```

- *Type:* string

---

##### `AccountName`<sup>Required</sup> <a name="AccountName" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountName"></a>

```csharp
public string AccountName { get; }
```

- *Type:* string

---

##### `AccountOldUrlLastUsed`<sup>Required</sup> <a name="AccountOldUrlLastUsed" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountOldUrlLastUsed"></a>

```csharp
public string AccountOldUrlLastUsed { get; }
```

- *Type:* string

---

##### `AccountOldUrlSavedOn`<sup>Required</sup> <a name="AccountOldUrlSavedOn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountOldUrlSavedOn"></a>

```csharp
public string AccountOldUrlSavedOn { get; }
```

- *Type:* string

---

##### `AccountUrl`<sup>Required</sup> <a name="AccountUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.accountUrl"></a>

```csharp
public string AccountUrl { get; }
```

- *Type:* string

---

##### `Comment`<sup>Required</sup> <a name="Comment" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.comment"></a>

```csharp
public string Comment { get; }
```

- *Type:* string

---

##### `ConsumptionBillingEntityName`<sup>Required</sup> <a name="ConsumptionBillingEntityName" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.consumptionBillingEntityName"></a>

```csharp
public string ConsumptionBillingEntityName { get; }
```

- *Type:* string

---

##### `CreatedOn`<sup>Required</sup> <a name="CreatedOn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.createdOn"></a>

```csharp
public string CreatedOn { get; }
```

- *Type:* string

---

##### `Edition`<sup>Required</sup> <a name="Edition" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.edition"></a>

```csharp
public string Edition { get; }
```

- *Type:* string

---

##### `IsEventsAccount`<sup>Required</sup> <a name="IsEventsAccount" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.isEventsAccount"></a>

```csharp
public IResolvable IsEventsAccount { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `IsOrgAdmin`<sup>Required</sup> <a name="IsOrgAdmin" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.isOrgAdmin"></a>

```csharp
public IResolvable IsOrgAdmin { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `IsOrganizationAccount`<sup>Required</sup> <a name="IsOrganizationAccount" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.isOrganizationAccount"></a>

```csharp
public IResolvable IsOrganizationAccount { get; }
```

- *Type:* Io.Cdktn.IResolvable

---

##### `ManagedAccounts`<sup>Required</sup> <a name="ManagedAccounts" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.managedAccounts"></a>

```csharp
public double ManagedAccounts { get; }
```

- *Type:* double

---

##### `MarketplaceConsumerBillingEntityName`<sup>Required</sup> <a name="MarketplaceConsumerBillingEntityName" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.marketplaceConsumerBillingEntityName"></a>

```csharp
public string MarketplaceConsumerBillingEntityName { get; }
```

- *Type:* string

---

##### `MarketplaceProviderBillingEntityName`<sup>Required</sup> <a name="MarketplaceProviderBillingEntityName" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.marketplaceProviderBillingEntityName"></a>

```csharp
public string MarketplaceProviderBillingEntityName { get; }
```

- *Type:* string

---

##### `OldAccountUrl`<sup>Required</sup> <a name="OldAccountUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.oldAccountUrl"></a>

```csharp
public string OldAccountUrl { get; }
```

- *Type:* string

---

##### `OrganizationName`<sup>Required</sup> <a name="OrganizationName" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.organizationName"></a>

```csharp
public string OrganizationName { get; }
```

- *Type:* string

---

##### `OrganizationOldUrl`<sup>Required</sup> <a name="OrganizationOldUrl" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.organizationOldUrl"></a>

```csharp
public string OrganizationOldUrl { get; }
```

- *Type:* string

---

##### `OrganizationOldUrlLastUsed`<sup>Required</sup> <a name="OrganizationOldUrlLastUsed" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.organizationOldUrlLastUsed"></a>

```csharp
public string OrganizationOldUrlLastUsed { get; }
```

- *Type:* string

---

##### `OrganizationOldUrlSavedOn`<sup>Required</sup> <a name="OrganizationOldUrlSavedOn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.organizationOldUrlSavedOn"></a>

```csharp
public string OrganizationOldUrlSavedOn { get; }
```

- *Type:* string

---

##### `SnowflakeRegion`<sup>Required</sup> <a name="SnowflakeRegion" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.snowflakeRegion"></a>

```csharp
public string SnowflakeRegion { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutputOutputReference.property.internalValue"></a>

```csharp
public CurrentOrganizationAccountShowOutput InternalValue { get; }
```

- *Type:* <a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountShowOutput">CurrentOrganizationAccountShowOutput</a>

---


### CurrentOrganizationAccountTimeoutsOutputReference <a name="CurrentOrganizationAccountTimeoutsOutputReference" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference"></a>

- *Implements:* Io.Cdktn.IInterpolatingParent, Io.Cdktn.IResolvable, Io.Cdktn.ITerraformAddressable

#### Initializers <a name="Initializers" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.Initializer"></a>

```csharp
using Io.Cdktn.Providers.Snowflake;

new CurrentOrganizationAccountTimeoutsOutputReference(IInterpolatingParent TerraformResource, string TerraformAttribute);
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.Initializer.parameter.terraformResource">TerraformResource</a></code> | <code>Io.Cdktn.IInterpolatingParent</code> | The parent resource. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.Initializer.parameter.terraformAttribute">TerraformAttribute</a></code> | <code>string</code> | The attribute on the parent resource this class is referencing. |

---

##### `TerraformResource`<sup>Required</sup> <a name="TerraformResource" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.Initializer.parameter.terraformResource"></a>

- *Type:* Io.Cdktn.IInterpolatingParent

The parent resource.

---

##### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.Initializer.parameter.terraformAttribute"></a>

- *Type:* string

The attribute on the parent resource this class is referencing.

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.computeFqn">ComputeFqn</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resolve">Resolve</a></code> | Produce the Token's value at resolution time. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.toString">ToString</a></code> | Return a string representation of this resolvable object. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resetCreate">ResetCreate</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resetDelete">ResetDelete</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resetRead">ResetRead</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resetUpdate">ResetUpdate</a></code> | *No description.* |

---

##### `ComputeFqn` <a name="ComputeFqn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.computeFqn"></a>

```csharp
private string ComputeFqn()
```

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getAnyMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, object> GetAnyMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getBooleanAttribute"></a>

```csharp
private IResolvable GetBooleanAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getBooleanMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, bool> GetBooleanMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getListAttribute"></a>

```csharp
private string[] GetListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getNumberAttribute"></a>

```csharp
private double GetNumberAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getNumberListAttribute"></a>

```csharp
private double[] GetNumberListAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getNumberMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, double> GetNumberMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getStringAttribute"></a>

```csharp
private string GetStringAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getStringMapAttribute"></a>

```csharp
private System.Collections.Generic.IDictionary<string, string> GetStringMapAttribute(string TerraformAttribute)
```

###### `TerraformAttribute`<sup>Required</sup> <a name="TerraformAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* string

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.interpolationForAttribute"></a>

```csharp
private IResolvable InterpolationForAttribute(string Property)
```

###### `Property`<sup>Required</sup> <a name="Property" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.interpolationForAttribute.parameter.property"></a>

- *Type:* string

---

##### `Resolve` <a name="Resolve" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resolve"></a>

```csharp
private object Resolve(IResolveContext Context)
```

Produce the Token's value at resolution time.

###### `Context`<sup>Required</sup> <a name="Context" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resolve.parameter._context"></a>

- *Type:* Io.Cdktn.IResolveContext

---

##### `ToString` <a name="ToString" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.toString"></a>

```csharp
private string ToString()
```

Return a string representation of this resolvable object.

Returns a reversible string representation.

##### `ResetCreate` <a name="ResetCreate" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resetCreate"></a>

```csharp
private void ResetCreate()
```

##### `ResetDelete` <a name="ResetDelete" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resetDelete"></a>

```csharp
private void ResetDelete()
```

##### `ResetRead` <a name="ResetRead" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resetRead"></a>

```csharp
private void ResetRead()
```

##### `ResetUpdate` <a name="ResetUpdate" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.resetUpdate"></a>

```csharp
private void ResetUpdate()
```


#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.creationStack">CreationStack</a></code> | <code>string[]</code> | The creation stack of this resolvable which will be appended to errors thrown during resolution. |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.fqn">Fqn</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.createInput">CreateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.deleteInput">DeleteInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.readInput">ReadInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.updateInput">UpdateInput</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.create">Create</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.delete">Delete</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.read">Read</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.update">Update</a></code> | <code>string</code> | *No description.* |
| <code><a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.internalValue">InternalValue</a></code> | <code>Io.Cdktn.IResolvable\|<a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts">CurrentOrganizationAccountTimeouts</a></code> | *No description.* |

---

##### `CreationStack`<sup>Required</sup> <a name="CreationStack" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.creationStack"></a>

```csharp
public string[] CreationStack { get; }
```

- *Type:* string[]

The creation stack of this resolvable which will be appended to errors thrown during resolution.

If this returns an empty array the stack will not be attached.

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.fqn"></a>

```csharp
public string Fqn { get; }
```

- *Type:* string

---

##### `CreateInput`<sup>Optional</sup> <a name="CreateInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.createInput"></a>

```csharp
public string CreateInput { get; }
```

- *Type:* string

---

##### `DeleteInput`<sup>Optional</sup> <a name="DeleteInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.deleteInput"></a>

```csharp
public string DeleteInput { get; }
```

- *Type:* string

---

##### `ReadInput`<sup>Optional</sup> <a name="ReadInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.readInput"></a>

```csharp
public string ReadInput { get; }
```

- *Type:* string

---

##### `UpdateInput`<sup>Optional</sup> <a name="UpdateInput" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.updateInput"></a>

```csharp
public string UpdateInput { get; }
```

- *Type:* string

---

##### `Create`<sup>Required</sup> <a name="Create" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.create"></a>

```csharp
public string Create { get; }
```

- *Type:* string

---

##### `Delete`<sup>Required</sup> <a name="Delete" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.delete"></a>

```csharp
public string Delete { get; }
```

- *Type:* string

---

##### `Read`<sup>Required</sup> <a name="Read" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.read"></a>

```csharp
public string Read { get; }
```

- *Type:* string

---

##### `Update`<sup>Required</sup> <a name="Update" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.update"></a>

```csharp
public string Update { get; }
```

- *Type:* string

---

##### `InternalValue`<sup>Optional</sup> <a name="InternalValue" id="@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeoutsOutputReference.property.internalValue"></a>

```csharp
public IResolvable|CurrentOrganizationAccountTimeouts InternalValue { get; }
```

- *Type:* Io.Cdktn.IResolvable|<a href="#@cdktn/provider-snowflake.currentOrganizationAccount.CurrentOrganizationAccountTimeouts">CurrentOrganizationAccountTimeouts</a>

---



