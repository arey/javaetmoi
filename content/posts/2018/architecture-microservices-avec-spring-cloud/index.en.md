---
author: Antoine Rey
categories:
  - spring
thumbnail: logo-spring-cloud.svg
# featureImage: 2018-08-24-Architecture-microservices-avec-Spring-Cloud.jpg
featureImageAlt: Microservices architecture with Spring Cloud
usePageBundles: true
date: "2018-10-04T05:58:31+00:00"
toc: true
featured: true
summary: |-
  In this post, I would like to introduce the various technical building blocks used to implement
  a [**microservices architecture**](https://martinfowler.com/articles/microservices.html)
  based on **Spring Boot**, **Spring Cloud**, **Netflix OSS** and **Docker**.
  To help me do so, I will rely on the [**Spring Petclinic Microservices**](https://github.com/spring-petclinic/spring-petclinic-microservices)
  demo application, which I had already briefly introduced [in 2016](http://javaetmoi.com/en/2016/12/discover-the-spring-petclinic-forks/)
  and which I recently migrated to Spring Cloud Finchley and Spring Boot 2.

  This fork was built from the monolithic application [spring-petclinic-angularjs](https://github.com/spring-petclinic/spring-petclinic-angularjs).
  The latter was split into several services, each responsible for one business domain of the veterinary clinic:
  the pets and their owners, their visits to the clinic, and the vets.

  In the end, Spring Petclinic Microservices is built around **small independent services** (a few hundred lines of code),
  running in **their own JVM** and communicating over HTTP through a **REST** **API**.
  These microservices are all written in **Java**, but we could have used **Kotlin** to develop some of them.
  As for the front end, it is coded in **JavaScript**.

  ## Technical architecture

  To work, the microservices that make up the Petclinic application rely on various technical building blocks,
  shown in the architecture diagram below:

  [![Spring Petclinic microservices architecture diagram with Spring Cloud](/2018/10/architecture-microservices-avec-spring-cloud/2018-08-24-Architecture-microservices-avec-Spring-Cloud.jpg)](/2018/10/architecture-microservices-avec-spring-cloud/2018-08-24-Architecture-microservices-avec-Spring-Cloud.jpg)

tags:
  - eureka
  - netflix-oss
  - ribbon
  - spring-boot
  - spring-cloud
  - zipkin
title: Microservices architecture with Spring Cloud
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2018/10/microservices-architecture-with-spring-cloud/

---
![Spring Cloud logo:right](logo-spring-cloud.png)

In this post, I would like to introduce the various technical building blocks used to implement
a [**microservices architecture**](https://martinfowler.com/articles/microservices.html)
based on **Spring Boot**, **Spring Cloud**, **Netflix OSS** and **Docker**.
To help me do so, I will rely on the [**Spring Petclinic Microservices**](https://github.com/spring-petclinic/spring-petclinic-microservices)
demo application, which I had already briefly introduced [in 2016](/en/2016/12/discover-the-spring-petclinic-forks/)
and which I recently migrated to Spring Cloud Finchley and Spring Boot 2.

This fork was built from the monolithic application [spring-petclinic-angularjs](https://github.com/spring-petclinic/spring-petclinic-angularjs).
The latter was split into several services, each responsible for one business domain of the veterinary clinic:
the pets and their owners, their visits to the clinic, and the vets.

In the end, Spring Petclinic Microservices is built around **small independent services** (a few hundred lines of code),
running in **their own JVM** and communicating over HTTP through a **REST** **API**.
These microservices are all written in **Java**, but we could have used **Kotlin** to develop some of them.
As for the front end, it is coded in **JavaScript**.

## Technical architecture

To work, the microservices that make up the Petclinic application rely on various technical building blocks,
shown in the architecture diagram below:

[![Spring Petclinic microservices architecture diagram with Spring Cloud](2018-08-24-Architecture-microservices-avec-Spring-Cloud.jpg)](2018-08-24-Architecture-microservices-avec-Spring-Cloud.jpg)

Note: to keep the diagram simple, the arrows starting from customers-service and visits-service can be transposed to their "xxx-services" counterparts.

Overview of the technical building blocks:

- In blue, the **3 back-end microservices** expose the application's features through a REST API.
  To provide horizontal scalability and fault tolerance, several instances of the same microservice can be started simultaneously.
  To be autonomous, each microservice has its own database.
  However, all the instances of a given microservice share the same database (which could be clustered).
  The JavaScript front end does not call these 3 microservices directly: it goes through the **front microservice**, the **API Gateway**,
  which is also in charge of serving the static resources (JavaScript code, HTML and CSS pages).
- In green, we find the **infrastructure microservices**:

  - The **Eureka service registry** lets microservices register themselves and then communicate without knowing each other's IP addresses in advance.
  - The microservices (as well as the other servers) load their application configuration from the **Config Server**.
    The configuration files are versioned in the
    [spring-petclinic-microservices-config](https://github.com/spring-petclinic/spring-petclinic-microservices-config/) GitHub repository.
  - Optionally, the traces of the various calls can be sent to the **Zipkin distributed logging server**.

Finally, to monitor and administer the various microservices, Ops can count on the **Spring Boot Admin server**.

## Spring Boot, tailor-made for microservices

Although it is not one of the [Java microframeworks](https://www.e4developer.com/2018/06/02/the-rise-of-java-microframeworks/),
Spring Boot lends itself perfectly to microservices development thanks to its many strengths:

1. Generation of a **microservice packaged as a JAR**. This JAR includes the web server (Servlet container or Netty).
   The microservice only needs a plain JVM to run.
1. A smaller code base thanks to **much** **lighter configuration** of the various frameworks
   (in Petclinic: Spring MVC, Spring Data JPA, EhCache).
   Spring Boot detects the frameworks present on the classpath and configures them automatically. Additional starters extend this feature.
1. **Monitoring** and **management** of microservices in production through REST endpoints exposed by the **Actuators**.

Each of the 4 business microservices, **customers**, **vets**, **visits** and **api-gateway**, is an application in the Spring Boot sense.
Each has its own Maven module containing a few Java classes and configuration files.

For example, the [spring-petclinic-visits-service](https://github.com/spring-petclinic/spring-petclinic-microservices/tree/v2.0.3/spring-petclinic-visits-service)
module has 4 classes:

1. [VisitsServiceApplication](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/v2.0.3/spring-petclinic-visits-service/src/main/java/org/springframework/samples/petclinic/visits/VisitsServiceApplication.java):
   the microservice's main class, annotated with `@SpringBootApplication` as well as the Spring Cloud annotation `@EnableDiscoveryClient`,
   whose purpose we will see later on.
1. [Visit](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/v2.0.3/spring-petclinic-visits-service/src/main/java/org/springframework/samples/petclinic/visits/model/Visit.java):
   a JPA entity representing a visit and referencing the pet by its ID (rather than its Java type) to keep the microservices decoupled.
1. [VisitRepository](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/v2.0.3/spring-petclinic-visits-service/src/main/java/org/springframework/samples/petclinic/visits/model/VisitRepository.java):
   a Spring Data JPA interface implementing the Repository pattern and giving access to the visits stored in a relational database (HSQLDB or MySQL).
1. [VisitResource](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/v2.0.3/spring-petclinic-visits-service/src/main/java/org/springframework/samples/petclinic/visits/web/VisitResource.java):
   a REST controller exposing an API to create a visit and list a pet's visits.
   Using Lombok annotations makes the code lighter, but is by no means mandatory.

As you can see, apart from the Spring Cloud annotation `@EnableDiscoveryClient`,
the Java code of this microservice looks like a perfectly ordinary Spring Boot REST application.
One significant difference lies in their Maven configuration (pom.xml) and their application configuration (.yml).

## Integrating Spring Cloud

To work together in a distributed environment, these microservices rely on a set of tools provided by Spring Cloud:
centralized configuration management, automated discovery of the other microservices, load balancing and API routing.

Integrating these Spring Cloud features into a Spring Boot application starts with declaring Spring Cloud starters in the pom.xml.
To use these starters without worrying about their version, a prerequisite is to **import the spring-cloud-dependencies BOM**
(e.g. the [parent pom](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/pom.xml) of Spring Petclinic Microservices):

```xhtml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>${spring-cloud.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

In all of the Petclinic microservices, we started by adding the `spring-cloud-starter-config` starter,
which fetches the application configuration from the configuration server:

```xhtml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```

## Spring Cloud configuration

By convention, the configuration of a Spring Boot application is centralized in the `application.properties` (or `application.yml`) configuration file.
Through the context hierarchy mechanism, a Spring Cloud application initializes a bootstrap context
that loads its configuration from the `bootstrap.yml` file.

The `bootstrap.yml` file is minimalist. It contains the name of the microservice and the URL of the configuration server.
Here is an example from vets-service:

```yaml
spring:
  cloud:
    config:
      uri: http://localhost:8888
  application:
    name: vets-service
```

During development, running vets-service (and the other microservices) requires a configuration server to be started locally on port 8888.
On startup, the microservice fetches the rest of its configuration
(complementing `application.properties/yml` and `bootstrap.yml`) from the configuration server.
Note that the URL of the configuration server must be known and cannot be discovered at runtime.

## Configuration server

The [configuration server](https://cloud.spring.io/spring-cloud-config/single/spring-cloud-config.html) used by Petclinic
is a server developed by the engineers at Pivotal. It is an integral part of the Spring Cloud offering.
This server can be shared by all the microservices of an information system.
The entire **application configuration** is **versioned** in a Git repository.
Changing the configuration no longer requires rebuilding or redeploying the applications. A simple restart is enough.
With the @RefreshScope annotation or the EnvironmentChangeEvent event, when the application has been designed for it,
you can even change the configuration of Spring beans on the fly.

The config server is packaged as a Spring Cloud JAR.
Creating the [spring-petclinic-config-server](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/spring-petclinic-config-server/)
module took a little dev work:

1. Generate a minimalist Spring Boot application (for example via [https://start.spring.io](https://start.spring.io))
1. Include a dependency on the `spring-cloud-config-server` artifact:

```xhtml
<dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-config-server</artifactId>
</dependency>
```

3. Add the `@EnableConfigServer` annotation to the main class.

Its configuration file,
[bootstrap.yml](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/v2.0.3/spring-petclinic-config-server/src/main/resources/bootstrap.yml),
contains the port 8888 used earlier, but above all the URL of the Git repo hosting the configuration files:

```yaml
server.port: 8888
spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/spring-petclinic/spring-petclinic-microservices-config
---
spring:
  profiles: local
  cloud:
    config:
      server:
        git:
          uri: file:///${GIT_REPO}
```

During the development phase, you do not need to push your configuration changes to the remote Git repository to test them.
The "local" Spring profile lets you fetch the files from a Git repository local to the dev machine by passing these 2 parameters to the JVM:

`-Dspring.profiles.active=local -DGIT_REPO=/projects/spring-petclinic-microservices-config`

For simplicity's sake, neither access to the repository nor access to the configuration server has been secured.
This is of course necessary in an enterprise setting. The content of the configuration files (such as passwords) can also be encrypted.
I refer you to the [documentation](https://cloud.spring.io/spring-cloud-config/single/spring-cloud-config.html) for all the available options.

Once started, the configuration server makes the configuration available through a REST API exposing several endpoints:

```sh
/{application}/{profile}[/{label}]
/{application}-{profile}.yml
/{label}/{application}-{profile}.yml
/{application}-{profile}.properties
/{label}/{application}-{profile}.properties
```

Back to our example: when it starts on a dev machine (with Spring's "default" profile active), the vets-service application
fetches its configuration with a GET on the URL [http://localhost:8888/vets-service-default.yml](http://localhost:8888/vets-service-default.yml).
A browser, a curl command or Postman would return the following response:

```yaml
eureka:
  instance:
    instance-id: ${spring.application.name}:${random.uuid}
logging:
  level:
    org:
      springframework: INFO
management:
  security:
    enabled: false
petclinic:
  database: hsqldb
server:
  port: 0
spring:
  cloud:
    refresh:
      refreshable: false
  datasource:
    data: classpath*:db/hsqldb/data.sql
    schema: classpath*:db/hsqldb/schema.sql
  jpa:
    hibernate:
      ddl-auto: none
  sleuth:
    sampler:
      percentage: 1.0
vets:
  cache:
    heap-size: 100
    ttl: 60
```

When processing the request, the configuration server merges the content of 2 files from the Git repository:

1. [`application.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices-config/blob/master/application.yml):
   the configuration common to all microservices
1. [`vets-service.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices-config/blob/master/vets-service.yml):
   the configuration specific to the vets-service application

The server also takes into account the Spring profile(s) active on the caller's side (but not the one declared in `application.properties`).

The vets-service startup logs confirm this behavior:

```default
c.c.c.ConfigServicePropertySourceLocator : Fetching config from server at : http://localhost:8888
c.c.c.ConfigServicePropertySourceLocator : Located environment: name=vets-service, profiles=[default], label=null, version=0361c87037425c4d4ee4614fe0df06640de479a2, state=null
b.c.PropertySourceBootstrapConfiguration : Located property source: CompositePropertySource {name='configService', propertySources=[MapPropertySource {name='configClient'}, MapPropertySource {name='https://github.com/spring-petclinic/spring-petclinic-microservices-config/vets-service.yml (document #1)'}, MapPropertySource {name='https://github.com/spring-petclinic/spring-petclinic-microservices-config/vets-service.yml (document #0)'}, MapPropertySource {name='https://github.com/spring-petclinic/spring-petclinic-microservices-config/application.yml (document #0)'}]}
```

The vets-service startup fails a few milliseconds later. Its configuration has been loaded, but it cannot register with the service registry.

## Eureka service registry

To communicate, microservices must be able to locate each other. In a microservices architecture hosted in the cloud,
we can hardly anticipate the number of instances of a given microservice (which depends on the load),
or even where they will be deployed (and therefore on which IP and port they will be reachable).
This is where the **Eureka server** comes into play: it **connects the microservices with each other**. Each microservice will:

1. **Register** on startup, then periodically give a sign of life (a heartbeat every 30 seconds)
1. **Retrieve the address of its dependencies** from an identifier, in this case the application name declared through the `spring.application.name` property
   (e.g. vets-service) in `bootstrap.yml` (loaded before `application.properties`)

Eureka is one of the Netflix OSS projects supported by Spring Cloud.
As we did for the configuration server, we need to set up a Eureka server
([spring-petclinic-discovery-server](https://github.com/spring-petclinic/spring-petclinic-microservices/tree/master/spring-petclinic-discovery-server) module).
This is very simple:

1. Start from a blank Spring Boot application
1. Declare the `spring-cloud-starter-netflix-eureka-server` artifact
1. Add the `@EnableEurekaServer` annotation to the main class
1. Declare the `spring-cloud-starter-config` artifact and configure the address of the configuration server (same as for all the microservices)

Configure the Eureka server through the
[`discovery-server.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices-config/blob/master/discovery-server.yml) file
(the file name matches the application name, _spring.application.name_):

```yaml
eureka:
  instance:
    hostname: localhost
  client:
    registerWithEureka: false
    fetchRegistry: false
    serviceUrl:
      defaultZone: http://${eureka.instance.hostname}:${server.port}/eureka/
```

We tell the server to operate in the default geographical zone and not to register with other Eureka instances.
In production, running redundant Eureka instances would improve fault tolerance and keep Eureka from being a Single Point of Failure (SPOF).
At this stage, the Eureka server can be started.

Each microservice must then embed a **Eureka client** responsible for talking to the Eureka server:

1. Start by declaring the `spring-cloud-starter-netflix-eureka-client` starter
1. On the microservice's main class, add the `@EnableDiscoveryClient` annotation we caught a glimpse of on the
   [VisitsServiceApplication](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/v2.0.3/spring-petclinic-visits-service/src/main/java/org/springframework/samples/petclinic/visits/VisitsServiceApplication.java)
   class.

The [@EnableDiscoveryClient](https://github.com/spring-cloud/spring-cloud-commons/blob/master/spring-cloud-commons/src/main/java/org/springframework/cloud/client/discovery/EnableDiscoveryClient.java)
annotation activates the Eureka implementation of the Spring Cloud
[DiscoveryClient](https://github.com/spring-cloud/spring-cloud-commons/blob/master/spring-cloud-commons/src/main/java/org/springframework/cloud/client/discovery/DiscoveryClient.java)
interface, responsible for registering the microservice and locating its peers.
Note that Spring Cloud supports other service registries: [Consul by HashiCorp](https://www.consul.io/)
and [Apache Zookeeper](https://zookeeper.apache.org/).

In the startup logs of the `vets-service` microservice, the Eureka registration phase comes last:

```default
o.s.c.n.eureka.InstanceInfoFactory       : Setting initial instance status as: STARTING
com.netflix.discovery.DiscoveryClient    : Initializing Eureka in region us-east-1
c.n.d.s.r.aws.ConfigClusterResolver      : Resolving eureka endpoints via configuration
com.netflix.discovery.DiscoveryClient    : Disable delta property : false
com.netflix.discovery.DiscoveryClient    : Single vip registry refresh property : null
com.netflix.discovery.DiscoveryClient    : Force full registry fetch : false
com.netflix.discovery.DiscoveryClient    : Application is null : false
com.netflix.discovery.DiscoveryClient    : Registered Applications size is zero : true
com.netflix.discovery.DiscoveryClient    : Application version is -1: true
com.netflix.discovery.DiscoveryClient    : Getting all instance registry info from the eureka server
com.netflix.discovery.DiscoveryClient    : The response status is 200
com.netflix.discovery.DiscoveryClient    : Starting heartbeat executor: renew interval is: 30
c.n.discovery.InstanceInfoReplicator     : InstanceInfoReplicator onDemand update allowed rate per min is 4
com.netflix.discovery.DiscoveryClient    : Discovery Client initialized at timestamp 1537461549479 with initial instances count: 7
o.s.c.n.e.s.EurekaServiceRegistry        : Registering application vets-service with eureka with status UP
com.netflix.discovery.DiscoveryClient    : Saw local status change event StatusChangeEvent [timestamp=1537461549493, current=UP, previous=STARTING]
com.netflix.discovery.DiscoveryClient    : DiscoveryClient_VETS-SERVICE/vets-service:3e3fe9e1-071c-447f-94ca-2050dee7af2a: registering service...
o.s.s.p.vets.VetsServiceApplication      : Started VetsServiceApplication in 10.272 seconds (JVM running for 10.821)
com.netflix.discovery.DiscoveryClient    : DiscoveryClient_VETS-SERVICE/vets-service:3e3fe9e1-071c-447f-94ca-2050dee7af2a - registration status: 204
```

The Eureka server comes with a small monitoring interface, available locally at [http://localhost:8761/](http://localhost:8761/).
It shows the status of the various microservices and their number of instances:
[![Spring Cloud Eureka dashboard with the registered microservices](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Eureka.png)](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Eureka.png)

At this stage, we have seen how to register a microservice with the Eureka registry, but not yet how to call one microservice from another.

## Calling a microservice

In Petclinic, the API Gateway front microservice centralizes the calls to the REST APIs of the 3 back-end microservices.
It can be likened to a [Backend for Frontend](https://samnewman.io/patterns/architectural/bff/).
It handles CORS issues while providing load balancing.

For example, when the user wants to view an owner's details page, the JavaScript code in the browser calls the URL:
`http://localhost:8080/api/gateway/owners/1`

The Spring MVC REST controller
[ApiGatewayController](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/8513779b791de694c54816d29f5c8df9fbf59183/spring-petclinic-api-gateway/src/main/java/org/springframework/samples/petclinic/api/boundary/web/ApiGatewayController.java)
is responsible for processing this HTTP request. It delegates the processing to the
[CustomersServiceClient](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/8513779b791de694c54816d29f5c8df9fbf59183/spring-petclinic-api-gateway/src/main/java/org/springframework/samples/petclinic/api/application/CustomersServiceClient.java)
service, which in turn makes a REST call to the `customers-service` microservice:

```java
public class CustomersServiceClient {

    private final RestTemplate loadBalancedRestTemplate;

    public OwnerDetails getOwner(final int ownerId) {
        return loadBalancedRestTemplate.getForObject("http://customers-service/owners/{ownerId}", OwnerDetails.class, ownerId);
    }
}
```

The host in the URL is peculiar: it is neither a domain name, nor a server name, nor even an IP address.
Here, we use the ID of the microservice, the one used to register with the Eureka server.
The other peculiarity is the name given to the bean instance of type
[RestTemplate](https://github.com/spring-projects/spring-framework/blob/master/spring-web/src/main/java/org/springframework/web/client/RestTemplate.java)
(a Spring Web class): `loadBalancedRestTemplate`.

In the Spring configuration of the
[ApiGatewayApplication](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/387f824fd9f4ce6e1693b43eec9fc35867fc9f3e/spring-petclinic-api-gateway/src/main/java/org/springframework/samples/petclinic/api/ApiGatewayApplication.java)
microservice, the RestTemplate bean is annotated with the Spring Cloud annotation
[@LoadBalanced](https://github.com/spring-cloud/spring-cloud-commons/blob/master/spring-cloud-commons/src/main/java/org/springframework/cloud/client/loadbalancer/LoadBalanced.java):

```java
@Bean
@LoadBalanced
RestTemplate loadBalancedRestTemplate() {
    return new RestTemplate();
}
```

Transparently for the developer, the
[@LoadBalanced](https://github.com/spring-cloud/spring-cloud-commons/blob/master/spring-cloud-commons/src/main/java/org/springframework/cloud/client/loadbalancer/LoadBalanced.java)
annotation configures the
[RestTemplate](https://github.com/spring-projects/spring-framework/blob/master/spring-web/src/main/java/org/springframework/web/client/RestTemplate.java)
to use a client-side load balancer. The default implementation of
[LoadBalancerClient](https://github.com/spring-cloud/spring-cloud-commons/blob/master/spring-cloud-commons/src/main/java/org/springframework/cloud/client/loadbalancer/LoadBalancerClient.java)
is [**Netflix Ribbon**](https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-ribbon.html).
The [LoadBalancerAutoConfiguration](https://github.com/spring-cloud/spring-cloud-commons/blob/55c7833e4cc80b6eeaaaf4c1c1da8308f9ada27f/spring-cloud-commons/src/main/java/org/springframework/cloud/client/loadbalancer/LoadBalancerAutoConfiguration.java)
configuration class takes care of setting the
[LoadBalancerInterceptor](https://github.com/spring-cloud/spring-cloud-commons/blob/master/spring-cloud-commons/src/main/java/org/springframework/cloud/client/loadbalancer/LoadBalancerInterceptor.java)
interceptor on the
[RestTemplate](https://github.com/spring-projects/spring-framework/blob/master/spring-web/src/main/java/org/springframework/web/client/RestTemplate.java).

This interceptor calls the Eureka service to locate the available instances of `customers-service`.
It then applies the **round-robin algorithm** to call each instance in turn and thus spread the load.
Other algorithms are of course available in Ribbon (they all implement the
[IRule](https://github.com/Netflix/ribbon/blob/master/ribbon-loadbalancer/src/main/java/com/netflix/loadbalancer/IRule.java) interface).

Note: programmatically, thanks to the
[@EnableDiscoveryClient](https://github.com/spring-cloud/spring-cloud-commons/blob/master/spring-cloud-commons/src/main/java/org/springframework/cloud/client/discovery/EnableDiscoveryClient.java)
annotation, you can query the Eureka service to manually retrieve the list of available instances and use the host/port tuple of ServiceInstance:

```java
@Autowired
private DiscoveryClient discoveryClient;
…
List<ServiceInstance> instances = discoveryClient.getInstances("customers-service");
```

## Routing calls

The API Gateway front microservice centralizes the calls from the browser. Although it can act as an aggregator,
most calls are intended directly for the back-end microservices: it is a 1-to-1 mapping.
There is little point in developing REST controllers that merely forward the request to the back ends.

To avoid any boilerplate code, Spring Cloud Netflix offers the **Zuul proxy**. Enabled through the
[**@EnableZuulProxy**](https://github.com/spring-cloud/spring-cloud-netflix/blob/v2.0.0.RELEASE/spring-cloud-netflix-zuul/src/main/java/org/springframework/cloud/netflix/zuul/EnableZuulProxy.java)
annotation, Zuul forwards the requests received by the API Gateway to the back-end microservices.
It acts as a **reverse proxy** (as Apache or Nginx would).

To use Zuul, you need to add the `spring-cloud-starter-netflix-zuul` starter to the spring-petclinic-api-gateway module:

```xhtml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-zuul</artifactId>
</dependency>
```

The routes are configured in the
[`api-gateway.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices-config/blob/master/api-gateway.yml) file, an excerpt of which is shown here:

```yaml
zuul:
  prefix: /api
  ignoredServices: '*'
  routes:
    vets-service: /vet/**
    visits-service: /visit/**
    customers-service: /customer/**
    api-gateway: /gateway/**
```

The request [http://localhost:8080/api/vet/vets](http://localhost:8080/api/vet/vets) is automatically routed by Zuul
to [http://vets-service/vets](http://vets-service/vets). Internally, the proxy uses Eureka to locate the instances of `vets-service`.

## Administration console

The Eureka server provides an interface for viewing the list of registered and available microservices.
That is nice, but not enough to administer all the applications of an information system.
Developed by codecentric AG, [**Spring Boot Admin**](https://github.com/codecentric/spring-boot-admin) is a community project
for **monitoring** and **administering** **Spring Boot applications** deployed in production.
Developed in Vue.js, the Spring Boot Admin UI calls Spring Boot's **Actuators** to find out the state of the applications.
With its Spring Cloud support, it interfaces directly with Eureka to retrieve the list of Spring Boot applications.

The features offered by Spring Boot Admin include:

- Viewing the **status** of each application
- Retrieving various **metrics**: JVM, memory, Micrometer.io, connection pool, cache...
- Viewing **build** information: creation date, Git commit sha1, Maven GAV...
- Managing **logs**: downloading log files, changing the log level on the fly
- Managing **heap dumps**: viewing and downloading
- When an application changes state, **notifications** by email, Slack, Hipchat, PagerDuty...

Petclinic integrates Spring Boot Admin in the
[spring-petclinic-admin-server](https://github.com/spring-petclinic/spring-petclinic-microservices/tree/master/spring-petclinic-admin-server) module.

Starting from a rudimentary Spring Cloud application, 2 Maven dependencies were added:

```xhtml
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-server</artifactId>
    <version>${spring-boot-admin.version}</version>
</dependency>
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-server-ui</artifactId>
    <version>${spring-boot-admin.version}</version>
</dependency>
```

The `@EnableAdminServer` annotation was added to the main class:

```java
@Configuration
@EnableAutoConfiguration
@EnableAdminServer
@EnableDiscoveryClient
public class SpringBootAdminApplication {
    public static void main(String[] args) {
        SpringApplication.run(SpringBootAdminApplication.class, args);
    }
}
```

On the client side, a dependency on Jolokia was added to the pom.xml files. Jolokia exposes JMX beans over HTTP.

```xhtml
<dependency>
    <groupId>org.jolokia</groupId>
    <artifactId>jolokia-core</artifactId>
</dependency>
```

Spring Boot Admin relies on the various Actuators provided by Spring Boot: heapdump, threaddump, loggers, scheduledtasks...
Since Spring Boot 2, for security reasons, only the health and info Actuators are exposed by default.
The other actuators must be enabled explicitly. The following line was added to the
[`application.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices-config/blob/master/application.yml) configuration file:
management.endpoints.web.exposure.include: "\*"

Once started, Spring Boot Admin is available at [http://localhost:9090/](http://localhost:9090/):

[![Spring Boot Admin interface with the list of microservices](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Spring-Boot-Admin-1.png)](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Spring-Boot-Admin-1.png)

Selecting one of the 2 customers-service instances gives access to the various administration tools,
such as resource consumption tracking (memory, threads, CPU) shown here:

[![Spring Boot Admin: monitoring the memory, threads and CPU of a microservice instance](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Spring-Boot-Admin-3.png)](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Spring-Boot-Admin-3.png)

Spring Boot Admin is not limited to displaying information in pretty graphs.
An administrator can change the log level of a Logback logger. The level change is immediate. No restart is needed.

[![Spring Boot Admin: dynamic management of Logback log levels](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Spring-Boot-Admin-2.png)](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Spring-Boot-Admin-2.png)

## Distributed tracing

To trace and debug the HTTP calls between our microservices, a **distributed tracing** mechanism was set up
using the **Spring Cloud Sleuth** client and the **Zipkin** server.
The graphical interface of the **Zipkin** server lets you view the call stacks and the dependencies between microservices.

In practice, the Zipkin server is deployed as a Docker image. Customizing it is no longer supported by the dev team.
In Petclinic, for simplicity's sake, it was integrated in the
[spring-petclinic-tracing-server](https://github.com/spring-petclinic/spring-petclinic-microservices/tree/master/spring-petclinic-tracing-server)
module as a Spring Boot application configured with the deprecated `@EnableZipkinServer` annotation.

The interface is available at: [http://localhost:9411/zipkin/](http://localhost:9411/zipkin/)
[![Zipkin interface for viewing distributed traces between microservices](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Zipkin-1.png)](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Zipkin-1.png)

Over a given period of time, Zipkin can generate a dependency diagram between microservices:

[![Dependency diagram between microservices in Zipkin](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Zipkin-2.png)](2018-08-24-Architecture-microservices-avec-Spring-Cloud-Zipkin-2.png)

## Containerization

The Petclinic architecture relies on a set of **8 microservices**, all based on Spring Boot.
Delivered as a simple **JAR**, they only need a plain **Java 8 JRE** to be deployed.
To deploy Petclinic on a **cloud** provider with a **Container as a Service** (CaaS) offering,
the microservices must be packaged as Docker images.
Petclinic comes with an example of Docker packaging for a local deployment (on the dev machine) using **Docker Compose**.

In the [parent POM](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/pom.xml),
the `buildDocker` Maven profile builds the Docker images using Spotify's Maven plugin: ./mvnw clean install -PbuildDocker

Once the images are built, you can start them all with a single command: docker-compose up

The Docker images are all based on the same
[Dockerfile](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker/Dockerfile)
(note that the ENTRYPOINT is redefined in the
[`docker-compose.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker-compose.yml)):

```yaml
FROM openjdk:8
VOLUME /tmp
ADD https://raw.githubusercontent.com/vishnubob/wait-for-it/master/wait-for-it.sh wait-for-it.sh
RUN bash -c 'chmod +x wait-for-it.sh'
ARG ARTIFACT_NAME
ARG EXPOSED_PORT
ADD ${ARTIFACT_NAME}.jar /app.jar
ENV SPRING_PROFILES_ACTIVE docker
RUN bash -c 'touch /app.jar'
EXPOSE ${EXPOSED_PORT}
ENTRYPOINT ["java", "-XX:+UnlockExperimentalVMOptions", "-XX:+UseCGroupMemoryLimitForHeap", "-Djava.security.egd=file:/dev/./urandom","-jar","/app.jar"]
```

Introduced in Java 8 update 131, the experimental **UseCGroupMemoryLimitForHeap** flag (unlocked with **UnlockExperimentalVMOptions**)
tells the JVM to **limit its heap to 1/4 of the memory allocated to the container** (if Xmx is not specified).
It works hand in hand with the **mem\_limit** parameter specified in the
[`docker-compose.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker-compose.yml) for each Docker image.

Another particularity of the Dockerfile is the use of the
[**wait-for-it.sh**](https://raw.githubusercontent.com/vishnubob/wait-for-it/master/wait-for-it.sh) script.
Indeed, **the startup order of the microservices matters**: the Configuration server must be started first,
followed by the service registry and the Zipkin server. The other microservices can then be started simultaneously.
The [wait-for-it.sh](https://raw.githubusercontent.com/vishnubob/wait-for-it/master/wait-for-it.sh) script waits for a web application to become available.
In the [`docker-compose.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker-compose.yml),
the entrypoint of the _discovery-server_ container waits for the _config-server_ to be started before starting its JVM:
entrypoint: `["./wait-for-it.sh","config-server:8888","--timeout=60","--","java", ...]`

The Spring Boot applications start with the **docker Spring profile**.
In the Spring Cloud configuration file of each microservice, this profile overrides the default values used for a deployment outside a container.
Let's take as an example an excerpt from the
[`customers-service.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices-config/blob/master/customers-service.yml) configuration file:

```yaml
---
spring:
  profiles: docker
  zipkin:
    baseUrl: http://tracing-server:9411
server:
  port: 8081
eureka:
  client:
    serviceUrl:
      defaultZone: http://discovery-server:8761/eureka/
```

We can see that:

- The HTTP port is hard-coded and set to 8081. Indeed, Docker Compose only starts a single instance of `customers-service`.
  Its port number does not need to be dynamically allocated by Spring Boot.
- The URLs of the Eureka server and the Zipkin server reference the **container\_name** and **ports** parameters of the
  [`docker-compose.yml`](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/docker-compose.yml).

## Conclusion

This long post has shown us how to set up a microservices architecture using Spring Boot, Spring Cloud and Netflix OSS.
As a basis, we used the "[Spring Petclinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices)"
demo application created by **Maciej Szarliński**. Many improvements are already planned:

1. [Collecting metrics with Micrometer and Prometheus](https://github.com/spring-petclinic/spring-petclinic-microservices/issues/103)
1. [Support for JDK 10 and 11](https://github.com/spring-petclinic/spring-petclinic-microservices/issues/102)
1. [Using the Feign client instead of RestTemplate](https://github.com/spring-petclinic/spring-petclinic-microservices/pull/74)

This is a community project: your contributions are welcome.
Finally, for those who are interested, other forks of Spring Petclinic exist.
I refer you to this [earlier post](/en/2016/12/discover-the-spring-petclinic-forks/) for a general overview.

Resources:

- [Git repo spring-petclinic/spring-petclinic-microservices of the Spring Petclinic Microservices application](https://github.com/spring-petclinic/spring-petclinic-microservices/)
- [Git repo spring-petclinic/spring-petclinic-microservices-config with the Spring Petclinic Microservices configuration](https://github.com/spring-petclinic/spring-petclinic-microservices-config)
- [Microservices a definition of this new architectural term (Martin Fowler)](https://martinfowler.com/articles/microservices.html)
- [The rise of Java microframeworks (E4developer)](https://www.e4developer.com/2018/06/02/the-rise-of-java-microframeworks/)
- [Spring Cloud Config official documentation](https://cloud.spring.io/spring-cloud-config/single/spring-cloud-config.html)
- [Appréhendez l'architecture Microservices](https://openclassrooms.com/fr/courses/4668056-construisez-des-microservices/5122300-apprehendez-larchitecture-microservices)
  (Understanding microservices architecture, OpenClassrooms)
