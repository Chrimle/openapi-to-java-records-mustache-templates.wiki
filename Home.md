Welcome to the openapi-to-java-records-mustache-templates wiki!

# F.A.Q
- ### How is the semantic version determined?
> While trying to conform to [Semantic Versioning 2.0.0](https://semver.org/), there is a caveat about what is considered the _public API_. Namely, the `.mustache` files and the resulting generated `.java` files **are** part of the _public API_. However, the ways of retrieving the `.mustache` files, and how they are used in combination with `openapi-generator` configurations, may not always be considered. The following are scenarios that are **explicitly considered** when deciding semantic versioning:
> - Retrieving `.mustache` files by importing the project as a dependency
>
>   This implies that by retrieving the `.mustache` files by downloading them manually, will **not** be considered. This is because there could be **no guarantees** that:
>   - All `.mustache` files are up-to-date and/or versioned correctly
>   - The `.mustache` files are present
>   - Unused `.mustache` files are removed and/or does not cause file conflicts
>   - No `.mustache` files have been modified or altered
>
> - Using **all** `.mustache` files provided
>
>   This implies that by using only a subset of the provided `.mustache` files, there are too many unforeseen scenarios to be able to consider. Hence, the expectation is that **all** `.mustache` files are present and available when generating classes.
>
> - Only using confirmed OpenAPI-properties or `openapi-generator` configurations
>  
>   This implies that by using properties or configurations that have **not** been confirmed to be supported, it is done at own risk, and is not considered.
>
>   **NOTE**: When adding support for new properties and/or configurations, there may be some consideration given to scenarios where the property/configuration was previously ignored.


- ### What version of Java is supported?
> Only JDK `17` has been confirmed, as it is used in testing.
>
> Source: [pom.xml#47](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml#L47)<br/>
> Updated: `2024-09-26`

- ### What version of OpenAPI Specification is supported?
> Only version `3.0.0` of OpenAPI Spec. has been confirmed, as it is used in testing.
>
> Source: [/src/main/resources/api.yaml#1](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/src/main/resources/api.yaml#L1) <br/>
> Updated: `2024-09-26`

- ### What version of `openapi-generator-maven-plugin` is supported?
> Only version `7.8.0` of `openapi-generator-maven-plugin` has been confirmed, as it is used in testing.
>
> Source: [pom.xml#44](https://github.com/Chrimle/openapi-to-java-records-mustache-templates/blob/main/pom.xml#L44)<br/>
> Updated: `2024-09-26`

- ### Are generated classes formatted with any formatter?
> Generated classes are **not** strictly formatted, but _closely_ resemble [google-java-format](https://github.com/google/google-java-format). However, due to the default `model.mustache`-template file, generated classes may have unused imports - which would not adhere to the format.
>
> Updated: `2024-09-26`

