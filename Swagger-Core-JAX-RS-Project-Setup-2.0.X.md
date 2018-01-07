# Swagger-Core JAX-RS Project Setup

**NOTE: swagger-core 2.0.X produces [OpenApi 3.0](https://github.com/OAI/OpenAPI-Specification/blob/3.0.1/versions/3.0.1.md) definition files. For more information, check out the [swagger-spec repository](https://github.com/swagger-api/swagger-spec).**

**NOTE: this page refers to `swagger-core 2.0.0-rc2` release candidate; there are non trivial changes in [`2.0`](https://github.com/swagger-api/swagger-core/tree/2.0) branch, wiki will be updated accordingly at next release/rc.**


In order to integrate the Swagger documentation in your application, you'd need to follow these three set up steps:

1. [Adding Swagger's dependencies to your project.](#adding-swaggers-dependencies-to-your-project)
2. [Hook Swagger into your JAX-RS application configuration.](#hooking-up-swagger-core-in-your-application)
3. [Configure Swagger.](#configure-swagger)

Once you finish the set up process, you can continue on to adding the [[annotations|Annotations-2.X]] to your code.

You can also [further customise](#customising-the-swagger-definition) the Swagger Definition.

You can check out the [sample application](https://github.com/swagger-api/swagger-samples/tree/2.0/java/java-jersey2-webxml-configfile) which is based on the package scanning configuration.

[Additional samples](https://github.com/swagger-api/swagger-samples/tree/2.0/java/) cover differents scenarios, environments and config/init option.

---

## Adding Swagger's Dependencies to your Project
Swagger uses maven for build and deployment and its artifacts are available at Maven Central. You can use the maven dependencies with any dependency management system that supports maven dependencies such as Maven, Ivy and Gradle.

### Adding the dependencies to your application

At the time of writing this document, Swagger 2.0.0-rc1 is the latest release candidate, which will be used in the examples in this document. It can be assumed that future versions will be attached in a similar manner. Should the behavior change, the document will be updated accordingly. The latest Swagger-Core version can be found here - https://github.com/swagger-api/swagger-core#compatibility .

Projects that cannot utilize maven's dependencies would need to add the dependencies manually. Since those may change from version to version, the list of dependencies will not be documented here. Instead, it is advised that you clone the swagger-core repository, go to the directory of the relevant module (artifact) and run `mvn dependency:list`. That would give you a list of dependencies required by swagger-core which you would have to include manually in your application. Keep in mind this requires you to have maven installed but it does not require you to use maven for your project.

Use the following maven dependency:
```xml
<dependency>
  <groupId>io.swagger</groupId>
  <artifactId>swagger-jaxrs2</artifactId>
  <version>2.0.0-rc1</version>
</dependency>
```

---

## Hooking up Swagger-Core in your Application (Jersey 2.X)

Swagger-core exposes a JAX-RS resource and (alternatively) a Servlet to generate and serve the Swagger API documentation. In this section we'll explore the various methods of hooking these components with your application to start serving your documentation.

A successful hook-up will give you access to Swagger's `/openapi.json` or `/openapi.json` (and/or alternate endpoints depending on configuration). It does not mean the Swagger definition will be populated, and you may need to follow the Swagger Configuration step as well.

In order to integrate swagger-core with your application, follow the instructions provided based on the way you configured Jersey in your application. Only one of these methods should apply for your application. 

- [Using Jersey 2 container Servlet or Filter (with web.xml)](#using-jersey-2-container-servlet-or-filter-with-webxml)
    - [Configuration file](#configuration-file)
    - [Package scanning / Concrete class selection](#package-scanning--concrete-class-selection)
    - [Using a custom Application subclass](#using-a-custom-application-subclass)
- [Using OpenApiServlet (with web.xml)](#using-openapiservlet-with-webxml)

<hr>

Please note that adding `io.swagger.jaxrs2.integration.resources` to Jersey 2 container servlet/filter `jersey.config.server.provider.packages` init param is by itself sufficient to integrate Swagger and have it scan and expose resolved spec. (in `servlet-context-path/openApi.json` or `servlet-context-path/openApi.yaml`). Continue reading for configuration details  


### Using Jersey 2 container Servlet or Filter (with web.xml)
When you use Jersey's `ServletContainer` servlet, you can either configure it using the web.xml directly or use a custom Application subclass. Follow the instructions below based on the configuration you use in your application.

- [Configuration file](#configuration-file)
- [Package scanning / Concrete class selection](#package-scanning--concrete-class-selection)
- [Using a custom Application subclass](#using-a-custom-application-subclass)

<hr>

#### Configuration file

Probably the simplest and more powerful mechanism to hook and configure Swagger with your application is using a configuration file in YAML or JSON format.

You can either provide the location of such file as an init param of your Jersey 2 container servlet/filter (or own servlet), or rely on swagger scanning _known locations_
for such file; in the latter case, adding the file and adding `io.swagger.jaxrs2.integration.resources` to jersey packages is sufficient to setup a fully configured swagger integration.

Please see [Configure Swagger](#configure-swagger) for details about supported configuration properties.

##### config file known locations

If you're defining it as a servlet:
```xml
    <servlet>
      <servlet-name>jersey</servlet-name>
      <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
      <init-param>
        <param-name>jersey.config.server.provider.packages</param-name>
        <param-value>
            io.swagger.jaxrs2.integration.resources,
            {your.application.packages}
        </param-value>
      </init-param>
      <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>jersey</servlet-name>
        <url-pattern>/api/*</url-pattern>
    </servlet-mapping>
```

And if as a filter:
```xml
    <filter>
        <filter-name>jersey</filter-name>
        <filter-class>org.glassfish.jersey.servlet.ServletContainer</filter-class>
        <init-param>
            <param-name>jersey.config.server.provider.packages</param-name>
            <param-value>
                io.swagger.jaxrs2.integration.resources,
                {your.application.packages}
            </param-value>
        </init-param>
        <!-- param below necessary in Servlet 2.x envs, see https://jersey.github.io/documentation/latest/deployment.html#d0e3419 -->
        <init-param>
          <param-name>jersey.config.servlet.filter.contextPath</param-name>
          <param-value>/api</param-value>
        </init-param>        
    </filter>


    <filter-mapping>
        <filter-name>jersey</filter-name>
        <url-pattern>/api/*</url-pattern>
    </filter-mapping>
```

By adding a file named `openapi-configuration.json` or `openapi-configuration.yaml` to one of the following locations, such file will be loaded by swagger, and used to resolve the resources to read, along with additional configuration.

* classpath (`openapi-configuration.json` or `openapi-configuration.yaml`)
* file `WEB-INF/openapi-configuration.yaml`
* file `WEB-INF/openapi-configuration.json`
* file `WEB-INF/openapi-configuration.yaml` in root
* file `WEB-INF/openapi-configuration.json` in root

Alternatively you can provide an implementation of `io.swagger.oas.integration.api.OpenAPIConfigBuilder` returning a configuration instance, adding the following file to your `META-INF/services` directory, using standard Java service loader mechanism. 

File: `META-INF/services/io.swagger.oas.integration.api.OpenAPIConfigBuilder`:

```
foo.bar.YourBuilderImplementationClass
```

**You can now proceed to the next section - [Configure Swagger](#configure-swagger).**

<hr>


##### config file location as init param

You can also provide the file location and name as an init param.

 If you're defining it as a servlet:
 ```xml
     <servlet>
       <servlet-name>jersey</servlet-name>
       <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
       <init-param>
         <param-name>jersey.config.server.provider.packages</param-name>
         <param-value>
             io.swagger.jaxrs2.integration.resources,
             {your.application.packages}
         </param-value>
       </init-param>
        <init-param>
          <param-name>openApi.configuration.location</param-name>
          <param-value>/foo/bar/your-openapi-configuration.json</param-value>
        </init-param>       
       <load-on-startup>1</load-on-startup>
     </servlet>
 
     <servlet-mapping>
         <servlet-name>jersey</servlet-name>
         <url-pattern>/api/*</url-pattern>
     </servlet-mapping>
 ```
 
 And if as a filter:
 ```xml
     <filter>
         <filter-name>jersey</filter-name>
         <filter-class>org.glassfish.jersey.servlet.ServletContainer</filter-class>
         <init-param>
             <param-name>jersey.config.server.provider.packages</param-name>
             <param-value>
                 io.swagger.jaxrs2.integration.resources,
                 {your.application.packages}
             </param-value>
         </init-param>
        <init-param>
          <param-name>openApi.configuration.location</param-name>
          <param-value>/foo/bar/your-openapi-configuration.json</param-value>
        </init-param>                
         <!-- param below necessary in Servlet 2.x envs, see https://jersey.github.io/documentation/latest/deployment.html#d0e3419 -->
         <init-param>
           <param-name>jersey.config.servlet.filter.contextPath</param-name>
           <param-value>/api</param-value>
         </init-param>        
     </filter>
 
 
     <filter-mapping>
         <filter-name>jersey</filter-name>
         <url-pattern>/api/*</url-pattern>
     </filter-mapping>
 ```


**You can now proceed to the next section - [Configure Swagger](#configure-swagger).**

<hr>


#### Package scanning / Concrete class selection

In both cases, you can use `<init-param/>` to set which packages or classes Jersey should scan/load when it starts. This is where you'd define your own packages and/or classes.

To hook Swagger into your application, you need to add the some of Swagger's packages and classes.

##### Package scanning
If you're defining it as a servlet:
```xml
    <servlet>
      <servlet-name>jersey</servlet-name>
      <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
      <init-param>
        <param-name>jersey.config.server.provider.packages</param-name>
        <param-value>
            io.swagger.jaxrs2.integration.resources,
            {your.application.packages}
        </param-value>
      </init-param>
      <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>jersey</servlet-name>
        <url-pattern>/api/*</url-pattern>
    </servlet-mapping>
```

And if as a filter:
```xml
    <filter>
        <filter-name>jersey</filter-name>
        <filter-class>org.glassfish.jersey.servlet.ServletContainer</filter-class>
        <init-param>
            <param-name>jersey.config.server.provider.packages</param-name>
            <param-value>
                io.swagger.jaxrs2.integration.resources,
                {your.application.packages}
            </param-value>
        </init-param>
        <!-- param below necessary in Servlet 2.x envs, see https://jersey.github.io/documentation/latest/deployment.html#d0e3419 -->
        <init-param>
          <param-name>jersey.config.servlet.filter.contextPath</param-name>
          <param-value>/api</param-value>
        </init-param>        
    </filter>


    <filter-mapping>
        <filter-name>jersey</filter-name>
        <url-pattern>/api/*</url-pattern>
    </filter-mapping>
```

You can also use swagger specific init param in a similar way, e.g to scan a subset of the APIs:

```xml
    <servlet>
      <servlet-name>jersey</servlet-name>
      <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
      <init-param>
        <param-name>jersey.config.server.provider.packages</param-name>
        <param-value>
            io.swagger.jaxrs2.integration.resources,
            {your.application.packages}
        </param-value>
      </init-param>
      <init-param>
        <param-name>openApi.configuration.resourcePackages</param-name>
        <param-value>            
            {your.application.packages.subset}
        </param-value>
      </init-param>      
      <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>jersey</servlet-name>
        <url-pattern>/api/*</url-pattern>
    </servlet-mapping>
```


**You can now proceed to the next section - [Configure Swagger](#configure-swagger).**

<hr>

##### Concrete class selection
If you're defining it as a servlet:
```xml
    <servlet>
        <servlet-name>jersey</servlet-name>
        <servlet-class>org.glassfish.jersey.servlet.ServletContainer</servlet-class>
        <init-param>
            <param-name>jersey.config.server.provider.classnames</param-name>
            <param-value>
                io.swagger.jaxrs2.integration.resources.OpenApiResource,
                {your.application.classes}
            </param-value>
        </init-param>
    </servlet>


    <servlet-mapping>
        <servlet-name>jersey</servlet-name>
        <url-pattern>/api/*</url-pattern>
    </servlet-mapping>
```

And if as a filter:
```xml
    <filter>
        <filter-name>jersey</filter-name>
        <filter-class>org.glassfish.jersey.servlet.ServletContainer</filter-class>
        <init-param>
            <param-name>jersey.config.server.provider.classnames</param-name>
            <param-value>
                io.swagger.jaxrs2.integration.resources.OpenApiResource,
                {your.application.classes}
            </param-value>
        </init-param>
        <!-- param below necessary in Servlet 2.x envs, see https://jersey.github.io/documentation/latest/deployment.html#d0e3419 -->
        <init-param>
          <param-name>jersey.config.servlet.filter.contextPath</param-name>
          <param-value>/api</param-value>
        </init-param>
    </filter>


    <filter-mapping>
        <filter-name>jersey</filter-name>
        <url-pattern>/api/*</url-pattern>
    </filter-mapping>
```

A few things to note:

1. `{your.application.packages}`, `{your.application.classes}` should be replaced by the package(s) or classes of your application, respectively.
2. The mapping of either servlet or filter depends on your own needs. The above is just an example.

**You can now proceed to the next section - [Configure Swagger](#configure-swagger).**

<hr>

#### Using a custom `Application` subclass

When using a custom `Application` subclass, you would need to add swagger-core's providers to the set up process. For example:

```java
public class SampleApplication extends Application {
    @Override
    public Set<Class<?>> getClasses() {
        Set<Class<?>> resources = new HashSet();

        //resources.add(FirstResource.class);
        //resources.add(SecondResource.class);
        //...

        resources.add(io.swagger.jaxrs2.integration.resources.OpenApiResource.class);
        
        return resources;
    }
}
```

The commented part is where you'd add your own application's resources and providers.

**You can now proceed to the next section - [Configure Swagger](#configure-swagger).**

### Using OpenApiServlet (with web.xml)

You can also use provided `io.swagger.jaxrs2.integration.OpenApiServlet` configuring it in the same way detailed above for Jersey 2 container Servlet

```xml
  <servlet>
    <!-- use OpenApi servlet to serve spec -->
    <servlet-name>OpenApi</servlet-name>
    <servlet-class>io.swagger.jaxrs2.integration.OpenApiServlet</servlet-class>

<!-- alternatively specify resource package
    <init-param>
      <param-name>openApi.configuration.resourcePackages</param-name>
      <param-value>com.fasterxml.jackson.jaxrs.json,io.swagger.sample.resource</param-value>
    </init-param>
-->
<!-- alternatively specify configuration file location
    <init-param>
      <param-name>openApi.configuration.location</param-name>
      <param-value>/openapi-configuration.json</param-value>
    </init-param>
-->
    <!-- alternatively include a file openapi-configuration.json or openapi-configuration.yaml in classpath -->

    <load-on-startup>2</load-on-startup>
  </servlet>

  <servlet-mapping>
    <servlet-name>OpenApi</servlet-name>
    <url-pattern>/openapi/*</url-pattern>
  </servlet-mapping>
```

---

## Configure Swagger

The final step is to configure Swagger. This allows e.g to define resources to scan, metadata to be merged with resolved spec, serialization and so on.

The following properties are supported, and can be represented/provided in different ways, as detailed below.

Property | Data type | Equivalent init param
--- | --- | ---
`resourcePackages` | Set / Comma separated string | `openApi.configuration.resourcePackages`

set of resources packages  to be scanned for resources; alternatively in a jersey environment, init param `jersey.config.server.provider.packages` is also recognized

---

Property | Data type | Equivalent init param
--- | --- | ---
`resourceClasses` | Set / Comma separated string | `openApi.configuration.resourceClasses`

set of resources classes to be resolved; alternatively in a jersey environment, init param `jersey.config.server.provider.classnames` is also recognized

---

Property | Data type | Equivalent init param
--- | --- | ---
`openAPI` | Open API |

Open API instance (e.g in json, yaml or java format) that will be merged with the resolved spec. Typically used to add Info section, or any other meta data.

---

Property | Data type | Equivalent init param
--- | --- | ---
`prettyPrint` | true/false | `openApi.configuration.prettyPrint`

turns pretty printed spec on / off

---

Property | Data type | Equivalent init param
--- | --- | ---
`ignoredRoutes` | Set / Comma separated string |

set of routes which will be ignored while resolving 

---

Property | Data type | Equivalent init param
--- | --- | ---
`cacheTTL` | Long | `openApi.configuration.cacheTTL`

resolved spec cache Time to live in milliseconds, default to `-1` which means forever, set to 0 to disable cache 

---

Property | Data type | Equivalent init param
--- | --- | ---
`filterClass` | String | `openApi.configuration.filterClass`

custom implementation of `io.swagger.core.filter.OpenAPISpecFilter`, invoked after resolving the spec to filter out or modify parts of the spec. 

---

Property | Data type | Equivalent init param
--- | --- | ---
`readerClass` | String | `openApi.configuration.readerClass`

custom implementation of `io.swagger.oas.integration.api.OpenApiReader`

---

Property | Data type | Equivalent init param
--- | --- | ---
`scannerClass` | String | `openApi.configuration.scannerClass`

custom implementation of `io.swagger.oas.integration.api.OpenApiScanner`

### Configuration file example

```json
{
    "resourcePackages": [
        "io.swagger.sample.resource"
    ],
    "prettyPrint" : true,
    "openAPI": {
        "info": {
            "version": "1.0",
            "title": "Swagger Pet Sample App",
            "description": "This is a sample server Petstore server.  You can find out more about Swagger at [http://swagger.io](http://swagger.io) or on [irc.freenode.net, #swagger](http://swagger.io/irc/).  For this sample, you can use the api key `special-key` to test the authorization filters.",
            "termsOfService": "http://swagger.io/terms/",
            "contact": {
                "email": "apiteam@swagger.io"
            },
            "license": {
                "name": "Apache 2.0",
                "url": "http://www.apache.org/licenses/LICENSE-2.0.html"
            }
        }
    }
}

```

### Init params example

```xml
  <servlet>
    ...
    <init-param>
      <param-name>openApi.configuration.resourceClasses</param-name>
      <param-value>io.swagger.sample.resource.PetResource,io.swagger.sample.resource.UserResource</param-value>
    </init-param>
    <init-param>
      <param-name>openApi.configuration.prettyPrint</param-name>
      <param-value>true</param-value>
    </init-param>
    ...
  </servlet>
  ```

### Custom code initializer, e.g. in custom servlet, listener, context initializer, etc

```java
public class Bootstrap extends HttpServlet {
  @Override
  public void init(ServletConfig config) throws ServletException {
      
    OpenAPI oas = new OpenAPI();
    Info info = new Info()
      .title("Swagger Sample App")
      .description("This is a sample server Petstore server.  You can find out more about Swagger " + 
        "at [http://swagger.io](http://swagger.io) or on [irc.freenode.net, #swagger](http://swagger.io/irc/).  For this sample, " +
        "you can use the api key `special-key` to test the authorization filters.")
      .termsOfService("http://swagger.io/terms/")
      .contact(new Contact()
        .email("apiteam@swagger.io"))
      .license(new License()
        .name("Apache 2.0")
        .url("http://www.apache.org/licenses/LICENSE-2.0.html"));

    oas.info(info);
    SwaggerConfiguration oasConfig = new SwaggerConfiguration()
            .openAPI(oas)
            .resourcePackages(Stream.of("io.swagger.sample.resource").collect(Collectors.toSet()));

    try {
      new JaxrsOpenApiContextBuilder()
              .servletConfig(config)
              .openApiConfiguration(oasConfig)
              .buildContext(true);
    } catch (OpenApiConfigurationException e) {
      throw new ServletException(e.getMessage(), e);
    }
    
        // or
    /*
        try {
          new XmlWebOpenApiContext().servletConfig(config).openApiConfiguration(oasConfig).init();
        } catch (OpenApiConfigurationException e) {
          e.printStackTrace();
        }
    */
  }
}
```

---

## What's Next?

Now that you have everything hooked up, don't forget to add some [Annotations](Annotations-2.X) to your resources, so that those are added to your API definition.

**Note**: swagger-jaxrs2 reader engine includes by default also methods of scanned resources which are not annotated with @Operation, 
 as long as a jax-rs @Path is defined at class and/or method level, together with the http method annotation (@GET, @POST, etc).
 
This behaviour is controlled by configuration property `scanAllResources` which defaults to true. By setting this flag to 
false only `Operation` annotated methods are considered.

---

## Customising the Swagger Definition

* TODO filter
* TODO config
* TODO reader/resolver extension - provide own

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