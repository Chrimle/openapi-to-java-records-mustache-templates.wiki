The [`openapi-generator`](https://github.com/openapitools/openapi-generator) has various configurations, `<configuration>`, which will affect _what_ will be generated and _how_ it will be generated.

Since `openapi-generator` uses [mustache](https://mustache.github.io/) to generate classes, overriding these mustache templates may result in classes being generated incorrectly, or not at all. Because of this, the following table will describe which configurations are supported, are inapplicable or are known to cause issues.

> [!IMPORTANT]
> This list of `<configuration>`-options are sourced from [openapi-generator-maven-plugin/README.md](https://github.com/OpenAPITools/openapi-generator/blob/master/modules/openapi-generator-maven-plugin/README.md), and may not always be up-to-date. For this reason, please refer to the original source for the detailed description of each option. The version being used can be found in the [`pom.xml`-file](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml).

# All `<configuration>`-options

> [!NOTE]
> The options can be set either in the build `<configuration>`-tag,
> or by the complete property name prefixed by `openapi.generator.maven.plugin.{option}`.

## Supported `<configuration>`-options
> [!TIP]
> The following options are supported. See the second table for the remaining `<configuration>`-options.

| Option                            |        Supported         | Works as Designed  | Additional Comments                                                            |
|-----------------------------------|:------------------------:|:------------------:|--------------------------------------------------------------------------------|
| `generateModels`                  |    :heavy_check_mark:    | :heavy_check_mark: |                                                                                |
| `modelPackage`                    |    :heavy_check_mark:    | :heavy_check_mark: |                                                                                |                      |                    |                                                                                |
| `modelNamePrefix`                 |    :heavy_check_mark:    | :heavy_check_mark: |                                                                                |
| `modelNameSuffix`                 |    :heavy_check_mark:    | :heavy_check_mark: |                                                                                |
| `library`                         | :heavy_exclamation_mark: |        :heavy_exclamation_mark:         | `okhttp-gson` (default)<br/>`webclient`<br/>`spring-boot` (preview)                     |
| `configOptions`                   | :heavy_exclamation_mark: |        :heavy_exclamation_mark:         | See the supported `configOptions` below |
| `templateDirectory` |  :heavy_check_mark:    | :heavy_check_mark: |  |
| `groupId` |  :heavy_check_mark:    | :heavy_check_mark: |  |
| `artifactId` |  :heavy_check_mark:    | :heavy_check_mark: |  |
| `artifactVersion` |  :heavy_check_mark:    | :heavy_check_mark: |  |
| `engine` | :x: | :exclamation: | Only `mustache` (default) is supported. |
| `generatorName` | :exclamation: | :exclamation: | `java` (default) <br/>`spring` (preview)|

## Remaining `<configuration>`-options
> [!WARNING]
> The following options have not yet been evaluated, and may either be ignored or may cause issues. Use caution when using these options.

<details>
<summary>Click to Expand</summary>

| Option                            |     Applicable     |      Checked       | Works as Designed  | Additional Comments                                                            |
|-----------------------------------|:------------------:|:------------------:|:------------------:|--------------------------------------------------------------------------------|
| `verbose`                         |                    |                    |                    |                                                                                |
| `inputSpec`                       |                    |                    |                    |                                                                                |
| `inputSpecRootDirectory`          |                    |                    |                    |                                                                                |
| `mergedFileName`                  |                    |                    |                    |                                                                                |
| `language`                        |                    |                    |                    |                                                                                |
| `cleanupOutput`                   |                    |                    |                    |                                                                                |
| `output`                          |                    |                    |                    |                                                                                |
| `gitHost`                         |                    |                    |                    |                                                                                |
| `gitUserId`                       |                    |                    |                    |                                                                                |
| `gitRepoId`                       |                    |                    |                    |                                                                                |
| `collapsedSpec`                   |                    |                    |                    |                                                                                |
| `includeCollapsedSpecInArtifacts` |                    |                    |                    |                                                                                |
| `templateResourcePath`            |                    |                    |                    |                                                                                |
| `auth`                            |                    |                    |                    |                                                                                |
| `configurationFile`               |                    |                    |                    |                                                                                |
| `skipOverwrite`                   |                    |                    |                    |                                                                                |
| `apiPackage`                      |                    |                    |                    |                                                                                |
| `invokerPackage`                  |                    |                    |                    |                                                                                |
| `packageName`                     |                    |                    |                    |                                                                                |
| `apiNameSuffix`                   |                    |                    |                    |                                                                                |
| `ignoreFileOverride`              |                    |                    |                    |                                                                                |
| `httpUserAgent`                   |                    |                    |                    |                                                                                |
| `removeOperationIdPrefix`         |                    |                    |                    |                                                                                |
| `skipOperationExample`            |                    |                    |                    |                                                                                |
| `logToStderr`                     |                    |                    |                    |                                                                                |
| `enablePostProcessFile`           |                    |                    |                    |                                                                                |
| `skipValidateSpec`                |                    |                    |                    |                                                                                |
| `strictSpec`                      |                    |                    |                    |                                                                                |
| `openapiNormalizer`               |                    |                    |                    |                                                                                |
| `generateAliasAsModel`            |                    |                    |                    |                                                                                |
| `instantiationTypes`              |                    |                    |                    |                                                                                |
| `importMappings`                  |                    |                    |                    |                                                                                |
| `typeMappings`                    |                    |                    |                    |                                                                                |
| `schemaMappings`                  |                    |                    |                    |                                                                                |
| `nameMappings`                    |                    |                    |                    |                                                                                |
| `modelNameMappings`               |                    |                    |                    |                                                                                |
| `parameterNameMappings`           |                    |                    |                    |                                                                                |
| `inlineSchemaNameMappings`        |                    |                    |                    |                                                                                |
| `inlineSchemaOptions`             |                    |                    |                    |                                                                                |
| `languageSpecificPrimitives`      |                    |                    |                    |                                                                                |
| `additionalProperties`            |                    |                    |                    |                                                                                |
| `serverVariableOverrides`         |                    |                    |                    |                                                                                |
| `reservedWordsMappings`           |                    |                    |                    |                                                                                |
| `generateApis`                    |                    |                    |                    |                                                                                |
| `apisToGenerate`                  |                    |                    |                    |                                                                                |
| `modelsToGenerate`                |                    |                    |                    |                                                                                |
| `generateSupportingFiles`         |                    |                    |                    |                                                                                |
| `supportingFilesToGenerate`       |                    |                    |                    |                                                                                |
| `generateModelTests`              |                    |                    |                    |                                                                                |
| `generateModelDocumentation`      |                    |                    |                    |                                                                                |
| `generateApiTests`                |                    |                    |                    |                                                                                |
| `generateApiDocumentation`        |                    |                    |                    |                                                                                |
| `skip`                            |                    |                    |                    |                                                                                |
| `skipIfSpecIsUnchanged`           |                    |                    |                    |                                                                                |
| `addCompileSourceRoot`            |                    |                    |                    |                                                                                |
| `addTestCompileSourceRoot`        |                    |                    |                    |                                                                                |
| `dryRun`                          |                    |                    |                    |                                                                                |
| `environmentVariables`            |                    |                    |                    |                                                                                |
| `globalProperties`                |                    |                    |                    |                                                                                |
| `configHelp`                      |                    |                    |                    |                                                                                |

</details>

## Supported `<configOptions>`-options
> [!TIP]
> The following options are supported and are **completely optional**. These can be enabled like so:
```xml
<configuration>
    <configOptions>
        <{option}>{value}</{option}>
    </configOptions>
</configuration>
```

> [!NOTE]
> The `execution.id`-column refers to the `id` of the `<execution>` in the [`pom.xml`](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml). Example, the standard is named `generate-standard`.


| Option                   |  Default value | Description | Since Version |
|--------------------------|:-:|--|:-:|
| `additionalEnumTypeAnnotations` | `null` | Annotates generated Java enums with given annotations. Separate with semi-colon. | [v1.6.2](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.6.2) | 
| `additionalModelTypeAnnotations` | `null` | Annotates generated Java records with given annotations. Separate with semi-colon. | [v1.6.2](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.6.2) |
| `enumUnknownDefaultCase` | `false` | Adds an extra enum constant, which will be the default value returned from `fromValue(T value)` |  [v2.7.0](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v2.7.0) |
| `generateBuilders` | `false` | Generates an inner class `Builder`, with builder methods to build the parent record class. Does not generate a shallow-copy method. | [v1.7.0](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.7.0) |
| `serializableModel` | `false` | Generated Java records implement `Serializable`, and has a private constant field `serialVersionUID` set to `1L`. | [v1.6.2](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.6.2) |
| `useBeanValidation` |              `false`             | Annotates record-fields with Bean Validation annotations (jakarta.validation.constraints)      | [v1.8.0](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.8.0) |
| `useEnumCaseInsensitive` |              `false`             | Adds a case-insensitive parse-method `fromValue(String)` to each Enum class, if `true`.      | [v1.3.0](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.3.0)
| `useJakartaEe`           |                `false`             | Annotates fields with `@Nullable`/`@Nonnull`. Uses `@jakarta` if `true`, otherwise `@javax`. | |

> [!WARNING]
> Other `<configOptions>` not listed here may either be ignored, or may cause issues. Use with caution.
