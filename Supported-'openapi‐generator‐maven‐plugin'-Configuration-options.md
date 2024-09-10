The plugin [`openapi-generator-maven-plugin`](https://github.com/OpenAPITools/openapi-generator/blob/master/modules/openapi-generator-maven-plugin/README.md) has various configurations, `<configuration>`, which will affect _what_ will be generated and _how_ it will be generated.

Since `openapi-generator-maven-plugin` uses [mustache](https://mustache.github.io/) to generate classes, overriding these mustache templates may result in classes being generated incorrectly, or not at all. Because of this, the following table will describe which configurations are supported, are inapplicable or are known to cause issues.

> [!IMPORTANT]
> This list of `<configuration>`-options are sourced from [openapi-generator-maven-plugin/README.md](https://github.com/OpenAPITools/openapi-generator/blob/master/modules/openapi-generator-maven-plugin/README.md), and may not always be up-to-date. For this reason, please refer to the original source for the detailed description of each option. The version being used can be found in the [`pom.xml`-file](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml).

> [!NOTE]
> The options can be set either in the build `<configuration>`-tag,
> or by the complete property name prefixed by `openapi.generator.maven.plugin.{option}`.

| Option                            |     Applicable     |      Checked       |        Supported         | Works as Designed  | Additional Comments                                                            |
|-----------------------------------|:------------------:|:------------------:|:------------------------:|:------------------:|--------------------------------------------------------------------------------|
| `verbose`                         |                    |                    |                          |                    |                                                                                |
| `inputSpec`                       |                    |                    |                          |                    |                                                                                |
| `inputSpecRootDirectory`          |                    |                    |                          |                    |                                                                                |
| `mergedFileName`                  |                    |                    |                          |                    |                                                                                |
| `language`                        |                    |                    |                          |                    |                                                                                |
| `generatorName`                   |                    |                    |                          |                    |                                                                                |
| `cleanupOutput`                   |                    |                    |                          |                    |                                                                                |
| `output`                          |                    |                    |                          |                    |                                                                                |
| `gitHost`                         |                    |                    |                          |                    |                                                                                |
| `gitUserId`                       |                    |                    |                          |                    |                                                                                |
| `gitRepoId`                       |                    |                    |                          |                    |                                                                                |
| `collapsedSpec`                   |                    |                    |                          |                    |                                                                                |
| `includeCollapsedSpecInArtifacts` |                    |                    |                          |                    |                                                                                |
| `templateDirectory`               |        :x:         |                    |                          |                    |                                                                                |
| `templateResourcePath`            |                    |                    |                          |                    |                                                                                |
| `engine`                          |                    |                    |                          |                    |                                                                                |
| `auth`                            |                    |                    |                          |                    |                                                                                |
| `configurationFile`               |                    |                    |                          |                    |                                                                                |
| `skipOverwrite`                   |                    |                    |                          |                    |                                                                                |
| `apiPackage`                      |                    |                    |                          |                    |                                                                                |
| `modelPackage`                    | :heavy_check_mark: | :heavy_check_mark: |    :heavy_check_mark:    | :heavy_check_mark: |                                                                                |                      |                    |                                                                                |
| `invokerPackage`                  |                    |                    |                          |                    |                                                                                |
| `packageName`                     |                    |                    |                          |                    |                                                                                |
| `groupId`                         |        :x:         |                    |                          |                    |                                                                                |
| `artifactId`                      |        :x:         |                    |                          |                    |                                                                                |
| `artifactVersion`                 |        :x:         |                    |                          |                    |                                                                                |
| `library`                         | :heavy_check_mark: | :heavy_check_mark: | :heavy_exclamation_mark: |        :x:         | Planned to support `okhttp-gson` (default) and `webclient`                     |
| `modelNamePrefix`                 | :heavy_check_mark: | :heavy_check_mark: |    :heavy_check_mark:    | :heavy_check_mark: |                                                                                |
| `modelNameSuffix`                 | :heavy_check_mark: | :heavy_check_mark: |    :heavy_check_mark:    | :heavy_check_mark: |                                                                                |
| `apiNameSuffix`                   |                    |                    |                          |                    |                                                                                |
| `ignoreFileOverride`              |                    |                    |                          |                    |                                                                                |
| `httpUserAgent`                   |                    |                    |                          |                    |                                                                                |
| `removeOperationIdPrefix`         |                    |                    |                          |                    |                                                                                |
| `skipOperationExample`            |                    |                    |                          |                    |                                                                                |
| `logToStderr`                     |                    |                    |                          |                    |                                                                                |
| `enablePostProcessFile`           |                    |                    |                          |                    |                                                                                |
| `skipValidateSpec`                |                    |                    |                          |                    |                                                                                |
| `strictSpec`                      |                    |                    |                          |                    |                                                                                |
| `openapiNormalizer`               |                    |                    |                          |                    |                                                                                |
| `generateAliasAsModel`            |                    |                    |                          |                    |                                                                                |
| `configOptions`                   | :heavy_check_mark: | :heavy_check_mark: | :heavy_exclamation_mark: |        :x:         | Planned to support `configOptions` for `okhttp-gson` (default) and `webclient` |
| `instantiationTypes`              |                    |                    |                          |                    |                                                                                |
| `importMappings`                  |                    |                    |                          |                    |                                                                                |
| `typeMappings`                    |                    |                    |                          |                    |                                                                                |
| `schemaMappings`                  |                    |                    |                          |                    |                                                                                |
| `nameMappings`                    |                    |                    |                          |                    |                                                                                |
| `modelNameMappings`               |                    |                    |                          |                    |                                                                                |
| `parameterNameMappings`           |                    |                    |                          |                    |                                                                                |
| `inlineSchemaNameMappings`        |                    |                    |                          |                    |                                                                                |
| `inlineSchemaOptions`             |                    |                    |                          |                    |                                                                                |
| `languageSpecificPrimitives`      |                    |                    |                          |                    |                                                                                |
| `additionalProperties`            |                    |                    |                          |                    |                                                                                |
| `serverVariableOverrides`         |                    |                    |                          |                    |                                                                                |
| `reservedWordsMappings`           |                    |                    |                          |                    |                                                                                |
| `generateApis`                    |                    |                    |                          |                    |                                                                                |
| `apisToGenerate`                  |                    |                    |                          |                    |                                                                                |
| `generateModels`                  | :heavy_check_mark: | :heavy_check_mark: |    :heavy_check_mark:    | :heavy_check_mark: |                                                                                |
| `modelsToGenerate`                |                    |                    |                          |                    |                                                                                |
| `generateSupportingFiles`         |                    |                    |                          |                    |                                                                                |
| `supportingFilesToGenerate`       |                    |                    |                          |                    |                                                                                |
| `generateModelTests`              |                    |                    |                          |                    |                                                                                |
| `generateModelDocumentation`      |                    |                    |                          |                    |                                                                                |
| `generateApiTests`                |                    |                    |                          |                    |                                                                                |
| `generateApiDocumentation`        |                    |                    |                          |                    |                                                                                |
| `skip`                            |                    |                    |                          |                    |                                                                                |
| `skipIfSpecIsUnchanged`           |                    |                    |                          |                    |                                                                                |
| `addCompileSourceRoot`            |                    |                    |                          |                    |                                                                                |
| `addTestCompileSourceRoot`        |                    |                    |                          |                    |                                                                                |
| `dryRun`                          |                    |                    |                          |                    |                                                                                |
| `environmentVariables`            |                    |                    |                          |                    |                                                                                |
| `globalProperties`                |                    |                    |                          |                    |                                                                                |
| `configHelp`                      |                    |                    |                          |                    |                                                                                |


