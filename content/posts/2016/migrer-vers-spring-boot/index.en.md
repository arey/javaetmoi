---
author: Antoine Rey
categories:
  - spring
date: "2016-08-29T16:05:29+00:00"
toc: true
thumbnail: logo/logo-spring-boot.webp
featureImage: screenshot-petclinic.jpg
featureImageAlt: "Spring Petclinic screenshot"
usePageBundles: true
summary: |-
  For a year now, I have been actively contributing to the maintenance of the **Spring Petclinic** application.
  Initially developed by the creators of the Spring framework, Juergen Hoeller and Rob Harrop,
  this demo application has evolved along with the framework's version upgrades.
  It went from a full XML approach to a mixed annotations + XML approach. A branch is also available for Java configuration.
  Recently, we released a branch based on **Spring Boot 1.4.0**. The goal of this post is to explain the impacts of such a migration.

  ![screenshot-petclinic](/2016/08/migrer-vers-spring-boot/screenshot-petclinic.jpg)
tags:
  - spring-boot
title: Migrating to Spring Boot
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2016/08/migrating-to-spring-boot/

---
For a year now, I have been actively contributing to the maintenance of the **Spring Petclinic** application.
Initially developed by the creators of the Spring framework, Juergen Hoeller and Rob Harrop,
this demo application has evolved along with the framework's version upgrades.
It went from a full XML approach to a mixed annotations + XML approach. A branch is also available for Java configuration.
Recently, we released a branch based on **Spring Boot 1.4.0**. The goal of this post is to explain the impacts of such a migration.

## Existing technical stack

