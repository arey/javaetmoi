---
author: Antoine Rey
categories:
  - spring
date: "2016-12-21T16:20:08+00:00"
toc: true
usePageBundles: true
thumbnail: logo/logo-spring-petclinic.png
featureImage: spring-petclinic-screenshot.png
summary: |-
  The [**Spring Petclinic demo application**](https://github.com/spring-projects/spring-petclinic) was designed to show how the Spring framework
  can be used to develop a **web application** backed by a relational database. Nothing revolutionary, in short.
  But that is precisely what makes it interesting: it showcases a **state-of-the-art software architecture** for an application built with **Spring**.

  With more than 2,000 forks on GitHub, the community has created many variants of Spring Petclinic: **Angular**, **React**, **REST**, **Spring Cloud**...
  To bring all this enthusiasm together, the [**Spring Petclinic GitHub organization**](https://github.com/spring-petclinic)
  was created on GitHub in November 2016.
  The reference version of Spring Petclinic remains at [https://github.com/spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic).
  The branches and forks have moved to [https://github.com/spring-petclinic](https://github.com/spring-petclinic).

  The purpose of this post is to introduce this recent initiative, then to present the **various forks** already available
  in the Spring Petclinic organization. But before that, let's go back in time.

  ![Screenshot of the Spring Petclinic application](/2016/12/les-forks-de-spring-petclinic/spring-petclinic-screenshot.png)
tags:
  - angularjs
  - devtools
  - microservices
  - react
  - rest
  - spring-boot
  - spring-cloud
  - spring-framework
title: Discover the Spring Petclinic forks
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2016/12/discover-the-spring-petclinic-forks/

---
The [**Spring Petclinic demo application**](https://github.com/spring-projects/spring-petclinic) was designed to show how the Spring framework
can be used to develop a **web application** backed by a relational database. Nothing revolutionary, in short.
But that is precisely what makes it interesting: it showcases a **state-of-the-art** **software architecture** for an application built with **Spring**.

With more than 2,000 forks on GitHub, the community has created many variants of Spring Petclinic: **Angular**, **React**, **REST**, **Spring Cloud**...
To bring all this enthusiasm together, the [**Spring Petclinic GitHub organization**](https://github.com/spring-petclinic)
was created on GitHub in November 2016.
The reference version of Spring Petclinic remains at [https://github.com/spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic).
The branches and forks have moved to [https://github.com/spring-petclinic](https://github.com/spring-petclinic).

The purpose of this post is to introduce this recent initiative, then to present the **various forks** already available
in the Spring Petclinic organization. But before that, let's go back in time.

## The origins

According to some [old documentation that is still online](http://docs.spring.io/docs/petclinic.html), Spring Petclinic was initially developed
by Ken Krebs in **2003**. At that time, version 1.0 of Spring Framework had not been released yet
([we had to wait until March 2004](https://en.wikipedia.org/wiki/Spring_Framework)).
The Javadoc @author tags show that the co-founder of the Spring framework, Juergen Hoeller in person, actively contributed to Petclinic.
Years went by. The application benefited from the successive upgrades of the Spring framework.
In 2007, Spring Petclinic was shipped with **Spring Framework 2.5** as a **sample application**.
Then, for 5 years, the application did not evolve any further.

In 2013, Michael Isvy, former head of Spring training at Pivotal, Keith Donald and Costin Leau brought the application back to life
by moving it to GitHub and migrating it to Spring 3.

From June 2015 onwards, I had the honor of taking over the technical coordination of the project.
My main contributions were a full Java configuration, a Spring Boot version and the migration of the UI to Pivotal's Bootstrap 3 theme.

Last month, I handed over to Dave Syer, who is none other than the father of Spring Batch, Spring Cloud and Spring Boot.

## The reference Petclinic application

Taking over the reins, Dave Syer immediately left their mark on the
[spring-projects/spring-petclinic](https://github.com/spring-projects/spring-petclinic/) repo:

1. **The Spring Boot version is now the reference one**. The Spring Framework version is "archived" in a fork presented below.
1. **Java 8** minimum
1. The JSP presentation layer has been rewritten in **Thymeleaf**. The self-executable WAR becomes a **JAR**.
1. The application **architecture** has been **modernized**.
   Pull Request [#200](https://github.com/spring-projects/spring-petclinic/pull/200) "Modularize and migrate to aggregate-oriented domain"
   presents the changes. The service layer is removed.
   The `Controllers` talk directly to the `Repository` layer, which now handles transaction management.
   The package organization moves from a technical breakdown (`model`, `repository`, `service` and `web`)
   to a business one (`owner`, `vet`, `visit`).

This last **architecture change** is the most striking one. What a break from 15 years of Controller -> Service -> DAO layering!
To avoid circular dependencies between Java packages, the object design is, in a way, denormalized.
The [`Visit`](https://github.com/spring-projects/spring-petclinic/blob/0f840cd50bdff41206dd6f3ae8aebdbb09bac8b3/src/main/java/org/springframework/samples/petclinic/visit/Visit.java) class
no longer references the `Pet` class, but only its identifier.

Maintained by the **Pivotal** team, this **"canonical" version of Spring Petclinic** is the one from which forks can be created.
Finally, note that it is the **Spring Boot** version that is being promoted.
This implies that, in most cases, a new Spring application should start with Spring Boot.

## Spring Framework Petclinic

The [spring-petclinic/spring-framework-petclinic](https://github.com/spring-petclinic/spring-framework-petclinic) application aims to maintain
a version of Spring Petclinic without Spring Boot, the old-fashioned way, with **Spring configuration**, good old **JSP** pages
and a **3-tier architecture**.

Compared to its elder, this version has many points of interest:

1. The **Spring configuration**, in **XML** (master branch) or in full **Java**
   ([`javaconfig`](https://github.com/spring-petclinic/spring-framework-petclinic/tree/javaconfig) branch), of all the layers of a web application:
   presentation (Spring MVC, static resources, JavaScript dependencies retrieved with webjars), service (cache and transactions) and persistence.
1. 3 implementations of the persistence layer: **Spring JDBC**, **Hibernate** and **Spring Data JPA**.
   The choice is made when the web application starts, by means of a Spring profile.
1. Page templates and graphical components with **JSP**.
1. The use of **AOP** with the
   [`CallMonitoringAspect`](https://github.com/spring-petclinic/spring-framework-petclinic/blob/master/src/main/java/org/springframework/samples/petclinic/util/CallMonitoringAspect.java) aspect
1. Support for **PostgreSQL** in addition to MySQL and HSQLDB.

The [`README.MD`](https://github.com/spring-petclinic/spring-framework-petclinic/blob/master/readme.md) file gives the entry points
to the most interesting configuration files and Java classes.

## Spring Petclinic AngularJS

The [spring-petclinic/spring-petclinic-angular1](https://github.com/spring-petclinic/spring-petclinic-angular1) fork was created
from the angularjs branch of the reference application, just before that branch was deleted.
[Liu Dapeng](https://www.verydapeng.com/), Michael Isvy and I are its main contributors.

The main benefit of this fork is that it provides a **full JavaScript front end**.
The **Angular JS 1.5** code talks to the backend through a **REST API** powered by Spring MVC.
Its secondary benefit is proving that the JavaScript and Java worlds can coexist perfectly well.
Downloading and running the **gulp**, **bower**, **npm** and **node** front-end tools is driven by Maven
with the help of the [frontend-maven-plugin](https://github.com/eirslett/frontend-maven-plugin).

The application is split into **2 Maven modules**, a front-end client and a Spring Boot server part:

1. `spring-petclinic-client`: static resources (Angular JavaScript files, images, fonts, css) packaged as a webjar
1. `spring-petclinic-server`: Spring Petclinic REST API and the index.html page (Thymeleaf template) that references the static resources of the webjar

On the **server** side, in order to expose a REST API to the Angular front end, the Spring MVC controllers were converted into `@RestController`,
renamed to suit the REST API and simplified, since part of the logic is now handled in the browser
(e.g. [`OwnerResource.java`](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/master/spring-petclinic-server/src/main/java/org/springframework/samples/petclinic/web/OwnerResource.java)).

The **front-end** part has nothing to do with the original JSP / Java one. It moves completely into the JavaScript world (except for a bit of Maven).
The [`spring-petclinic-client/pom.xml`](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/master/spring-petclinic-client/pom.xml)
is configured to install Node JS and NPM, fetch the third-party JS libraries with bower (see `bower.json`),
then run the build phase with Gulp (see `gulpfile.js`).
The target/dist directory built by Gulp and the JS libraries are finally packaged by Maven as a webjar.
Note that Gulp is configured to generate CSS from Petclinic's LESS files and to minify JS and CSS.
The AngularJS code is centralized in the
[spring-petclinic-client/src/scripts/](https://github.com/spring-petclinic/spring-petclinic-angular1/tree/master/spring-petclinic-client/src/scripts) directory.
The Angular application is bootstrapped in the
[`app.js`](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/master/spring-petclinic-client/src/scripts/app.js) file.
The external `ui-router` module is responsible for navigation between views. Every view is organized along the same lines.
As an example, here is the one listing the veterinarians:

1. [`vet-list.component.js`](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/master/spring-petclinic-client/src/scripts/vet-list/vet-list.component.js):
   declaration of the `vetList` component, the `vet-list.template.html` template and the `VetListController` controller
1. [`vet-list.controller.js`](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/master/spring-petclinic-client/src/scripts/vet-list/vet-list.controller.js):
   definition of the `VetListController` controller, in charge of making a REST call to retrieve the JSON object representing the list of veterinarians.
1. [`vet-list.js`](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/master/spring-petclinic-client/src/scripts/vet-list/vet-list.js):
   `ui-router` configuration linking the /vets URL to the `vet-list` template
1. [`vet-list.template.html`](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/master/spring-petclinic-client/src/scripts/vet-list/vet-list.template.html):
   HTML template containing Angular directives

Spring Petclinic AngularJS also demonstrates the use of **DevTools**.
[Introduced in Spring Boot 1.3](https://spring.io/blog/2015/06/17/devtools-in-spring-boot-1-3), they can replace tools such as JRebel or Spring Loaded.
The `spring-boot-devtools` module has been configured so that:

- recompiling a Java class triggers a reload of the Spring application context (which takes barely 2 seconds on my macbook)
- changing static resources triggers a refresh of the page in the browser (the [LiveReload](http://livereload.com/) plugin must be installed beforehand)

This configuration is only active during the development phase. It lives in the
[`application-dev.properties`](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/master/spring-petclinic-server/src/main/resources/application-dev.properties) file,
which Spring Boot only loads when the **dev Spring profile** is active.
In your IDE, add the option below to the JVM startup options: `-Dspring.profiles.active=dev`

## Spring Petclinic ReactJS

The [spring-petclinic/spring-petclinic-reactjs](https://github.com/spring-petclinic/spring-petclinic-reactjs) project is the 2nd port
of the Spring Petclinic application to a **full JavaScript front end** of the **SPA** (Single Page Application) kind,
based here on [ReactJS](https://facebook.github.io/react/) (a JavaScript UI library developed by Facebook)
and [TypeScript](https://www.typescriptlang.org/) (a superset of ES6 developed by Microsoft).
This fork was developed by [Nils Hartmann](http://nilshartmann.net/), co-author of a [book in German about React](https://reactbuch.de/)
and a Spring Boot pro. Nils started from the Spring Boot version of Spring Petclinic.
To design the REST API, Nils reused some classes from the AngularJS version.

Compared to the AngularJS fork, the front end and the backend each have their own server: one running on **Node.JS** and the other on **Spring Boot**.

The **front-end** part is located in the [client](https://github.com/spring-petclinic/spring-petclinic-reactjs/tree/master/client) subdirectory.
Besides the TypeScript (TS) code and the static resources, you will find the configuration of a number of JavaScript tools:

- **NPM** pulls the dependencies
- **Webpack** makes it possible to modularize the JavaScript code
- During development, **TypeScript** then **Babel** transpile the TS code to JS on the fly
- **TSlint** is used to check the quality of the TS code
- TS definitions are downloaded with **Typings**

Each page of the web application has been broken down into React components and subcomponents. For example, the
[`OwnersPage.tsx`](https://github.com/spring-petclinic/spring-petclinic-reactjs/blob/e5b7f58edf72764aa2f87e2b98cf6c9c1dea4b65/client/src/components/owners/OwnersPage.tsx) page
displaying the details of an owner is split into 2 components:
[`OwnerInformation.tsx`](https://github.com/spring-petclinic/spring-petclinic-reactjs/blob/master/client/src/components/owners/OwnerInformation.tsx)
and [`PetsTable.tsx`](https://github.com/spring-petclinic/spring-petclinic-reactjs/blob/master/client/src/components/owners/PetsTable.tsx).
Most of the application code is thus found in the
[`client/src/components`](https://github.com/spring-petclinic/spring-petclinic-reactjs/tree/master/client/src/components) directory dedicated to components.

The **server** part is close to the AngularJS one. The only major difference: the **data** sent by the client is **validated**. See the
[`InvalidRequestException`](https://github.com/spring-petclinic/spring-petclinic-reactjs/blob/e60a64dc344bda1dd6e63aaed4bff68dffb08231/src/main/java/org/springframework/samples/petclinic/web/api/InvalidRequestException.java),
[`ApiExceptionHandler`](https://github.com/spring-petclinic/spring-petclinic-reactjs/blob/e60a64dc344bda1dd6e63aaed4bff68dffb08231/src/main/java/org/springframework/samples/petclinic/web/api/ApiExceptionHandler.java),
[`ErrorResource`](https://github.com/spring-petclinic/spring-petclinic-reactjs/blob/e60a64dc344bda1dd6e63aaed4bff68dffb08231/src/main/java/org/springframework/samples/petclinic/web/api/ErrorResource.java)
and [`FieldErrorResource`](https://github.com/spring-petclinic/spring-petclinic-reactjs/blob/e60a64dc344bda1dd6e63aaed4bff68dffb08231/src/main/java/org/springframework/samples/petclinic/web/api/FieldErrorResource.java) classes.
Being well designed, this validation layer could be carried over to the AngularJS version
(see [issue 7](https://github.com/spring-petclinic/spring-petclinic-angular1/issues/7)).

## Spring Petclinic Microservices

Founded by Maciej Szarliński, the **microservices** version of Spring Petclinic is my current favorite:
[spring-petclinic/spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices).
A large number of modules from the **Spring Cloud** stack are put to work in it.

This fork of the AngularJS version of Spring Petclinic has been broken down into **3 business microservices**: **customers**, **vets** and **visits**.
Being autonomous, these microservices do not communicate with each other. At startup, they fetch their configuration from the **config server**
([`spring-petclinic-config-server`](https://github.com/spring-petclinic/spring-petclinic-microservices/tree/master/spring-petclinic-config-server) module).
By default, the config server retrieves the configuration from the
[spring-petclinic-microservices-config](https://github.com/spring-petclinic/spring-petclinic-microservices-config/) GitHub repo.
It is possible to use a local Git repo: `-Dspring.profiles.active=local -DGIT_REPO=/projects/spring-petclinic-microservices-config`

The 3 microservices register with the **service registry**
([`spring-petclinic-discovery-server`](https://github.com/spring-petclinic/spring-petclinic-microservices/tree/master/spring-petclinic-discovery-server) module)
based on **Eureka**. They can thus be accessed by their service name
(e.g. [http://customers-service/owners/{ownerId}](http://customers-service/owners/%7BownerId%7D)). Their name is set in the
[`bootstrap.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/d64a46b301b9d31ccceeba9504d741bd0bb8a88f/spring-petclinic-customers-service/src/main/resources/bootstrap.yml) file,
alongside the config server URL.

The Angular front end does not call the 3 microservices directly. It goes through an **API Gateway** whose routing mechanism is provided by **Zuul**
([`spring-petclinic-api-gateway`](https://github.com/spring-petclinic/spring-petclinic-microservices/tree/master/spring-petclinic-api-gateway) module).
This gateway is more than a simple pass-through. It takes care of:

1. **Aggregating** the responses returned by several microservices before sending them back to the client (see the
   [`ApiGatewayController`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/ae7a717c153f67b1b844fb9d1be5da750063fd37/spring-petclinic-api-gateway/src/main/java/org/springframework/samples/petclinic/api/boundary/web/ApiGatewayController.java) class)
1. **Load balancing** the requests between several instances of the same microservice (`@LoadBalanced` annotation in the
   [`ApiGatewayApplication`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/spring-petclinic-api-gateway/src/main/java/org/springframework/samples/petclinic/api/ApiGatewayApplication.java) class).

To be able to follow HTTP requests across several microservices, a **distributed tracing** mechanism was set up with **Spring Cloud Sleuth**.
The traces can be viewed in the graphical interface of the **Zipkin** server.

Finally, with the aim of simplifying the startup of all these applications (3 microservices + 4 infrastructure components),
a `docker-compose.yml` file [will soon be made available](https://github.com/spring-petclinic/spring-petclinic-microservices/pull/28).

## Summary table

The table below lists the different versions of Spring Petclinic that are, in my view, of major interest:

| **Name** | **Description** |
| --- | --- |
| **[Spring Petclinic](https://github.com/spring-projects/spring-petclinic)** | Reference version of Spring Petclinic. Implemented with Spring Boot and Thymeleaf. |
| **[Spring Framework Petclinic](https://github.com/spring-petclinic/spring-framework-petclinic)** | XML and Java configuration of Spring Framework. Front end implemented in JSP. 3 persistence technologies: JDBC, JPA and Spring Data JPA. |
| [**Spring Petclinic AngularJS**](https://github.com/spring-petclinic/spring-petclinic-angular1) | Angular 1 front end embedded in a webjar. Use of DevTools. |
| **[Spring Petclinic ReactJS](https://github.com/spring-petclinic/spring-petclinic-reactjs)** | ReactJS front end served by a NodeJS server and calling the REST API of the backend implemented in Spring Boot. |
| [**Spring Petclinic Microservices**](https://github.com/spring-petclinic/spring-petclinic-microservices) | Distributed version of Spring Petclinic implemented with Spring Cloud: Spring Config server, service registry with Eureka, log management with Zipkin and Sleuth, API Gateway with Zuul, Docker compose... |

## Conclusion

In this article, I started by retracing the history of the Spring Petclinic reference application, which has celebrated its 13th anniversary
and has more than 2,000 forks. Among these forks, a handful have joined the new **Spring Petclinic organization**.
There you will find front-end versions based on AngularJS and ReactJS, a distributed version with microservices and Spring Cloud,
and a more legacy version that does not use Spring Boot but XML or Java configuration (your choice).

The Spring Petclinic organization is eager to grow, either with a new fork
(e.g. on [Angular 2](https://github.com/spring-petclinic/spring-petclinic-angular1/issues/6)) or through contributions to the existing ones.
Anyone interested can ask to join via the
[Spring Petclinic Organization](https://github.com/spring-projects/spring-petclinic/issues/203) issue. So: get coding!!

Resources:

- [Spring Petclinic community](https://github.com/spring-petclinic) (GitHub organization)
- [DevTools in Spring Boot 1.3](https://spring.io/blog/2015/06/17/devtools-in-spring-boot-1-3) by Phil Webb (Pivotal)
- [Distributed Tracing with Spring Cloud Sleuth and Spring Cloud Zipkin](https://spring.io/blog/2016/02/15/distributed-tracing-with-spring-cloud-sleuth-and-spring-cloud-zipkin) by Josh Long (Pivotal)
- [Spring Boot 1.3 pour le web](https://www.youtube.com/watch?v=sR8PyhJa-Zw) (Spring Boot 1.3 for the web) by Brian Clozel and Stéphane Nicoll (Pivotal)
