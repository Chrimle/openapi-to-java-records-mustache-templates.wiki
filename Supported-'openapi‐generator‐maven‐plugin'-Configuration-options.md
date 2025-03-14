The plugin [`openapi-generator-maven-plugin`](https://github.com/OpenAPITools/openapi-generator/blob/master/modules/openapi-generator-maven-plugin/README.md) has various configurations, `<configuration>`, which will affect _what_ will be generated and _how_ it will be generated.

Since `openapi-generator-maven-plugin` uses [mustache](https://mustache.github.io/) to generate classes, overriding these mustache templates may result in classes being generated incorrectly, or not at all. Because of this, the following table will describe which configurations are supported, are inapplicable or are known to cause issues.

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
| `library`                         | :heavy_exclamation_mark: |        :heavy_exclamation_mark:         | Planned to support `okhttp-gson` (default) and `webclient`                     |
| `configOptions`                   | :heavy_exclamation_mark: |        :heavy_exclamation_mark:         | Planned to support `configOptions` for `okhttp-gson` (default) and `webclient` |
| `templateDirectory` |  :heavy_check_mark:    | :heavy_check_mark: | Not Applicable. |
| `groupId` |  :heavy_check_mark:    | :heavy_check_mark: | Not Applicable. |
| `artifactId` |  :heavy_check_mark:    | :heavy_check_mark: | Not Applicable. |
| `artifactVersion` |  :heavy_check_mark:    | :heavy_check_mark: | Not Applicable. |
| `engine` | :x: | :exclamation: | Only `mustache` (default) is supported. |
| `generatorName` | :x: | :exclamation: | Only `java` (default) is supported. |

## Remaining `<configuration>`-options
> [!WARNING]
> The following options have not yet been evaluated, and may either be ignored or may cause issues. Use caution when using these options.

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


| Option                   |  Default value | Description | `execution.id` | Since Version |
|--------------------------|:-:|--|:-:|:-:|
| `enumUnknownDefaultCase` | `false` | Adds an extra enum constant, which will be the default value returned from `fromValue(T value)` | [`enumUnknownDefaultCase`](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml#L125)| [v2.7.0](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v2.7.0) |
| `useBeanValidation` |              `false`             | Annotates record-fields with Bean Validation annotations (jakarta.validation.constraints)      | [`useBeanValidation`](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml#L125)| [v1.8.0](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.8.0) |
| `useEnumCaseInsensitive` |              `false`             | Adds a case-insensitive parse-method `fromValue(String)` to each Enum class, if `true`.      | [`useEnumCaseInsensitive`](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml#L125) | [v1.3.0](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.3.0)
| `useJakartaEe`           |                `false`             | Annotates fields with `@Nullable`/`@Nonnull`. Uses `@jakarta` if `true`, otherwise `@javax`. | |
| `additionalModelTypeAnnotations` | `null` | Annotates generated Java records with given annotations. Separate with semi-colon. | [`additionalModelTypeAnnotations`](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml#L149) | [v1.6.2](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.6.2) |
| `additionalEnumTypeAnnotations` | `null` | Annotates generated Java enums with given annotations. Separate with semi-colon. | [`additionalEnumTypeAnnotations`](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml#L184) | [v1.6.2](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.6.2) | 
| `serializableModel` | `false` | Generated Java records implement `Serializable`, and has a private constant field `serialVersionUID` set to `1L`. | [`serializableModel`](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml#L174) | [v1.6.2](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.6.2) |
| `generateBuilders` | `false` | Generates an inner class `Builder`, with builder methods to build the parent record class. Does not generate a shallow-copy method. | [`generateBuilders`](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml#L239) | [v1.7.0](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/releases/tag/v1.7.0) |

> [!WARNING]
> Other `<configOptions>` not listed here may either be ignored, or may cause issues. Use with caution.