Technically, the [master branch](https://github.com/spring-projects/spring-petclinic/tree/e5254156eca3a8461fa758f17dc5fae27e738ab5) from which
the [**springboot branch**](https://github.com/spring-projects/spring-petclinic/tree/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2) was created is relatively up to date.
It relies on the 2.0.7 BOM of the [spring.io](https://spring.io/) platform.
Spring MVC 4.2, JSP, Dandelion, jQuery 2 and Bootstrap 3.3 are used for the presentation layer.
The persistence layer offers 3 different implementations: Spring Data JPA 1.9, JPA/Hibernate 4.3 and JDBC.
A Spring profile lets you choose which implementation to use when the application starts.

The build is mainly based on Maven. Bower is used to download the JavaScript / CSS frameworks.
The style sheets are written in LESS. A Maven plugin converts them to CSS.

The application is compatible with Java 7 and 8. On my dev machine, I deploy it on Tomcat 7 and Tomcat 8.
Note that under Jetty, the JSP pages are not displayed because of a [Dandelion bug](https://github.com/dandelion/dandelion/issues/113).

## Target

The goal of the migration is to keep the application functionally identical and, as far as possible, to keep the same frameworks.
However, we chose to retain only one of the 3 implementations of the persistence layer, namely Spring Data JPA.
Keeping all 3 technologies would have needlessly complicated the Spring configuration.

To stick more closely to the spirit of Spring Boot, we went back to webjars and dropped Bower. This post will not cover that change.

Not supported by Spring Data JPA, the
[`CallMonitoringAspect`](https://github.com/spring-projects/spring-petclinic/blob/482eeb1c217789b5d772f5c15c3ab7aa89caf279/src/main/java/org/springframework/samples/petclinic/util/CallMonitoringAspect.java)
aspect was not kept.

## Maven configuration

Migrating to Spring Boot simplified the [`pom.xml`](https://github.com/spring-projects/spring-petclinic/blob/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2/pom.xml),
which went from 461 to 357 lines of XML.
Here are the changes made:

1. Addition of a parent POM: `org.springframework.boot:spring-boot-starter-parent`
2. Removal of the `io.spring.platform:platform-bom` Bill Of Materials
3. Replacement of the framework dependencies with the equivalent "Spring Boot Starters": `spring-boot-starter-actuator`,
   `spring-boot-starter-cache`, `spring-boot-starter-data-jpa`, `spring-boot-starter-test` and `spring-boot-starter-web`
4. Declaration of the `spring-boot-maven-plugin` Maven plugin
5. Removal of the `maven-war-plugin`, `maven-assembly-plugin` and `tomcat7-maven-plugin` plugin declarations

## Spring configuration

The automation of Spring configuration is highlighted by the designers of Spring Boot.
We therefore expected to end up with the most minimalist configuration possible.
Moving to Spring Boot forced us to abandon the `web.xml` in favor of the `ServletContainerInitializer` interface introduced by the Servlet 3.0 API.

The Spring Boot configuration is written in Java: 76 lines of Java code replaced 248 lines of Spring XML configuration and 99 lines of web.xml.

Here are the changes in detail:

1. Creation of a main class,
   [`PetClinicApplication`](https://github.com/spring-projects/spring-petclinic/blob/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2/src/main/java/org/springframework/samples/petclinic/PetClinicApplication.java),
   extending the abstract class `SpringBootServletInitializer` and annotated with the `@SpringBootApplication` annotation
1. Centralization of the configuration of the Dandelion servlet and filters in the configuration class
   [`DandelionConfig`](https://github.com/spring-projects/spring-petclinic/blob/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2/src/main/java/org/springframework/samples/petclinic/config/DandelionConfig.java)
1. Introduction of the configuration class
   [`CacheConfig`](https://github.com/spring-projects/spring-petclinic/blob/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2/src/main/java/org/springframework/samples/petclinic/config/CacheConfig.java),
   which enables ehcache only in production
1. Removal of the `web.xml`
1. Removal of 5 Spring configuration files

## Application settings

Initially spread over several files, the application settings were centralized in the
[`application.properties`](https://github.com/spring-projects/spring-petclinic/blob/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2/src/main/resources/application.properties) file.
The `data-access.properties` and `logback.xml` files were removed.
By convention, the `ehcache.xml` configuration file was moved to the root of the classpath.

## Simpler tests

As far as dependencies are concerned, the `spring-boot-starter-test` starter pulls in all the test frameworks used by Petclinic:
**JUnit**, **Spring Test**, **AssertJ**, **Mockito**, Json Path and Hamcrest.
A bit like Unitils in its day, Spring Boot makes it easier to use these various frameworks together.
And version 1.4.0 of Spring Boot improves their integration even further.

For example, the `@MockBean` annotation creates a mock with Mockito, registers it in the Spring application context
and injects it into your unit test class.
There is no longer any need to explicitly call the `Mockito::mock()` method.

Depending on the application layer the tested class belongs to, the Spring configuration of the associated test can be auto-detected.
For the Spring MVC web layer, the `@WebMvcTest` annotation detects all the beans annotated with
`@Controller`, `@ControllerAdvice` and `@JsonComponent`, then configures the `MockMvc` instance.
The test class
[`OwnerControllerTests`](https://github.com/spring-projects/spring-petclinic/blob/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2/src/test/java/org/springframework/samples/petclinic/web/OwnerControllerTests.java)
shows it in action.

## Other changes

Other minor changes were necessary:

- The Spring MVC controller
  [`WelcomeController`](https://github.com/spring-projects/spring-petclinic/blob/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2/src/main/java/org/springframework/samples/petclinic/web/WelcomeController.java)
  was added. Its role is to display the application's home page.
- The [`PetTypeFormatter`](https://github.com/spring-projects/spring-petclinic/blob/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2/src/main/java/org/springframework/samples/petclinic/web/PetTypeFormatter.java)
  was turned into a Spring bean (addition of the `@Component` annotation).
- The [**`banner.txt`**](https://github.com/spring-projects/spring-petclinic/blob/864580702f8ef4d2cdfd7fe4497fb8c9e86018d2/src/main/resources/banner.txt) file was added
  to customize the ASCII art logo displayed when the application starts.
- Because of a problem with Dandelion, the JSP includes were replaced with JSP tags.

## Conclusion

Porting the application to Spring Boot took only a few hours of development.
In the end, the Spring configuration is simplified to the extreme. And apart from the Maven configuration and the `ehcache.xml` file,
Petclinic no longer contains a single line of XML configuration.
As a bonus, the application automatically gained a management API accessible through both REST and JMX.
Petclinic is packaged as an executable war. Because of a limitation in Spring Boot's support for JSP pages, it is not (yet?) possible to "jar" it.
