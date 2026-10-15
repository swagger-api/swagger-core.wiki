**NOTE: Swagger Core 3.0 produces [OpenAPI 3.0 and 3.1](https://github.com/OAI/OpenAPI-Specification) definition files.**
If you are looking for Swagger Core 2.X, please refer to [2.X Getting started](Swagger-2.X---Getting-started).

----

## What is it about?

`swagger-core` is an open source Java implementation of Swagger/OpenAPI. Release 3.0 is a major release, but **it does not change how Swagger Core works**: annotations, configuration, resource scanning, the `Reader`, filters and extension points behave as they did in 2.X.

What changed is the platform and the names:

* Java 17+ is required.
* Jackson 3 (`tools.jackson`) replaces Jackson 2.
* Only the `jakarta.*` namespace is supported.
* The Jakarta REST module `swagger-jaxrs2` is now `swagger-rest`, and its packages and some types were renamed.

All of these changes, with before / after examples, are listed in [Migration to 3.0](Swagger-3.X---Migration-from-2.X).

## Use the 2.X documentation

Because the behaviour is the same, **this wiki's 2.X pages are the reference for 3.0 too.** Read them as usual, and apply the changes from [Migration to 3.0](Swagger-3.X---Migration-from-2.X) wherever you see a name that changed.

| When a 2.X page mentions... | In 3.0 use... | Details |
|---|---|---|
| `swagger-jaxrs2`, `swagger-*-jakarta` artifacts, `-v2` servlet initializer | `swagger-rest`, `swagger-core`, `swagger-rest-servlet-initializer`, ... (version `3.0.0`) | [Artifacts](Swagger-3.X---Migration-from-2.X#swagger-artifact-ids) |
| `io.swagger.v3.jaxrs2.*` packages | `io.swagger.v3.rest.*` | [Packages and types](Swagger-3.X---Migration-from-2.X#renamed-packages) |
| `JaxrsOpenApiContextBuilder`, `Jaxrs*Scanner`, ... | `RestOpenApiContextBuilder`, `Rest*Scanner`, ... | [Renamed types](Swagger-3.X---Migration-from-2.X#renamed-types) |
| `javax.*`, "Jakarta namespace support" notes | `jakarta.*` only, nothing to switch | [Jakarta REST and Servlet APIs](Swagger-3.X---Migration-from-2.X#jakarta-rest-and-servlet-apis) |
| Jackson classes in `ObjectMapperProcessor`, custom resolvers, serializers | Jackson 3 (`tools.jackson`) APIs | [Jackson 3 changes](Swagger-3.X---Migration-from-2.X#jackson-3-changes-that-affect-you) |
| JSON / YAML output, property names, date and `Month` values | Jackson 3 defaults | [Mapper defaults](Swagger-3.X---Migration-from-2.X#mapper-defaults) |

Everything not covered by the table (annotations, configuration properties, scanning, `Reader` listeners, filters, OpenAPI 3.1 support) is unchanged.

## Where to start

The most common usage scenario is to integrate `swagger-rest` into an existing or new **Jakarta REST** project (**code-first**), to automatically provide and expose its API definition, kept in sync during the project lifecycle. That definition can feed API documentation (for example [swagger-ui](https://swagger.io/swagger-ui/)), client generation (for example [swagger-codegen](https://github.com/swagger-api/swagger-codegen)), and custom processing.

Starting a new project? Follow the [Quick start](#quick-start) below, then continue with [Integration and configuration](Swagger-2.X---Integration-and-Configuration) and [Annotations](Swagger-2.X---Annotations), applying the renames above.

Upgrading an existing project? Start with [Migration to 3.0](Swagger-3.X---Migration-from-2.X), in particular [Before you start](Swagger-3.X---Migration-from-2.X#before-you-start) and the [migration steps](Swagger-3.X---Migration-from-2.X#migration-steps).

## Requirements

* Java 17+
* Jakarta REST (`jakarta.ws.rs-api`) 4.0.0 and Jakarta Servlet (`jakarta.servlet-api`) 6.1.0, from a Jakarta EE 11 compatible container or libraries

## Quick start

Swagger artifacts are available on Maven Central, so they work with any dependency management system that supports Maven dependencies (Maven, Ivy, Gradle). Without Maven, see [Not using Maven](Swagger-2.X---Not-using-Maven).

For a Jakarta REST application, add the dependencies to the project POM:

```xml
  <dependencies>
    ...
    <dependency>
      <groupId>io.swagger.core.v3</groupId>
      <artifactId>swagger-rest</artifactId>
      <version>3.0.0</version>
    </dependency>
    <dependency>
      <groupId>io.swagger.core.v3</groupId>
      <artifactId>swagger-rest-servlet-initializer</artifactId>
      <version>3.0.0</version>
    </dependency>
  </dependencies>
```

or in Gradle (Kotlin DSL):

```kotlin
implementation("io.swagger.core.v3:swagger-rest:3.0.0")
implementation("io.swagger.core.v3:swagger-rest-servlet-initializer:3.0.0")
```

To keep all Swagger artifacts on the same version, import the BOM `io.swagger.core.v3:swagger-bom` and omit the versions.

Just by adding the dependencies, an endpoint `<server_url>/<application_path>/openapi.json` (and `openapi.yaml`) is activated, exposing the OpenAPI definition of your application, resolved from its Jakarta REST resources. The endpoint is fully configurable; see [Integration and configuration](Swagger-2.X---Integration-and-Configuration).

The resources and the resulting definition are the same as in 2.X, apart from the `jakarta.ws.rs` imports. See the [2.X quick start](Swagger-2.X---Getting-started#quick-start) for a complete resource example and the resolved result.

## Dig deeper

Continue with the 2.X pages, applying [the renames](#use-the-2x-documentation):

* [Your own configuration](Swagger-2.X---Getting-started#your-own-configuration) and [Full control of your API definition](Swagger-2.X---Getting-started#full-control-of-your-api-definition)
* [Integration and Configuration](Swagger-2.X---Integration-and-Configuration)
* [Annotations](Swagger-2.X---Annotations)
* [Extending swagger](Swagger-2.X---Extensions)
* [OpenAPI 3.1 Support](Swagger-2.X---OpenAPI-3.1)
* [OpenAPI 3.0 Schema Resolution](OpenAPI-3.0-Schema-Resolution)
