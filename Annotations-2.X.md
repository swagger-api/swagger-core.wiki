# Open API Specification Annotations

In order to generate the OpenAPI documentation, our -core offers a set of annotations to declare and manipulate the output. The core output is compliant with [OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md). A user is not required to be familiar with the full aspects of the OpenAPI Specification in order to use it, but as a reference it may answer a few questions regarding the generated output.  

The Annotations reader only reads methods considering 3 aspects, 1. having a ``@Path`` in the method or class, 2. Having an ``@Operation`` Annotation in the method, 3. the method needs a HTTP Method, e.g. ``@GET``, ``@POST``, ``@PUT``.

This page introduces the annotations provided by swagger-core. They are grouped into three - the annotation to declare the resource, the set of annotations to declare an operation, and the set of annotations that declare API models.

The documentation for each annotation is meant as an overview of its usage. Each annotation also has links to its javadocs (both on the header and at the end of the overview). The javadocs provide you with additional information about each annotation, especially dealing with some edge cases.

At the very least:

`@javax.ws.rs.Path` is required at class level (since v1.5.8) to have Swagger scan root resoure, in compliance with JAX-RS spec.

Servlets require `@Parameters` to define the method parameters whereas JAX-RS based application can utilize the basic `@XxxxParam` annotations (`@QueryParam`, `@PathParam`...).

