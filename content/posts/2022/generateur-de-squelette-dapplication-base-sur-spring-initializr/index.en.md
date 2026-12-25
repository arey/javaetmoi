---
author: Antoine Rey
categories:
  - experience-report
  - spring
date: "2022-07-03T12:25:17+00:00"
toc: true
thumbnail: logo-spring-boot.png
usePageBundles: true
summary: |-
  In a **large company**, **business application development** has to comply with the **rules** in force:
  development standards, security standards, quality gate, restricted technical stack, integration with the software factory...<br>
  There are many ways to speed up **starting a new Java application**: using Low Code tools such as
  [Palmyra](https://www.vermeg.com/fr/produit-palmyra/), application skeleton generators such as [JHipster](https://www.jhipster.tech/),
  blank applications available for each category of app (e.g. batch, web), copying/pasting/pruning a reference application,
  a getting started guide in wiki form...
  Each technique has its pros and cons. But some of them do not cover all the rules mentioned above.<br>
  To **speed up the development** of a new application, my goal was to generate a **minimalist application skeleton**
  whose generated code is fully under control, with **dependencies picked a la carte** by the tech lead.
  They are then free to rework the generated code to put the application's target architecture in place,
  for example by choosing to go for a hexagonal architecture.
  
  I relied on the backend code that runs the [https://start.spring.io/](https://start.spring.io/) website, well known to Spring Boot developers:
  the **[Spring Initializr](https://github.com/spring-io/initializr)** project, designed and mostly maintained by Stéphane Nicoll.
  Lightweight, written in Java, based on Spring Boot and documented, this project was designed to be customizable and extensible.
  That made it an excellent candidate.<br>
  The first version of this generator, developed in a few days, allowed me to generate:
  
  - the configuration of the company's Spring Boot foundation
  - the logger configuration that standardizes logs in JSON format
  - the security of the REST APIs with Spring Security, OpenID Connect and the company SSO
  - the controllers and DTOs of a REST API from an OpenAPI 3 specification
  - the Dockerfile and the CI/CD pipeline configuration
tags:
  - openapi
  - spring-boot
  - spring-initializr
title: Application skeleton generator based on Spring Initializr
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2022/07/application-skeleton-generator-based-on-spring-initializr/

---
In a **large company**, **business application development** has to comply with the **rules** in force:
development standards, security standards, quality gate, restricted technical stack, integration with the software factory...  
There are many ways to speed up **starting a new Java application**: using Low Code tools such as
[Palmyra](https://www.vermeg.com/fr/produit-palmyra/), application skeleton generators such as [JHipster](https://www.jhipster.tech/),
blank applications available for each category of app (e.g. batch, web), copying/pasting/pruning a reference application,
a getting started guide in wiki form...
Each technique has its pros and cons. But some of them do not cover all the rules mentioned above.  
To **speed up the development** of a new application, my goal was to generate a **minimalist application skeleton**
whose generated code is fully under control, with **dependencies picked a la carte** by the tech lead.
They are then free to rework the generated code to put the application's target architecture in place,
for example by choosing to go for a hexagonal architecture.

![Spring Boot logo:left](logo-spring-boot.png)

I relied on the backend code that runs the [https://start.spring.io/](https://start.spring.io/) website, well known to Spring Boot developers:
the **[Spring Initializr](https://github.com/spring-io/initializr)** project, designed and mostly maintained by Stéphane Nicoll.
Lightweight, written in Java, based on Spring Boot and documented, this project was designed to be customizable and extensible.
That made it an excellent candidate.  
The first version of this generator, developed in a few days, allowed me to generate:

- the configuration of the company's Spring Boot foundation
- the logger configuration that standardizes logs in JSON format
- the security of the REST APIs with Spring Security, OpenID Connect and the company SSO
- the controllers and DTOs of a REST API from an OpenAPI 3 specification
- the Dockerfile and the CI/CD pipeline configuration

## REST API

The [Spring Initializr](https://github.com/spring-io/initializr) project lets you develop an in-house application "**initializr**" that exposes a
[REST API functionally identical](https://docs.spring.io/initializr/docs/current-SNAPSHOT/reference/html/#api-guide) to Spring Initializr's own.
This proprietary initializr can therefore be used as is by the various tools that already interface with the Spring Initializr REST API:

- from the main Java IDEs on the market that support Spring Initializr, natively or after installing a plugin:
  IntelliJ, Eclipse, STS, VSCode, NetBeans.
- on the command line with cURL
- with Spring Boot CLI
- and/or a web UI (adapted or not from the [spring-io/start.spring.io](https://github.com/spring-io/start.spring.io) repo)

A GET call to the initializr REST API returns the settings used by the tools listed above: choice of language (Java/Kotlin/Groovy),
Java and Spring Boot versions, build tool (Maven/Gradle) and dependencies.

Excerpt from a response to a GET call:

```json
{
   "javaVersion":{
      "type":"single-select",
      "default":"11",
      "values":[
         {
            "id":"11",
            "name":"11"
         },
         {
            "id":"17",
            "name":"17"
         }
      ]
   },
   "bootVersion":{
      "type":"single-select",
      "default":"2.7.0.RELEASE",
      "values":[
         {
            "id":"2.7.0.RELEASE",
            "name":"2.7.0"
         }
      ]
   },
     "dependencies":{
      "type":"hierarchical-multi-select",
      "values":[
         {
            "name":"Java&Moi",
            "values":[
               {
                  "id":"openapi",
                  "name":"OpenAPI",
                  "description":"Configure the web application to expose a REST API designed with a contract-first OpenAPI Specification (OAS): \n - The openapi-generator-maven-plugin\n - SwaggerUI with Springdoc"
               }
            ]
         },
         {
            "name":"Spring",
            "values":[
               {
                  "id":"web",
                  "name":"Web",
                  "description":"Build web, including RESTful, applications using Spring MVC. Uses Apache Tomcat as the default embedded container."
               }
            ]
         }
      ]
   },
   ...
}

```

## Running example

As the running example for this post, I suggest we build the **[javaetmoi-initializr](https://github.com/arey/javaetmoi-initializr)** initializr,
in charge of generating the configuration of a **Spring MVC web application** that exposes a contract-first **REST API** in OpenAPI 3 format.
The generator configures the **[openapi-generator-maven-plugin](https://openapi-generator.tech/docs/plugins/)** plugin
as well as **Springdoc**, to get access to **Swagger UI**. This is precisely the type of architecture implemented in the
[spring-petclinic-rest](https://github.com/spring-petclinic/spring-petclinic-rest) sample (with Springfox instead of Springdoc for the time being).

Here are the dependencies offered from IntelliJ IDEA:

![Spring Initializr dependencies offered from IntelliJ IDEA](image-1.png)

The javaetmoi-initializr source code is available in the [arey/javaetmoi-initializr](https://github.com/arey/javaetmoi-initializr) repository.

## Getting started

To develop an initializr, start by creating a Spring Boot application with [https://start.spring.io/](https://start.spring.io/),
adding the **Spring Web** dependency (which will declare the spring-boot-starter-web artifact).
I then recommend following the [Creating your own instance](https://docs.spring.io/initializr/docs/current-SNAPSHOT/reference/html/#create-instance)
section of the [Spring Initializr reference manual](https://docs.spring.io/initializr/docs/current-SNAPSHOT/reference/html/).
Once the **initializr-bom** Bill of Materials has been added to the `<dependencyManagement>`, declare the following dependencies:

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>io.spring.initializr</groupId>
        <artifactId>initializr-web</artifactId>
    </dependency>
    <dependency>
        <groupId>io.spring.initializr</groupId>
        <artifactId>initializr-generator-spring</artifactId>
    </dependency>
</dependencies>

```

Personally, I used version **0.12.0** of the **initializr-bom**, dated January 24, 2022 and compatible with **Spring Boot 2.7** and **Java 17**.
As advised in the documentation, replace the `application.properties` file with an `application.yaml` file, better suited to a hierarchical structure.

You will then need to configure the **initializr property** of the application.yaml file with:

- the supported Java versions: 8, 11 and/or 17
- the Spring Boot versions offered
- the supported languages: Java, Kotlin and/or Groovy
- the supported build system: Maven and/or Gradle
- the default package name
- the supported packaging type: war or jar
- the default groupId
- the default application version
- the Maven dependencies

Here is an excerpt configuring the 2 dependencies, OpenAPI and Web, seen in the IntelliJ screenshot:

```yaml
initializr:
  dependencies:
    - name: Java&Moi
      content:
        - id: openapi
          name: OpenAPI
          starter: false
          description: "Configure the web application to expose a REST API designed with a contract-first OpenAPI Specification (OAS): \n
          - The openapi-generator-maven-plugin\n
          - SwaggerUI with Springdoc"
    - name: Spring
      content:
        - name: Web
          id: web
          description: Build web, including RESTful, applications using Spring MVC. Uses Apache Tomcat as the default embedded container.

```

For a complete configuration, refer to the [`application.yml`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/resources/application.yml) file in the git repo.

In this example, the Spring Boot version to use is hard-coded. It is recommended to fetch the version(s) offered to the user dynamically,
either by declaring a Spring bean that implements the
[`InitializrMetadataUpdateStrategy`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-web/src/main/java/io/spring/initializr/web/support/InitializrMetadataUpdateStrategy.java)
interface, or by using the turnkey
[`SaganInitializrMetadataUpdateStrategy`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-web/src/main/java/io/spring/initializr/web/support/SaganInitializrMetadataUpdateStrategy.java)
class.  
Although it is not shown in the example, by calling the REST API of the various components of the software factory (e.g. Nexus, GitLab, ACR),
you can fetch the latest version of:

- the company's parent POM
- the company's Spring Boot BOM
- in-house libraries
- private Docker images validated by the Ops team

## Customizing the generation

Adding the **initializr-web** and **initializr-generator-spring** dependencies makes your initializr reproduce the behavior
of Spring Boot initializr, so it can generate a main class, its test class, an `application.properties` file...

To adapt this behavior to your needs, you can declare Spring beans by grouping them in configuration classes annotated with
**[@ProjectGenerationConfiguration](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator/src/main/java/io/spring/initializr/generator/project/ProjectGenerationConfiguration.java)**.  
These classes must be registered in the **[META-INF/spring.factories](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/resources/META-INF/spring.factories)** file.
Here is an example registering 2 configuration classes: the first one is cross-cutting,
and the second one is only activated when the OpenAPI dependency has been selected:

```properties
io.spring.initializr.generator.project.ProjectGenerationConfiguration=\
com.javaetmoi.initializr.generator.common.CommonSpringBootConfiguration,\
com.javaetmoi.initializr.generator.openapi.OpenAPIConfiguration
```

The purpose of the [`CommonSpringBootConfiguration`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/java/com/javaetmoi/initializr/generator/common/CommonSpringBootConfiguration.java) class
is to replace the `application.properties` file with an `application.yml` file, better suited to hosting the configuration generated by the other generators.
It contains 2 Spring beans: the first is in charge of creating the `application.yml` file from a template,
and the second is in charge of deleting the `application.properties` file created by the
[`ApplicationPropertiesContributor`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator-spring/src/main/java/io/spring/initializr/generator/spring/configuration/ApplicationPropertiesContributor.java)
class of the `initializr-generator-spring` module. The simplest solution would have been to manage to disable the latter.

```java
@ProjectGenerationConfiguration
class CommonSpringBootConfiguration {

    @Bean
    ApplicationYamlContributor applicationYamlContributor() {
        return new ApplicationYamlContributor();
    }

    @Bean
    DeleteAplicationPropertiesContributor deleteAplicationPropertiesContributor() {
        return new DeleteAplicationPropertiesContributor();
    }

}

```

The [`ApplicationYamlContributor`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/java/com/javaetmoi/initializr/generator/common/ApplicationYamlContributor.java) class extends the
[`SingleResourceProjectContributor`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator/src/main/java/io/spring/initializr/generator/project/contributor/SingleResourceProjectContributor.java)
contributor, which makes it easy to create a single file. Note that the `getOrder` method is overridden so that this bean is called first,
ensuring that the `application.yml` file exists for the other generators.

```java
class ApplicationYamlContributor extends SingleResourceProjectContributor {

    @Override
    public int getOrder() {
        return Ordered.HIGHEST_PRECEDENCE;
    }

    ApplicationYamlContributor() {
        this("classpath:configuration/application.yml");
    }

    ApplicationYamlContributor(String resourcePattern) {
        super("src/main/resources/application.yml", resourcePattern);
    }
}

```

## OpenAPI dependency

Let's now look at setting up a REST API using the
**[openapi-generator-maven-plugin](https://github.com/OpenAPITools/openapi-generator/tree/master/modules/openapi-generator-maven-plugin)** Maven plugin.
From an [OpenAPI specification](https://github.com/OAI/OpenAPI-Specification) described in an `openapi.yaml` file,
this plugin generates the interface of the REST controllers and the model classes that represent the REST resources.
As an example, the generated `openapi.yaml` file contains a Hello World API. A basic implementation of this API is also generated.

The [`OpenAPIConfiguration`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/java/com/javaetmoi/initializr/generator/openapi/OpenAPIConfiguration.java) configuration class,
annotated with `@ProjectGenerationConfiguration`, declares no fewer than 7 beans. Note the use of the
[`@ConditionalOnRequestedDependency`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator/src/main/java/io/spring/initializr/generator/condition/ConditionalOnRequestedDependency.java)
annotation, which activates this Spring configuration class only if the OpenAPI dependency has been selected.
Four other annotations of the same kind exist:
[`ConditionalOnPackaging`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator/src/main/java/io/spring/initializr/generator/condition/ConditionalOnPackaging.java),
[`ConditionalOnLanguage`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator/src/main/java/io/spring/initializr/generator/condition/ConditionalOnLanguage.java),
[`ConditionalOnBuildSystem`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator/src/main/java/io/spring/initializr/generator/condition/ConditionalOnBuildSystem.java)
and [`ConditionalOnPlatformVersion`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator/src/main/java/io/spring/initializr/generator/condition/ConditionalOnPlatformVersion.java).

```java
@ProjectGenerationConfiguration
@ConditionalOnRequestedDependency(DEPENDENCY_OPENAPI)
@AutoConfigureAfter({InitializrAutoConfiguration.class})
class OpenAPIConfiguration {

    @Bean
    OpenAPIPluginCustomizer openAPIPluginCustomizer(ProjectDescription projectDescription) {
        return new OpenAPIPluginCustomizer(projectDescription);
    }

    @Bean
    OpenApiDependenciesCustomizer openApiDependenciesCustomizer() {
        return new OpenApiDependenciesCustomizer();
    }

    @Bean
    SpecOpenApiContributor specOpenApiContributor() {
        return new SpecOpenApiContributor();
    }

    @Bean
    HelloControllerContributor helloControllerContributor(ProjectDescription projectDescription, MustacheTemplateRenderer mustacheTemplateRenderer) {
        return new HelloControllerContributor(mustacheTemplateRenderer, projectDescription);
    }

    @Bean
    SwaggerControllerContributor swaggerControllerContributor(ProjectDescription projectDescription, MustacheTemplateRenderer mustacheTemplateRenderer) {
        return new SwaggerControllerContributor(mustacheTemplateRenderer, projectDescription);
    }

    @Bean
    RemoveOpenAPIDependencyCustomizer removeOpenAPIDependencyCustomizer() {
        return new RemoveOpenAPIDependencyCustomizer();
    }

    @Bean
    TestOpenApiContributor testOpenApiContributor() {
        return new TestOpenApiContributor();
    }
}

```

**1.** Implementing the `BuildCustomizer` interface, the [`OpenAPIPluginCustomizer`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/java/com/javaetmoi/initializr/generator/openapi/OpenAPIPluginCustomizer.java) class
is in charge of configuring the `openapi-generator-maven-plugin` Maven plugin:

```java
class OpenAPIPluginCustomizer implements BuildCustomizer<MavenBuild> {

    private final ProjectDescription projectDescription;

    OpenAPIPluginCustomizer(ProjectDescription projectDescription) {
        this.projectDescription = projectDescription;
    }

    @Override
    public void customize(MavenBuild build) {
        build.plugins().add("org.openapitools", "openapi-generator-maven-plugin", c -> {
            c.version("5.4.0");
            c.execution("generate", e -> e.goal("generate"));
            c.configuration(configuration -> {
                configuration.add("inputSpec", "${project.basedir}/src/main/resources/openapi/openapi.yaml");
                configuration.add("generatorName", "spring");
                configuration.add("library", "spring-boot");
                configuration.add("modelNameSuffix", "Resource");
                configuration.add("apiPackage", projectDescription.getPackageName() + ".rest.controller");
                configuration.add("modelPackage", projectDescription.getPackageName() + ".rest.model");
                configuration.configure("configOptions", configOptions -> {
                    configOptions.add("interfaceOnly", "true");
                    configOptions.add("openApiNullable", "false");
                });
            });
        });
    }
}

```

Note the use of `Consumer` lambdas in the Spring Initializr API.  
The generated Maven configuration is as follows:

```xml
<plugin>
  <groupId>org.openapitools</groupId>
  <artifactId>openapi-generator-maven-plugin</artifactId>
  <version>5.4.0</version>
  <configuration>
    <inputSpec>${project.basedir}/src/main/resources/openapi/openapi.yaml</inputSpec>
    <generatorName>spring</generatorName>
    <library>spring-boot</library>
    <modelNameSuffix>Resource</modelNameSuffix>
    <apiPackage>com.javaetmoi.myapp.demo.rest.controller</apiPackage>
    <modelPackage>com.javaetmoi.myapp.demo.rest.model</modelPackage>
    <configOptions>
      <interfaceOnly>true</interfaceOnly>
      <openApiNullable>false</openApiNullable>
    </configOptions>
  </configuration>
  <executions>
    <execution>
      <id>generate</id>
      <goals>
        <goal>generate</goal>
      </goals>
    </execution>
  </executions>
</plugin>

```

**2\.** The OpenAPI dependency is not a real dependency in the Maven sense. Not only does it declare and then configure the
[openapi-generator-maven-plugin](https://github.com/OpenAPITools/openapi-generator/tree/master/modules/openapi-generator-maven-plugin) plugin,
but it also declares the Maven dependency for **[Springdoc](https://springdoc.org/)** (Swagger UI) and the **spring-boot-starter-validation** starter,
which enables validation of the Bean Validation annotations added by the openapi plugin.
To do so, the `OpenApiDependenciesCustomizer` class also implements the `BuildCustomizer` interface:

```java
class OpenApiDependenciesCustomizer implements BuildCustomizer<MavenBuild> {

    @Override
    public void customize(MavenBuild build) {
        build.dependencies().add("springdoc", Dependency
            .withCoordinates("org.springdoc", "springdoc-openapi-ui")
            .version(VersionReference.ofValue("1.6.9"))
            .build());
        build.dependencies().add("spring-boot-starter-validation", "org.springframework.boot", "spring-boot-starter-validation", DependencyScope.COMPILE);
    }
}

```

The generated Maven configuration is self-evident here:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
<dependency>
  <groupId>org.springdoc</groupId>
  <artifactId>springdoc-openapi-ui</artifactId>
  <version>1.6.9</version>
</dependency>

```

**3\.** Following the same principle as `ApplicationYamlContributor`,
the [`SpecOpenApiContributor`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/java/com/javaetmoi/initializr/generator/openapi/SpecOpenApiContributor.java) class adds the `openapi.yaml` file to the generated project.

**4.** From the [`HelloController.mustache`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/resources/templates/openapi/HelloController.mustache) **Mustache template**,
the [`HelloControllerContributor`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/java/com/javaetmoi/initializr/generator/openapi/HelloControllerContributor.java) class
generates a `@RestController` that implements the `HelloApi` interface generated by the Maven plugin.

Here is the `HelloController.mustache` template:

```java
package {{package}}.controller;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import {{package}}.model.MessageResource;

@RestController
@RequestMapping("/api/v1")
public class HelloController implements HelloApi {

    @Override
    public ResponseEntity<MessageResource> hello(String name) {
        return ResponseEntity.ok(new MessageResource().message(name));
    }
}

```

**5.** The [`SwaggerControllerContributor`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/java/com/javaetmoi/initializr/generator/openapi/SwaggerControllerContributor.java) class
generates a Spring MVC controller that redirects users to the Swagger UI when they browse to [http://localhost:8080](http://localhost:8080):

```java
@Controller
public class SwaggerController {

    @RequestMapping(value = "/")
    public String index() {
        return "redirect:swagger-ui/index.html";
    }
}

```

**6.** The [`TestOpenApiContributor`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/java/com/javaetmoi/initializr/generator/openapi/TestOpenApiContributor.java) class
adds a `hello.http` file that makes it easy to test the API from IntelliJ:

![hello.http file generated by TestOpenApiContributor to test the REST API from IntelliJ](image-2.png)

**7.** The [`RemoveOpenAPIDependencyCustomizer`](https://github.com/arey/javaetmoi-initializr/blob/main/src/main/java/com/javaetmoi/initializr/generator/openapi/RemoveOpenAPIDependencyCustomizer.java) class
removes the fake OpenAPI dependency from the Maven build:

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-openapi</artifactId>
</dependency>

```

**Testing javaetmoi-initializr** comes down to
[following the instructions given in its **README.md**](https://github.com/arey/javaetmoi-initializr#use-the-service-from-intellij).

## Unit tests

Unit testing the various code generators is made easier by the **initializr-generator-test** artifact, which you can add to your project in test scope:

```xml
<dependency>
  <groupId>io.spring.initializr</groupId>
  <artifactId>initializr-generator-test</artifactId>
  <scope>test</scope>
</dependency>

```

This artifact offers a set of classes for generating projects. One example is the
[`ProjectGeneratorTester`](https://github.com/spring-io/initializr/blob/main/initializr-generator-test/src/main/java/io/spring/initializr/generator/test/project/ProjectGeneratorTester.java) class.
The result of the generation is then available in the
[`ProjectStructure`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator-test/src/main/java/io/spring/initializr/generator/test/project/ProjectStructure.java) class,
which gives you the path to the generated code but also offers a whole set of AssertJ assertions that make it easier to test
the Maven pom, the file tree and the content of the generated files/classes.

Taken from the [`OpenApiTest`](https://github.com/arey/javaetmoi-initializr/blob/main/src/test/java/com/javaetmoi/initializr/generator/openapi/OpenApiTest.java)
test class, the following method checks that the springdoc-openapi-ui and spring-boot-starter-validation Maven dependencies have been added to the pom.xml:

```java
@Test
void should_openapi_dependency_generate_pom_with_springdoc_and_spring_boot_starter_validation() {
    // Given
    var metadata = InitializrMetadataTestBuilder.withDefaults().build();

    // When
    var project = generateProject(DESCRIPTION, metadata);

    // Then
    assertThat(project).mavenBuild()
        .hasDependency("org.springdoc", "springdoc-openapi-ui")
        .hasDependency("org.springframework.boot", "spring-boot-starter-validation");
}

```

The next method checks the content of the generated HelloController.java class:

```java
@Test
void should_openapi_dependency_generate_HelloController() {
    // Given
    var metadata = InitializrMetadataTestBuilder.withDefaults().build();

    // When
    var project = generateProject(DESCRIPTION, metadata);

    // Then
    // @formatter:off
    assertThat(project).textFile("src/main/java/com/javaetmoi/demo/rest/controller/HelloController.java").containsExactly(
        "package com.javaetmoi.demo.rest.controller;",
        "",
        "import org.springframework.http.ResponseEntity;",
        "import org.springframework.web.bind.annotation.RequestMapping;",
        "import org.springframework.web.bind.annotation.RestController;",
        "",
        "import com.javaetmoi.demo.rest.model.MessageResource;",
        "",
        "@RestController",
        "@RequestMapping(\"/api/v1\")",
        "public class HelloController implements HelloApi {",
        "",
        "    @Override",
        "    public ResponseEntity<MessageResource> hello(String name) {",
        "        return ResponseEntity.ok(new MessageResource().message(name));",
        "    }",
        "}"
    );
    // @formatter:on
}

```

## Conclusion

In this post, we have seen how to customize Spring Initializr through a concrete example.
If you are familiar with the Spring ecosystem, getting to grips with this tool's Java API should be fairly quick.

During my development work, I came across some limitations of the API. For example, I needed to generate Spring Security Java configuration dynamically.
The [`JavaMethodDeclaration`](https://github.com/spring-io/initializr/blob/v0.12.0/initializr-generator/src/main/java/io/spring/initializr/generator/language/java/JavaMethodDeclaration.java) class
offered no way to add a `throws Exception` clause:

```java
@Override
protected void configure(HttpSecurity http) throws Exception {

```

As suggested in [issue #1043](https://github.com/spring-io/initializr/issues/1043), and since I only needed Java support,
I turned to [JavaPoet](https://github.com/square/javapoet), which I had already used on the
[javabean-marshaller](https://github.com/arey/javabean-marshaller) project.
Integrating it into a `ProjectContributor` implementation was not difficult, which proves that Spring Initializr is extensible.
For Kotlin support, I could have used [KotlinPoet](https://github.com/square/kotlinpoet).

As I have not looked in detail at what JHipster offers, I could not say which of the 2 solutions is better.
But I would be curious to hear about your experience.

## Resources

- [Spring Initializr reference manual](https://docs.spring.io/initializr/docs/current-SNAPSHOT/reference/html/)
- [How to customize the Spring Initializr](https://medium.com/digitalfrontiers/how-to-customize-the-spring-initializr-2439ecabb069)
- [Start the Spring Initializr personalization journey](https://www.mo4tech.com/start-the-spring-initializr-personalization-journey.html)
- [javaetmoi-initializr GitHub repository](https://github.com/arey/javaetmoi-initializr/)
