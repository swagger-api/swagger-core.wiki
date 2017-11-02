# Open API Specification Annotations

**NOTE: this page refers to `swagger-core 2.0.0-rc2` release candidate; there are non trivial changes in [`2.0`](https://github.com/swagger-api/swagger-core/tree/2.0) branch, wiki will be updated accordingly at next release/rc.**

In order to generate the OpenAPI documentation, swagger-core offers a set of annotations to declare and manipulate the output. The core output is compliant with [OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md). A user is not required to be familiar with the full aspects of the OpenAPI Specification in order to use it, but as a reference it may answer a few questions regarding the generated output.  

This page introduces the annotations provided by swagger-core. They are grouped into four sections: 

- Operations
- Schemas
- Info
- Security

The documentation for each annotation is meant as an overview of its usage. Each annotation also has links to its javadocs (both on the header and at the end of the overview). The javadocs provide you with additional information about each annotation, especially dealing with some edge cases.

At the very least, as of version `2.0.0-rc2`:

`@javax.ws.rs.Path` is required at class level to have OpenAPI scan root resources, in compliance with JAX-RS spec.

`@io.swagger.oas.annotations.Operation` is required at method level to have OpenAPI resolve the operation.

`@javax.ws.rs.<HTTP_METHOD>` (e.g. `javax.ws.rs.GET`) is required at method level.

Table of contents:
* [Quick Annotation Overview](#quick-annotation-overview)
* [Operation Declaration](#operation-declaration)
* [Security Annotation Overview](#security-annotation-overview)
* [Schema Declaration](#schema-declaration)

**For your convenience, the [javadocs](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/) are available as well.**

## Quick Annotation Overview

Name | Description
--- | ---
[@Operation](#operation) | Describes an operation or typically a HTTP method against a specific path.
[@RequestBody](#requestbody) | Represents the body of the request in an Operation
[@ApiResponse](#apiresponse) | Represents the response in an Operation
[@Callback](#callback) | Describes a set of requests
[@Parameter](#parameter) | Represents a single parameter in an OpenAPI Operation.
[@Link](#link) | Represents a possible design-time link for a response.
[@LinkParameters](#linkparameters) | Link Description
[@Content](#content) | Provides schema and examples for a particular media type.
[@Schema](#schema) |  Allows the definition of input and output data

Name | Description
--- | ---
[@Info](#info) | General metadata for an OpenAPI definition
[@Contact](#contact) | Properties to describe the contact person for an OpenAPI definition
[@License](#license) | Properties to describe the license for an OpenAPI definition
[@Extension](#extension) | Adds an extension with contained properties
[@ExtensionProperty](#extensionproperty) | Adds custom properties to an extension

## Security Annotation Overview

Name | Description
--- | ---
[@SecurityRequirement](#securityrequirement) | Lists the required security schemes to execute this operation.
[@SecurityScheme](#securityscheme) | Defines a security scheme that can be used by the operations.
[@OAuthFlow](#oAuthFlow) | Configuration details for a supported OAuth Flow
[@OAuthFlows](#oAuthFlows) | Allows configuration of the supported OAuth Flows.

## Operation Declaration

### [@Operation](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/Operation.html)

The `@Operation` is used to declare a single operation. An operation is considered a unique combination of a path and a HTTP method.

Example 1: A JAX-RS really simple usage would be:
```java
   @GET
   @Path("/findByStatus")
   @Operation
   public Response findPetsByStatus(...) { ... }
```


Example 2: A sligthly extended example:
```java
   @GET
   @Path("/findByStatus")
   @Produces("application/xml")
   @Operation(summary = "Finds Pets by status",
           description = "Multiple status values can be provided with comma seperated strings",
           responses = {
                   @ApiResponse(
                           content = @Content(mediaType = "application/json",
                                   schema = @Schema(implementation = Pet.class))),
                   @ApiResponse(
                           responseCode = "400", description = "Invalid status value"
                   )}
   )
   public Response findPetsByStatus(...) { ... }
```

Example 3: Additional metadata defined:
```java

  @PUT
  @Consumes("application/json")
  @Operation(summary = "Update an existing pet",
          tags = {"pets"},
          security = @SecurityRequirement(
                                  name = "petstore-auth",
                                  scopes = "write:pets"),
          responses = {
                  @ApiResponse(
                     content = @Content(mediaType = "application/json",
                             schema = @Schema(implementation = Pet.class))),
                  @ApiResponse(responseCode = "400", description = "Invalid ID supplied"),
                  @ApiResponse(responseCode = "404", description = "Pet not found"),
                  @ApiResponse(responseCode = "405", description = "Validation exception") }
    )
    public Response updatePet(
      @RequestBody(description = "Pet object that needs to be added to the store", required = true,
                              content = @Content(
                                      schema = @Schema(implementation = Pet.class))) Pet pet) {
        //..
    }
```



The `summary` of the annotation is a short description on the API. Since this is displayed in the list of operations in Swagger-UI and the location is limited in size, this should be kept short (preferably shorter than 120 characters). The `description` allows you to give significantly more details about the operations. `responses` is a container for `ApiResponse` annotations, allowing to define possible responses which can include the return type of the method along with other meta data. Notice that the actual method declaration returns a `Response` but that is a general-purpose JAX-RS class and not the actual response sent to the user. If the returned object is the actual result, it can be used directly instead of declaring it in the annotation. Keep in mind that Java has type erasure, so using generics in the return type may not be parsed properly, and the `responses` should be used directly. 
In the examples above, the `@GET` or `@PUT` JAX-RS annotation will be used as the (HTTP) `method` field of the operation, and the `@Path` would tell us the path of the operation (operations are grouped under the same path, one for each HTTP method used).
Security related annotation is detailed in section [@SecurityRequirement](#securityrequirement) below.

The output for Example 2 would be:
```js
/pet/findByStatus:
    get:
      summary: Finds Pets by status
      description: Multiple status values can be provided with comma seperated strings
      operationId: findPetsByStatus
      parameters:
      - name: status
        in: query
        description: Status values that need to be considered for filter
        required: true
        schema:
          type: string
      - name: skip
        in: query
        schema:
          type: integer
          format: int32
      - name: limit
        in: query
        schema:
          type: integer
          format: int32
      responses:
        default:
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'
        400:
          description: Invalid status value
```

**For further details about this annotation, check out the [javadocs](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/Operation.html).**

### [@ApiResponse](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/ApiResponse.html)

It's a common practice to return errors (or other success messages) using HTTP status codes. While the general return type of an operation is defined in the [@Operation](#operation), the rest of the return codes should be described using these annotations.

The `@ApiResponse` defines a concrete possible response. It cannot be used directly on the method or class/interface and needs to be included in the array value of responses inside the `@Operation` Annotation. It can include the response body schema.


```java
@Operation(summary = "Finds Pets by status",
          description = "Multiple status values can be provided with comma seperated strings",
          responses = {
                  @ApiResponse(
                          content = @Content(mediaType = "application/json",
                                  schema = @Schema(implementation = Pet.class))),
                  @ApiResponse(
                          responseCode = "400", description = "Invalid status value"
                  )}
  )
  public Response findPetsByStatus(...){ ... }
```

If there's no ``@ApiResponse`` in the ``@Operation`` annotation, there will be a default response with the return Type of the method.

```java
@GET
       @Operation(description = "returns a value")
       @Path("/findAll")
       public SimpleResponse getSimpleResponseWithParameters(...){ ... }
```

In this case the response would be:

```js

responses:
  default:
    description: no description
    content:
      '*/*':
        schema:
          $ref: '#/components/schemas/SimpleResponse'
```

The ``@Produces`` annotation can affect the contents of this annotation, for each response type of the ``@Produces`` it will be a content type defined:

```java
@Produces({"application/json", "application/xml"})
public class UserResource {
  @GET
  @Path("/login")
  @Operation(summary = "Logs user into the system",
          responses = {
                  @ApiResponse(description = "Successfully logged in",
                          content = @Content(schema = @Schema(implementation = String.class))),
                  @ApiResponse(responseCode = "400", description = "Invalid username/password supplied")})
  public Response loginUser( ... ){ ... }
}
```

In this case the response would be:

```js
/user/login:
  get:
    summary: Logs user into the system
    operationId: loginUser
    parameters:
    - name: username
      in: query
      description: The user name for login
      required: true
      schema:
        type: string
    - name: password
      in: query
      description: The password for login in clear text
      required: true
      schema:
        type: string
    responses:
      default:
        description: Successfully logged in
        content:
          application/json:
            schema:
              type: string
          application/xml:
            schema:
              type: string
      400:
        description: Invalid username/password supplied
```



**For further details about this annotation, usage and edge cases, check out the javadocs, [@ApiResponse](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/ApiResponse.html))**.

### [@Callback](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/callbacks/Callback.html)

A map of possible out-of band callbacks related to the parent operation. Each value in the map is a Path Item Object that defines a set of requests that may be initiated by the API provider and the expected responses. The key value used to identify the callback object is an expression, evaluated at runtime, that identifies a URL to use for the callback operation.

```java
@Callback(
      callbackUrlExpression = "http://$request.query.url",
      name = "subscription",
      operation =
      @Operation(
              method = "post",
              description = "payload data will be sent",
              parameters = {
                      @Parameter(in = "path", name = "subscriptionId", required = true,
                              schema = @Schema(
                                      type = "string",
                                      format = "uuid",
                                      description = "the generated UUID",
                                      readOnly = true
                              ))
              },
              responses = {
                      @ApiResponse(
                              responseCode = "200",
                              description = "Return this code if the callback was received and processed successfully"
                      ),
                      @ApiResponse(
                              responseCode = "205",
                              description = "Return this code to unsubscribe from future data updates"
                      ),
                      @ApiResponse(
                              responseCode = "default",
                              description = "All other response codes will disable this callback subscription"
                      )
              }))
```

The output would be:
```js
callbacks:
  subscription:
    http://$request.query.url:
      post:
        description: payload data will be sent
        parameters:
        - name: subscriptionId
          in: path
          required: true
          schema:
            type: string
            description: the generated UUID
            format: uuid
            readOnly: true
        responses:
          200:
            description: Return this code if the callback was received and processed successfully
          205:
            description: Return this code to unsubscribe from future data updates
          default:
            description: All other response codes will disable
```

**For further details about this annotation, usage and edge cases, check out the javadocs, [@Callback](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/callbacks/Callback.html))**.

### [@RequestBody](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/parameters/RequestBody.html)

Declares the request body. It maps to [OpenAPI spec RequestBody](https://github.com/OAI/OpenAPI-Specification/blob/OpenAPI.next/versions/3.0.0.md#requestBodyObject)

Also without a `@RequestBody` annotated parameter, if a parameter is annotated with `@Parameter` with no `in` field specified and no JAX-RS annotation (``@QueryParam``, ``@HeaderParam``, ``@BeanParam``), the parameter is resolved as a request body.This happens only when the http method is associated with the ``@PUT`` or ``@POST`` verb. In case of multiple such parameters, only the first is considered.

```java
public Response addPet(
        @Parameter(description = "Pet object that needs to be added to the store", required = true) Pet pet) { ... }
```

The output would be:
```js
      requestBody:
        description: Pet object that needs to be added to the store
          content:
            application/json:
             schema:
              $ref: '#/components/schemas/Pet'
          required: true
```

We can add more meta data with the ``@RequestBody`` annotation:

```java
@POST
        @Path("/user")
        @Operation(summary = "Create user",
                description = "This can only be done by the logged in user.")
        public Response methodWithRequestBodyAndTwoParameters(
                @RequestBody(description = "Created user object", required = true,
                        content = @Content(
                                schema = @Schema(implementation = User.class))) User user,
                @QueryParam("name") String name, @QueryParam("code") String code)
                { ... }
```

The output would be:
```js
  post:
      summary: Create user
        description: This can only be done by the logged in user.
        operationId: methodWithRequestBodyAndTwoParameters
      parameters:
      - name: name
        in: query
        schema:
        type: string
      - name: code
        in: query
        schema:
        type: string
      requestBody:
        description: Created user object
        content:
        '*/*':
          schema:
            $ref: '#/components/schemas/User'
            required: true
      responses:
        default:
          description: no description
```

The `@RequestBody` might be affected by the `@Consumes` annotation: for every media type defined there will be an associated mediaType  in the RequestBody content.

```java
@POST
       @Path("/pet")
       @Operation(summary = "Create pet",
               description = "Creating pet.")
       @Consumes({"application/json", "application/xml"})
       public Response methodWithTwoRequestBodyWithoutAnnotationAndTwoConsumes(
               Pet pet, User user) { .. }
```

The output would be:
```js
post:
  summary: Create pet
  description: Creating pet.
  operationId: methodWithTwoRequestBodyWithoutAnnotationAndTwoConsumes
  requestBody:
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Pet'
      application/xml:
        schema:
          $ref: '#/components/schemas/Pet'
  responses:
    default:
      description: no description
```

**For further details about this annotation, usage and edge cases, check out the, [javadocs](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/parameters/RequestBody.html))**.

### [@Parameter](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/Parameter.html)

The `@Parameter` can be used in place of or together with the JAX-RS parameter annotations (`@PathParam`, `@QueryParam`, `@HeaderParam`, `@FormParam` and `@BeanParam`). While swagger-core scans these annotations by default, the `@Parameter`  allows to define more details for the parameter..

In the OpenAPI Specification, this translates to the [Parameter Object](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#parameterObject).

The OpenAPI will pick up the `value()` of these annotations and use them as the parameter name, and based on the the annotation it will also set the parameter type.

An example of usage together with JAX-RS parameter annotation:

```java
public Response login(
           @Parameter(description = "The user name for login", required = true) @QueryParam("username") String username) { ... }
```

The output would be:

```js
/pet/{petId}:
    get:
      summary: Find pet by ID
      description: Returns a pet when 0 < ID <= 10.  ID > 10 or nonintegers will simulate API error conditions
      operationId: getPetById
      parameters:
      - name: username
        in: query
        description: The user name for login
        required: true
        schema:
          type: string
```

And an example of usage on its own:

```java
@Path("/subscription/{subscriptionId}")
public Response getSubscription(
           @Parameter(in = "path", name = "subscriptionId",
           			required = true, description = "parameter description",
           			allowEmptyValue = true, allowReserved = true,
           			schema = @Schema(
                                type = "string",
                                format = "uuid",
                                description = "the generated UUID")) String subscriptionId) { ... }
```

The output would be:

```js
/pet/{petId}:
    get:
      description: parameter description
      operationId: getSubscription
      parameters:
      - name: subscriptionId
        in: path
        description: the generated UUID
        required: true
        schema:
          type: string
          format: uuid
          description: the generated UUID
```

Multiple `@Parameter` annotations can also be used in `parameters` field of `@Operation` annotation; this can be handy in various scenarios, for example:

* Wanting to hide a parameter as it is defined and override it with a completely different definition.
* Describe a parameter that is used by a filter or another resource prior to reaching the JAX-RS implementation.
 

When defining parameters in `parameters` field of `@Operation` annotation, it's important to set `name` and `in` for OpenAPIS's definitions to be proper.

In the sample below we can see an Operation definition with several parameters.


```java
    @GET
    @Path("/")
    @Operation(operationId = "operationId",
            summary = "Operation Summary",
            description = "Operation Description",
            tags = {"Example Tag", "Second Tag"},
            externalDocs =
            @ExternalDocumentation(
                    description = "External documentation description",
                    url = "http://url.com"
            ),
            parameters = {
                    @Parameter(in = "path", name = "subscriptionId",
                            required = true, description = "parameter description",
                            allowEmptyValue = true, allowReserved = true,
                            schema = @Schema(
                                    type = "string",
                                    format = "uuid",
                                    description = "the generated UUID",
                                    readOnly = true)
                    )},
            responses = {
                    @ApiResponse(
                            responseCode = "200",
                            description = "voila!",
                            content = @Content(
                                    mediaType = "application/json",
                                    schema = @Schema(implementation = ResponsesResource.SampleResponseSchema.class)
                            )
                    ),
                    @ApiResponse(
                            responseCode = "default",
                            description = "boo",
                            content = @Content(
                                    mediaType = "*/*",
                                    schema = @Schema(implementation = ResponsesResource.GenericError.class)
                            )
                    )
            }
    )
    public Response getSummaryAndDescription() {
        return Response.ok().entity("ok").build();
    }
```

```js
openapi: 3.0.0
tags:
- name: Example Tag
  description: Example Tag
- name: Second Tag
  description: Second Tag
paths:
  /:
    get:
      tags:
      - Example Tag
      - Second Tag
      summary: Operation Summary
      description: Operation Description
      externalDocs:
        description: External documentation description
        url: http://url.com
      operationId: operationId
      parameters:
      - name: subscriptionId
        in: path
        description: parameter description
        required: true
        allowEmptyValue: true
        allowReserved: true
        schema:
          type: string
          description: the generated UUID
          format: uuid
          readOnly: true
      responses:
        200:
          description: voila!
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/SampleResponseSchema'
        default:
          description: boo
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/GenericError'
components:
  schemas:
    GenericError:
      type: object
    string:
      type: string
      description: the generated UUID
      format: uuid
      readOnly: true
    SampleResponseSchema:
      type: object
```

**For further details about this annotation, usage and edge cases, check out the [javadocs](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/Parameter.html).**


### [@Content](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/media/Content.html)


`@Content` can be used in `content` field of `@Parameter`, `RequestBody` and `ApiResponse` annotations, and matches related OpenAPI specification `content` property of `Parameter Object`, `Request Body Object` and `Response Object`, as in the example below.

```java
@ApiResponse(
    content = @Content(mediaType = "application/json",
            schema = @Schema(implementation = Pet.class)))
```

```js
responses:
  default:
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Pet'
  400:
    description: Invalid status value
```

## Schema Declaration

### [@Schema](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/media/Schema.html)

Swagger-core builds the schema definitions based on the references to them throughout the API introspection. The `@Schema` allows you to manipulate the meta data of a schema from a simple description or name change to a definition of polymorphism.

This translates to the [Schema Object](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#schema) in the OpenAPI Specification.

`@Schema` can be used to annotate directly a model bean:

```java
@Schema(name="DifferentModel", description="Sample model for the documentation")
class OriginalModel {...}
```

The output would be:

```js
 "DifferentModel": {
      "description": "Sample model for the documentation",
      .
      .
  }
```

And/Or a schema property:

```java
 @ApiModelProperty(description = "pet status in the store", allowableValues =  {"available","pending","sold"})
  public String getStatus() {
    return status;
  }
```

And/Or in the `schema` field of `@Parameter`, `@Header` or `@Content` annotations

```java
@ApiResponse(description = "Pets matching criteria",
                           content = @Content(schema = @Schema(implementation = Pet.class))
                   ),
```

**For further details about this annotation, usage and edge cases, check out the [javadocs](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/media/Schema.html).**

## OpenAPI Info, Contact, License

### [@Info](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/info/Info.html)

The `@Info` annotation adds general metadata properties for an OpenAPI definition - corresponding to the [Info](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#infoObject) object in the specification, as in the example below:

```java
@Info(
          title = "the title",
          version = "0.0",
          description = "My API",
          license = @License(name = "Apache 2.0", url = "http://foo.bar"),
          contact = @Contact(url = "http://gigantic-server.com", name = "Fred", email = "Fred@gigagantic-server.com")
  )
```

See the [javadoc](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/info/Info.html) for a complete list of supported properties.

### [@Contact](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/info/Contact.html)

The ``@Contact`` annotation adds contact properties to the ``@Info`` section of an OpenAPI definition - corresponding to the [Contact](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#contactObject) object in the specification, as in the example below:

```java
@Info(
          title = "the title",
          version = "0.0",
          description = "My API",
          license = @License(name = "Apache 2.0", url = "http://foo.bar"),
          contact = @Contact(url = "http://gigantic-server.com", name = "Fred", email = "Fred@gigagantic-server.com")
  )
```

See the [javadoc](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/info/Contact.html) for a list of supported properties.

### [@License](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/info/License.html)

The ``@License`` annotation adds license properties to the ``@Info`` section of an OpenAPI definition - corresponding to the [License](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#licenseObject) object in the specification. As in the example above:

```java
@Info(
          title = "the title",
          version = "0.0",
          description = "My API",
          license = @License(name = "Apache 2.0", url = "http://foo.bar"),
          contact = @Contact(url = "http://gigantic-server.com", name = "Fred", email = "Fred@gigagantic-server.com")
  )
```

See the [javadoc](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/info/License.html) for a list of supported properties.

### [@Extension](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/extensions/Extension.html)

The extension annotation allows adding  [vendor extensions](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#specificationExtensions) to an OpenAPI definition. 
Not supported in version 2.0.0-rc2, support is planned for next RC.

### [@ExtensionProperty](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/extensions/ExtensionProperty.html)

An individual property within an extension - see previous [@Extension](#extension) section for examples.

Not supported in version 2.0.0-rc2, support is planned for next RC.

## Security Definition

###  [@SecurityScheme](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/security/SecurityScheme.html)

Defines a security scheme that can be used by the operations. Supported schemes are HTTP authentication, an API key (either as a header or as a query parameter), OAuth2s common flows (implicit, password, application and access code) as defined in RFC6749, and OpenID Connect Discovery.

```java
@SecurityScheme(name = "myOauth2Security",
           type = "oauth2",
           in = "header",
           flows = @OAuthFlows(
                   implicit = @OAuthFlow(authorizationUrl = "http://url.com/auth",
                           scopes = @Scopes(name = "write:pets", description = "modify pets in your account"))))
   static class OAuth2SchemeOnClass { ... }
```

The output would be:
```js
components:
  securitySchemes:
    myOauth2Security:
      type: oauth2
      name: myOauth2Security
      in: header
      flows:
        implicit:
          authorizationUrl: http://url.com/auth
          scopes:
            name: write:pets
            description: modify pets in your account
```

**For further details about this annotation, usage and edge cases, check out the javadocs, [@SecurityScheme](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/security/SecurityScheme.html))**.

###  [@SecurityRequirement](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/security/SecurityRequirement.html)

Lists the required security schemes to execute this operation. The name used for each property MUST correspond to a security scheme declared in the Security Schemes under the Components Object.

Security Requirement Objects that contain multiple schemes require that all schemes MUST be satisfied for a request to be authorized. This enables support for scenarios where multiple query parameters or HTTP headers are required to convey security information.

When a list of Security Requirement Objects is defined on the Open API object or Operation Object, only one of Security Requirement Objects in the list needs to be satisfied to authorize the request.

`@SecurityRequirement` can be used to annotate the operation method, or multiple `@SecurityRequirement` can be defined in `securityRequirements` field of `@Operation`

```java
@SecurityScheme(name = "myOauth2Security",
        type = "oauth2",
        in = "header",
        flows = @OAuthFlows(
                implicit = @OAuthFlow(authorizationUrl = "http://url.com/auth",
                        scopes = @Scopes(name = "write:pets", description = "modify pets in your account"))))
static class SecurityRequirementOnClass {
    @Operation(description = "operation")
    @SecurityRequirement(name = "myOauth2Security", scopes = "write: read")
    @GET
    @Path("/")
    public Response getResponse(){
        return null;
    }
}
```

The output would be:
```js
openapi: 3.0.0
paths:
  /:
    get:
      description: operation
      operationId: getResponse
      responses:
        default:
          description: no description
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/Response'
      security:
      - myOauth2Security:
        - 'write: read'
components:
  schemas:
    Response:
      type: object
      properties:
        context:
          type: object
          additionalProperties: {}
        cancelled:
          type: boolean
        done:
          type: boolean
  securitySchemes:
    myOauth2Security:
      type: oauth2
      name: myOauth2Security
      in: header
      flows:
        implicit:
          authorizationUrl: http://url.com/auth
          scopes:
            name: write:pets
            description: modify pets in your account

```

**For further details about this annotation, usage and edge cases, check out the javadocs, [@SecurityRequirement](http://docs.swagger.io/swagger-core/v2.0.0-RC2/apidocs/index.html?io/swagger/oas/annotations/security/SecurityRequirement.html))**.

## Customising the Swagger Definition

If you for any reason want to customise the generated OpenAPI definition beyond what is possible with the annotations, you can provide the Swagger engine with a ReaderListener that provides the corresponding callbacks:

```java
public interface ReaderListener {

    /**
     * Called before the OpenAPI definition gets populated from scanned classes. Use this method to
     * pre-process the OpenAPI definition before it gets populated.
     *
     * @param reader the reader used to read annotations and build the OpenAPI definition
     * @param openAPI the initial OpenAPI definition
     */

    void beforeScan(Reader reader, OpenAPI openAPI);

    /**
     * Called after a OpenAPI definition has been populated from scanned classes. Use this method to
     * post-process OpenAPI definitions.
     *
     * @param reader the reader used to read annotations and build the OpenAPI definition
     * @param openAPI the configured OpenAPI definition
     */

    void afterScan(Reader reader, OpenAPI openAPI);
}
```

Any class found during resource scanning with this annotation will be instantiated and invoked correspondingly. For example the following class:

```java
public class BasePathModifier implements ReaderListener {
    void beforeScan(Reader reader, Swagger openAPI){}

    void afterScan(Reader reader, Swagger openAPI){
        openAPI.getInfo().setTitle(System.getProperty( "swagger.title", openAPI.getInfo().getTitle() ));
    }
}
```

Would allow you to override the title from a system-property.