Table of contents:
* [Quick Annotation Overview](#quick-annotation-overview)
* [Operation Declaration](#operation-declaration)
* [Security Annotation Overview](#security-annotation-overview)
* [Model Declaration](#model-declaration)

**For your convenience, the [javadocs](http://docs.swagger.io/swagger-core/current/apidocs) are available as well.**

## Quick Annotation Overview

Name | Description
--- | ---
[@Operation](#operation) | Describes an operation or typically a HTTP method against a specific path.
[@RequestBody](#requestbody) | Represents the body of the request in each Operation
[@ApiResponse](#apiresponse) | Represents the response of the Operation method
[@Callback](#callback) | Describes a set of requests
[@Parameter](#parameter) | Represents a single parameter in an OpenAPI Operation.
[@Link](#link) | Represents a possible design-time link for a response.
[@LinkParameters](#linkparameters) | Link Description
[@Content](#content) | Provides schema and examples for a particular media type.
[@Schema](#schema) |  Allows the definition of input and output data

Name | Description
--- | ---
[@Info](#info) | General metadata for a Swagger definition
[@Contact](#contact) | Properties to describe the contact person for a Swagger definition
[@License](#license) | Properties to describe the license for a Swagger definition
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

### [@Operation](https://github.com/OAI/OpenAPI-Specification/blob/OpenAPI.next/versions/3.0.md#operationObject)

The `@Operation` is used to declare a single operation. An operation is considered a unique combination of a path and a HTTP method.

A JAX-RS usage would be:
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

The `summary` of the annotation is a short description on the API. Since this is displayed in the list of operations in Swagger-UI and the location is limited in size, this should be kept short (preferably shorter than 120 characters). The `description` allows you to give significantly more details about the operations. `response` is the return type of the method. Notice that the actual method declaration returns a `Response` but that is a general-purpose JAX-RS class and not the actual response sent to the user. If the returned object is the actual result, it can be used directly instead of declaring it in the annotation. Since we want to return a list of pets, we declare that using the `responseContainer`. Keep in mind that Java has type erasure, so using generics in the return type may not be parsed properly, and the `response` should be used directly. The `@GET` JAX-RS annotation will be used as the (HTTP) `method` field of the operation, and the `@Path` would tell us the path of the operation (operations are grouped under the same path, one for each HTTP method used).

The output would be:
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

**For further details about this annotation, usage and edge cases, check out the [javadocs](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiOperation.html).**

### [@RequestBody](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/RequestBody.html)

Describes a single request body.

If there's a Parameter with no JAX-RS annotation (``@QueryParam``, ``@HeaderParam``, ``@BeanParam``),it automatically adds the parameter as a request body.This happens only when the http method is associated with the ``@PUT`` or ``@POST`` verb.

If there's more than one parameter without annotations, like the case mentioned above, it only takes the first one as a RequestBody, the others are just excluded from RequestBody or Parameters.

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

We can add more information about the request body with the ``@RequestBody`` annotation like this example:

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

The ``@RequestBody`` might be affected by the ``@Consumes`` annotation, for every type described in this annotation there will be a mediaType associated in the RequestBody content.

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

**For further details about this annotation, usage and edge cases, check out the, [javadocs](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/RequestBody.html))**.

### [@ApiResponse](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiResponse.html)

It's a common practice to return errors (or other success messages) using HTTP status codes. While the general return type of an operation is defined in the [@Operation](#operation), the rest of the return codes should be described using these annotations.

The ``@ApiResponse`` describes a concrete possible response. It cannot be used directly on the method or class/interface and needs to be included in the array value of responses inside the ``@Operation`` Annotation (whether there's one response or more).

If the response is accompanied with a body, the body model can be described as well (one model per response).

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

In swagger-core 1.5.X, you can also add description of response headers as seen in the example above.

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



**For further details about this annotation, usage and edge cases, check out the javadocs, [@ApiResponse](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiResponse.html))**.

### [@Callback](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Callback.html)

A map of possible out-of band callbacks related to the parent operation. Each value in the map is a Path Item Object that describes a set of requests that may be initiated by the API provider and the expected responses. The key value used to identify the callback object is an expression, evaluated at runtime, that identifies a URL to use for the callback operation.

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

**For further details about this annotation, usage and edge cases, check out the javadocs, [@Callback](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Callback.html))**.

### [@Parameter](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Parameter.html)

In the previous version of the Annotations we could see two scenarios and two group of Parameters related with Annotations as well, the first one was the ``@ApiParam``, the other was the ``@ApiImplicitParam``.

You can declare inside the methods with the ``@Parameter`` annotations, it extracts implicitly from the JAX-RS annotations (`@PathParam`, `@QueryParam`, `@HeaderParam`, `@FormParam` and in JAX-RS 2, `@BeanParam`). While swagger-core scans these annotations by default, the `@Parameter` can be used to add more details on the parameters or change the values as they are read from the code.

In the OpenAPI Specification, this translates to the [Parameter Object](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#parameterObject).

The OpenAPI will pick up the `value()` of these annotations and use them as the parameter name, and based on the the annotation it will also set the parameter type.

```java
public Response getPetById(
           @Parameter(description = "ID of pet that needs to be fetched", required = true)
           @PathParam("petId") Long petId) { ... }
```

Here we have two parameters. The first, `username` which is a part of the path. The second is the body, in this case a User object. Note that both parameters have the `required` property set to `true`. For the ``@PathParam``, this is redundant as it is mandatory by default and cannot be overridden.

The output would be:

```js
/pet/{petId}:
    get:
      summary: Find pet by ID
      description: Returns a pet when 0 < ID <= 10.  ID > 10 or nonintegers will simulate API error conditions
      operationId: getPetById
      parameters:
      - name: petId
        in: path
        description: ID of pet that needs to be fetched
        required: true
        schema:
          type: integer
          format: int64
```

**For further details about this annotation, usage and edge cases, check out the [javadocs](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Parameter.html).**

### Parameters

You may wish you describe operation parameters manually. This can be for various reasons, for example:
* Using Servlets which do not use JAX-RS annotations.
* Wanting to hide a parameter as it is defined and override it with a completely different definition.
* Describe a parameter that is used by a filter or another resource prior to reaching the JAX-RS implementation.

Since there can be several parameters to be included, the `@Parameters` allows for multiple `@Parameter` definitions.

In the OpenAPI Specification, these translate to the [Parameter Object](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#parameterObject).

When defining parameters implicitly, it's important to set `name`, `dataType` and `paramType` for Swagger's definitions to be proper.

```java
@Operation(
               operationId = "subscribe",
               description = "subscribes a client to updates relevant to the requestor's account, as " +
                       "identified by the input token.  The supplied url will be used as the delivery address for response payloads",
               parameters = {
                       @Parameter(in = "path", name = "subscriptionId", required = true,
                               schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class), style = "simple"),
                       @Parameter(in = "query", name = "formId", required = true,
                               schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class)),
                       @Parameter(in = "query", name = "explodeFalse", required = true, explode = Explode.FALSE,
                               schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class)),
                       @Parameter(in = "query", name = "explodeTrue", required = true, explode = Explode.TRUE,
                               schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class)),
                       @Parameter(in = "query", name = "explodeAvoiding", required = true, explode = Explode.TRUE,
                               schema = @Schema(
                                       type = "int",
                                       format = "id",
                                       description = "the generated id",
                                       readOnly = true
                               ))
               })
               public Response subscribe(...) { ... }
```

In the above sample we can see a Servlet definition with several parameters. The 'dataType' can be either a primitive or a class name. The 'paramType' can be any of the parameter types that are supported by Swagger (refer to the javadocs or the spec for further details).

```js
/test:
    post:
      description: subscribes a client to updates relevant to the requestor
      operationId: subscribe
parameters:
     - name: subscriptionId
       in: path
       required: true
       style: simple
     - name: formId
       in: query
       required: true
     - name: explodeFalse
       in: query
       required: true
       explode: false
     - name: explodeTrue
       in: query
       required: true
       explode: true
     - name: explodeAvoiding
       in: query
       required: true
       schema:
         type: int
         description: the generated id
         format: id
         readOnly: true
```

**For further details about this annotation, usage and edge cases, check out the javadocs ([@Parameter](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Parameter.html), [@Parameters](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Parameters.html))**.

### [@Content](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Content.html)

The content  object is a container and it provides schema and examples for a particular media type.

At its basic functionality, you an use `@Content` in several parts:
```java
@ApiResponse(
    content = @Content(mediaType = "application/json",
            schema = @Schema(implementation = Pet.class)))
```

The output would be something like that:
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

## Model Declaration

### [@Schema](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Schema.html)

Swagger-core builds the model definitions based on the references to them throughout the API introspection. The ``@Schema`` allows you to manipulate the meta data of a model from a simple description or name change to a definition of polymorphism.
The ``Schema`` Object allows the definition of input and output data types. These types can be objects, but also primitives and arrays. This object is an extended subset of the JSON Schema Specification.

This translates to the [Schema Object](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#schema) in the OpenAPI Specification.

At its basic functionality, you an use ``@Schema`` to change the name of the model and add a description to it, it can be builded in two ways, the manual one:

```java
public SimpleResponse getSimpleResponseWithParameters(
               @Schema(
                       description = "a GUID for the user in uuid-v4 format",
                       required = true,
                       format = "uuid",
               @QueryParam("id") String id,
               @HeaderParam("x-authorized-by")) String[] auth) {
           ...
       }
```

The output would be something like that:

```js
parameters:
     - name: id
       in: query
       schema:
         type: string
         description: a GUID for the user in uuid-v4 format
         format: uuid
```

And the extracted one with the ``ModelConverters``, it generates a simple reference to the schemas added to the components of the ``OpenAPI``:

```java
@ApiResponse(description = "Pets matching criteria",
                           content = @Content(schema = @Schema(implementation = Pet.class))
                   ),
```

The output would be something like that:
```js
responses:
        default:
          description: Pets matching criteria
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Pet'
```

## OpenAPI Info, Contact, License

### [@Info](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Info.html)

The @Info annotation adds general metadata properties for a Swagger definition - corresponding to the [Info](http://swagger.io/specification#infoObject) object in the specification. As in the example above:

```java
@Info(
          title = "the title",
          version = "0.0",
          description = "My API",
          license = @License(name = "Apache 2.0", url = "http://foo.bar"),
          contact = @Contact(url = "http://gigantic-server.com", name = "Fred", email = "Fred@gigagantic-server.com")
  )
```

See the [javadoc](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Info.html) for a complete list of supported properties.

### [@Contact](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Contact.html)

The ``@Contact`` annotation adds contact properties to the ``@Info`` section of an OpenAPI definition - corresponding to the [Contact](http://swagger.io/specification#contactObject) object in the specification. As in the example above:

```java
@Info(
          title = "the title",
          version = "0.0",
          description = "My API",
          license = @License(name = "Apache 2.0", url = "http://foo.bar"),
          contact = @Contact(url = "http://gigantic-server.com", name = "Fred", email = "Fred@gigagantic-server.com")
  )
```

See the [javadoc](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Contact.html) for a list of supported properties.

### [@License](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/License.html)

The ``@License`` annotation adds license properties to the ``@Info`` section of an OpenAPI definition - corresponding to the [License](http://swagger.io/specification#licenseObject) object in the specification. As in the example above:

```java
@Info(
          title = "the title",
          version = "0.0",
          description = "My API",
          license = @License(name = "Apache 2.0", url = "http://foo.bar"),
          contact = @Contact(url = "http://gigantic-server.com", name = "Fred", email = "Fred@gigagantic-server.com")
  )
```

See the [javadoc](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/License.html) for a list of supported properties.

### [@Extension](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Extension.html)

The extension annotation allows for adding of [extension properties](http://swagger.io/specification#vendorExtensions) to an OpenAPI definition. It is currently supported within the ``@Operation``, ``@Info`` and ``@Tag`` annotations. There are two ways to use it:

```java
...
   extensions = {
       @Extension(properties = {
           @ExtensionProperty(name = "test1", value = "value1"),
           @ExtensionProperty(name = "test2", value = "value2")
       })
    }
...
```

which will result in the following json:

```js
...
   "x-test1" : "value1",
   "x-test2" : "value2"
...
```

The property name will automatically be prefixed with "x-" if it is not done so explicitly in the annotation.

Alternatively you can name the extension:

```java
...
   extensions = {
       @Extension( name = "my-extension", properties = {
           @ExtensionProperty(name = "test1", value = "value1"),
           @ExtensionProperty(name = "test2", value = "value2")
       })
    }
...
```

which will result in the following json:

```js
...
   "x-my-extension" : {
      "test1" : "value1",
      "test2" : "value2"
   }
...
```

which wraps the contained extension properties in a JSON object.

### [@ExtensionProperty](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ExtensionProperty.html)

An individual property within an extension - see previous [@Extension](#extension) section for examples.

## Security Definition

###  [@SecurityScheme](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/SecurityScheme.html)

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

**For further details about this annotation, usage and edge cases, check out the javadocs, [@SecurityScheme](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/SecurityScheme.html))**.

###  [@SecurityRequirement](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/SecurityRequirement.html)

Lists the required security schemes to execute this operation. The name used for each property MUST correspond to a security scheme declared in the Security Schemes under the Components Object.

Security Requirement Objects that contain multiple schemes require that all schemes MUST be satisfied for a request to be authorized. This enables support for scenarios where multiple query parameters or HTTP headers are required to convey security information.

When a list of Security Requirement Objects is defined on the Open API object or Operation Object, only one of Security Requirement Objects in the list needs to be satisfied to authorize the request.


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

**For further details about this annotation, usage and edge cases, check out the javadocs, [@SecurityScheme](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/SecurityRequirement.html))**.
