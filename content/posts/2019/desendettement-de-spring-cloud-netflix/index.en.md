---
author: Antoine Rey
categories:
  - experience-report
  - spring
date: "2019-11-28T08:37:31+00:00"
toc: true
thumbnail: spring-cloud-netflix.png
usePageBundles: true
summary: |-
  The [Spring Cloud Netflix](https://spring.io/projects/spring-cloud-netflix) project makes it easier to integrate various projects
  from the [Netflix OSS](https://netflix.github.io/) suite into Spring Boot / Spring Cloud applications:
  Eureka, Zuul 1, Ribbon, Hystrix, Archaius, Feign.
  Until 2018, the [Spring Petclinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) project,
  which I maintain, used the first 4 of these.

  However, some of the long-standing Netflix OSS projects are no longer actively developed. They have entered maintenance mode.
  This is notably the case for [Hystrix](https://github.com/Netflix/Hystrix#hystrix-status), Zuul 1 and Ribbon.
  In December 2018, when announcing the
  [release of Spring Cloud Greenwich RC1](https://spring.io/blog/2018/12/12/spring-cloud-greenwich-rc1-available-now),
  Pivotal recommended migrating to third-party projects and new Spring Cloud modules:

  | Current component                 | Replacement                                     |
  |-----------------------------------|-------------------------------------------------|
  | Hystrix                           | Resilience4j                                    |
  | Hystrix Dashboard / Turbine       | Micrometer + Monitoring System                  |
  | Ribbon                            | Spring Cloud Loadbalancer                       |
  | Zuul 1                            | Spring Cloud Gateway                            |
  | Archaius 1                        | Spring Boot external config + Spring Cloud Config|

  This article walks through the different steps of the migration.
  I hope you will find it useful if you have the same road ahead of you.
tags:
  - hystrix
  - resilience4j
  - ribbon
  - spring-cloud
  - zuul
title: Paying off Spring Cloud Netflix technical debt
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2019/11/paying-off-spring-cloud-netflix-technical-debt/

---
[![Spring Cloud Netflix logo:left](spring-cloud-netflix.png)](spring-cloud-netflix.png)The
[Spring Cloud Netflix](https://spring.io/projects/spring-cloud-netflix) project makes it easier to integrate various projects
from the [Netflix OSS](https://netflix.github.io/) suite into Spring Boot / Spring Cloud applications:
Eureka, Zuul 1, Ribbon, Hystrix, Archaius, Feign.
Until 2018, the [Spring Petclinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) project,
which I maintain, used the first 4 of these.

However, some of the long-standing Netflix OSS projects are no longer actively developed. They have entered maintenance mode.
This is notably the case for [Hystrix](https://github.com/Netflix/Hystrix#hystrix-status), Zuul 1 and Ribbon.
In December 2018, when announcing the
[release of Spring Cloud Greenwich RC1](https://spring.io/blog/2018/12/12/spring-cloud-greenwich-rc1-available-now),
Pivotal recommended migrating to third-party projects and new Spring Cloud modules:

| Current component                 | Replacement                                     |
|-----------------------------------|-------------------------------------------------|
| Hystrix                           | Resilience4j                                    |
| Hystrix Dashboard / Turbine       | Micrometer + Monitoring System                  |
| Ribbon                            | Spring Cloud Loadbalancer                       |
| Zuul 1                            | Spring Cloud Gateway                            |
| Archaius 1                        | Spring Boot external config + Spring Cloud Config|

In Spring Petclinic Microservices, only Eureka is spared and keeps playing its role of service registry.
Paying off the debt by moving to **Resilience4j**, **Micrometer**, **Spring Cloud Loadbalancer** and **Spring Cloud Gateway**
was the natural choice (issue [#117](https://github.com/spring-petclinic/spring-petclinic-microservices/issues/117)).

This article walks through the different steps of the migration.
I hope you will find it useful if you have the same road ahead of you.

## From Zuul 1 to Spring Cloud Gateway

As pointed out in the article
[Rate Limiting In Spring Cloud Gateway With Redis](https://piotrminkowski.wordpress.com/2019/11/15/rate-limiting-in-spring-cloud-gateway-with-redis/),
with 2028 stars (as of November 22, 2019), **Spring Cloud Gateway** is the 2nd most popular project in the
[Spring Cloud](https://github.com/spring-cloud) galaxy, behind Spring Cloud Netflix.
It was designed to succeed the Zuul proxy and acts as an API Gateway for microservices architectures.
Built around a reactive architecture,
[Spring Cloud Gateway requires Spring WebFlux, Netty and the Reactor project](https://cloud.spring.io/spring-cloud-static/spring-cloud-gateway/2.2.0.RC2/reference/html/).

The migration of Spring Petclinic Microservices from Zuul 1 to [Spring Cloud Gateway](https://spring.io/projects/spring-cloud-gateway)
took shape in [Pull Request #125](https://github.com/spring-petclinic/spring-petclinic-microservices/pull/125).

1. In the pom.xml of the spring-petclinic-api-gateway module, the first step was to change starters:
   from spring-cloud-starter-netflix-zuul to **spring-cloud-starter-gateway**

- The second step required migrating from Spring Web to **Spring Webflux**.
  An extremely simple step, since it just means removing the `spring-boot-starter-web` starter from the `pom.xml`.
  The Spring Webflux dependency is pulled in transitively by `spring-cloud-starter-gateway`
- The `@EnableZuulProxy` annotation was **removed** from the main class
- Following the migration to Spring Webflux, the _/static/index.html_ home page was no longer mapped to /  
  The workaround was to declare a Router. See [Spring Boot issue #9785](https://github.com/spring-projects/spring-boot/issues/9785)
- Finally, the **Zuul** **routing** **rules** declared in the application.yml file had to be **converted** to Spring Cloud Gateway

Initial Zuul configuration:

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

Spring Cloud Gateway configuration:

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: vets-service
          uri: lb://vets-service
          predicates:
            - Path=/api/vet/**
          filters:
            - StripPrefix=2
        - id: visits-service
          uri: lb://visits-service
          predicates:
            - Path=/api/visit/**
          filters:
            - StripPrefix=2
        - id: customers-service
          uri: lb://customers-service
          predicates:
            - Path=/api/customer/**
          filters:
            - StripPrefix=2
```

The **`StripPrefix`** filter takes as its parameter the number of path parts to strip from the HTTP request
before it is forwarded to the target microservice.  
Example: when a request reaches the gateway with the URL
[http://localhost:8080/api/customer/owners](http://localhost:8080/api/customer/owners),
the `/owners` request is passed on to the _customers-service_ microservice (without the `/api/customer`).

Note that the `/api/gateway` route served by the
[ApiGatewayController](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/spring-petclinic-api-gateway/src/main/java/org/springframework/samples/petclinic/api/boundary/web/ApiGatewayController.java)
REST controller no longer needs to be declared.

## From Ribbon to Spring Cloud Reactive LoadBalancer

**[Spring Cloud LoadBalancer](https://cloud.spring.io/spring-cloud-static/spring-cloud-commons/2.2.0.RC2/reference/html/#spring-cloud-loadbalancer)**
was [incubated](https://github.com/spring-cloud-incubator/spring-cloud-loadbalancer)
before being integrated into the **Spring Cloud Commons** project.
It abstracts the use of a client-side load balancer and works with Spring RestTemplate, Spring WebClient and Spring WebFlux WebClient.
Under the hood, Spring Cloud LoadBalancer relies on Ribbon when the latter is detected on the classpath and is not disabled.
Otherwise, it **has its own load balancer implementation**.

When upgrading to **Spring Cloud Hoxton**, a **warning** at application **startup** **advises you to stop using** **Ribbon**
to orchestrate the distribution of calls, because Spring Cloud Ribbon is now in maintenance mode:

``2019-11-13 18:32:41.670  WARN [api-gateway,,,] 79015 --- [  restartedMain] BlockingLoadBalancerClientRibbonWarnLogger : You already have RibbonLoadBalancerClient on your classpath. It will be used by default. As Spring Cloud Ribbon is in maintenance mode. We recommend switching to BlockingLoadBalancerClient instead. In order to use it, set the value of `spring.cloud.loadbalancer.ribbon.enabled` to `false` or remove spring-cloud-starter-netflix-ribbon from your project.``

Using Spring Cloud LoadBalancer's native load balancer required **excluding** several **Ribbon**-related **dependencies**:

- `spring-cloud-starter-netflix-ribbon`
- `spring-cloud-netflix-ribbon`
- `ribbon-eureka`

```xml
<dependency>
     <groupId>org.springframework.cloud</groupId>
     <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
     <exclusions>
         <exclusion>
             <groupId>org.springframework.cloud</groupId>
             <artifactId>spring-cloud-starter-netflix-ribbon</artifactId>
         </exclusion>
         <exclusion>
             <groupId>org.springframework.cloud</groupId>
             <artifactId>spring-cloud-netflix-ribbon</artifactId>
         </exclusion>
         <exclusion>
             <groupId>com.netflix.ribbon</groupId>
             <artifactId>ribbon-eureka</artifactId>
         </exclusion>
     </exclusions>
 </dependency>
```

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-netflix-ribbon</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

There was no need to add the **spring-cloud-starter-loadbalancer** starter,
because it is pulled in transitively by the spring-cloud-starter-netflix-eureka-client starter.

In my case, using the `BlockingLoadBalancerClient` was not possible because Spring Cloud Gateway requires non-blocking APIs.
Here is the proof, stack trace included:

```text
java.lang.IllegalStateException: block()/blockFirst()/blockLast() are blocking, which is not supported in thread reactor-http-nio-2
	|_ checkpoint ⇢ HTTP GET "/api/gateway/owners/6"[ExceptionHandlingWebHandler]
Stack trace:
		at reactor.core.publisher.BlockingSingleSubscriber.blockingGet(BlockingSingleSubscriber.java:77)
		at reactor.core.publisher.Mono.block(Mono.java:1663)
		at org.springframework.cloud.loadbalancer.blocking.client.BlockingLoadBalancerClient.choose(BlockingLoadBalancerClient.java:86)
		at org.springframework.cloud.loadbalancer.blocking.client.BlockingLoadBalancerClient.execute(BlockingLoadBalancerClient.java:51)
		at org.springframework.cloud.client.loadbalancer.LoadBalancerInterceptor.intercept(LoadBalancerInterceptor.java:58)
		at org.springframework.http.client.InterceptingClientHttpRequest$InterceptingRequestExecution.execute(InterceptingClientHttpRequest.java:93)
		at brave.spring.web.TracingClientHttpRequestInterceptor.intercept(TracingClientHttpRequestInterceptor.java:51)
		at org.springframework.cloud.sleuth.instrument.web.client.LazyTracingClientHttpRequestInterceptor.intercept(TraceWebClientAutoConfiguration.java:308)
		at org.springframework.http.client.InterceptingClientHttpRequest$InterceptingRequestExecution.execute(InterceptingClientHttpRequest.java:93)
		at org.springframework.http.client.InterceptingClientHttpRequest.executeInternal(InterceptingClientHttpRequest.java:77)
		at org.springframework.http.client.AbstractBufferingClientHttpRequest.executeInternal(AbstractBufferingClientHttpRequest.java:48)
		at org.springframework.http.client.AbstractClientHttpRequest.execute(AbstractClientHttpRequest.java:53)
		at org.springframework.web.client.RestTemplate.doExecute(RestTemplate.java:742)
		at org.springframework.web.client.RestTemplate.execute(RestTemplate.java:677)
		at org.springframework.web.client.RestTemplate.getForObject(RestTemplate.java:318)
		at org.springframework.samples.petclinic.api.application.CustomersServiceClient.getOwner(CustomersServiceClient.java:33)
```

Using `RestTemplate` to call 2 microservices and then aggregate their results was no longer possible
(note that the Zipkin client still uses it, but asynchronously, in a thread other than those managed by Reactor).
I therefore had to migrate to the **reactive** version, **`WebClient`**.

## From Spring RestTemplate to Spring WebFlux WebClient

Just like `RestTemplate`, **`WebClient`** can be automatically configured to use a LoadBalancerClient
through the `@LoadBalanced` annotation:

```java
@Bean
@LoadBalanced
public WebClient.Builder loadBalancedWebClientBuilder() {
    return WebClient.builder();
}
```

The
[ApiGatewayController](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/spring-petclinic-api-gateway/src/main/java/org/springframework/samples/petclinic/api/boundary/web/ApiGatewayController.java)
`@RestController` exposing the _/owners/{ownerId}_ REST API changes its signature:
it now returns a `Mono<OwnerDetails>` instead of an _OwnerDetails_.

Using the `WebClient.Builder` declared above takes a little practice when it comes to chaining remote calls
and enriching a first response with a second one.  
Here is a simplified example call:

```java
@Autowired
private WebClient.Builder webClientBuilder;

@GetMapping(value = "owners/{ownerId}")
public Mono<OwnerDetails> getOwnerDetails(final @PathVariable int ownerId) {
    return webClientBuilder.build().get()
        .uri("http://customers-service/owners/{ownerId}", ownerId)
        .retrieve()
        .bodyToMono(OwnerDetails.class)
        .flatMap(owner ->
            webClientBuilder.build()
                .get()
                .uri("http://visits-service/pets/visits?petId={petId}", joinIds(owner.getPetIds()))
                .retrieve()
                .bodyToMono(Visits.class)
                .map(addVisitsToOwner(owner))
        );
}

private String joinIds(List<Integer> petIds) {
    return petIds.stream().map(Object::toString).collect(joining(","));
}

private Function<Visits, OwnerDetails> addVisitsToOwner(OwnerDetails owner) {
    return visits -> {
        owner.getPets()
            .forEach(pet -> pet.getVisits()
                .addAll(visits.getItems().stream()
                    .filter(v -> v.getPetId() == pet.getId())
                    .collect(Collectors.toList()))
            );
        return owner;
    };
}
```

Migrating from `RestTemplate` to `WebClient` is good. Updating the unit tests is even better.
The [MockRestServiceServer](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/test/web/client/MockRestServiceServer.html)
class used until then has no equivalent for WebClient.
[The Spring Framework documentation suggests using OkHttp MockWebServer](https://docs.spring.io/spring-framework/docs/current/spring-framework-reference/web-reactive.html#webflux-client-testing).
If you are interested, you can see it in action in the
[VisitsServiceClientIntegrationTest](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/spring-petclinic-api-gateway/src/test/java/org/springframework/samples/petclinic/api/application/VisitsServiceClientIntegrationTest.java)
test class.

## From Netflix Hystrix to Spring Cloud Circuit Breaker and Resilience 4J

Like Spring Cloud LoadBalancer, **Spring Cloud Circuit Breaker** is part of the **Spring Cloud Commons** project.
Started after Hystrix was retired, Spring Cloud Circuit Breaker lets you **abstract away the circuit breaker implementation**.
It supports 4 implementations: Hystrix, Resilience4J, Sentinel and Spring Retry.

**Resilience4J** is the implementation recommended by Spring, so it is the one I used.
That said, switching to another library should only require a bit of configuration.

The migration to Spring Cloud Circuit Breaker starts with some Maven configuration:

1. Add 2 Maven dependencies:
   1. `org.springframework.cloud:spring-cloud-starter-circuitbreaker-reactor-resilience4j`
   1. `io.github.resilience4j:resilience4j-micrometer` (this dependency makes it possible to send metrics to Prometheus)
1. Exclude spring-cloud-netflix-hystrix from the `spring-cloud-starter-netflix-eureka-client` artifact
1. Remove the `org.springframework.cloud:spring-cloud-starter-netflix-hystrix` dependency

The `@EnableCircuitBreaker` annotation is not needed for Resilience4j. It was removed from the main class.

Declaring the `defaultCustomizer` **bean** lets you specify the default configuration
for all the Resilience4j circuit breakers used in the application:

```java
/**
  * Default Resilience4j circuit breaker configuration
  */
 @Bean
 public Customizer<ReactiveResilience4JCircuitBreakerFactory> defaultCustomizer() {
     return factory -> factory.configureDefault(id -> new Resilience4JConfigBuilder(id)
         .circuitBreakerConfig(CircuitBreakerConfig.ofDefaults())
         .timeLimiterConfig(TimeLimiterConfig.custom().timeoutDuration(Duration.ofSeconds(4)).build())
         .build());
 }
```

By declaring other Spring beans, you can configure certain circuit breakers specifically, by their ID.

Using a circuit breaker involves the **`ReactiveCircuitBreakerFactory`** factory created by Spring Boot.
The [ApiGatewayController](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/spring-petclinic-api-gateway/src/main/java/org/springframework/samples/petclinic/api/boundary/web/ApiGatewayController.java)
class was adapted: the `Mono<Visits>` returned by the `getVisitsForPets` service goes through a transform operation.
The `getOwnerDetails` **`ReactiveCircuitBreaker`** is now in charge of executing the rest of the flow
and handling application exceptions or timeouts, in which case it routes to a **fallback method**.
In our case, when the visits service is unreachable or too slow, we consider that the pet has had no visits.

```java
private final ReactiveCircuitBreakerFactory cbFactory;

@GetMapping(value = "owners/{ownerId}")
 public Mono<OwnerDetails> getOwnerDetails(final @PathVariable int ownerId) {
     return customersServiceClient.getOwner(ownerId)
         .flatMap(owner ->
             visitsServiceClient.getVisitsForPets(owner.getPetIds())
                 .transform(it -> {
                     ReactiveCircuitBreaker cb = cbFactory.create("getOwnerDetails");
                     return cb.run(it, throwable -> emptyVisitsForPets());
                 })
                 .map(addVisitsToOwner(owner))
         );
 }
```

```java
private Mono<Visits> emptyVisitsForPets() {
    return Mono.just(new Visits());
}
```

The
[ApiGatewayControllerTest](https://github.com/spring-petclinic/spring-petclinic-microservices/blob/master/spring-petclinic-api-gateway/src/test/java/org/springframework/samples/petclinic/api/boundary/web/ApiGatewayControllerTest.java)
unit test makes sure that the circuit breaker is operational:

```java
@ExtendWith(SpringExtension.class)
@WebFluxTest(controllers = ApiGatewayController.class)
@Import(ReactiveResilience4JAutoConfiguration.class)
class ApiGatewayControllerTest {

    @MockBean
    private CustomersServiceClient customersServiceClient;

    @MockBean
    private VisitsServiceClient visitsServiceClient;

    @Autowired
    private WebTestClient client;

    /**
     * Test Resilience4j fallback method
     */
    @Test
    void getOwnerDetails_withServiceError() {
        OwnerDetails owner = new OwnerDetails();
        PetDetails cat = new PetDetails();
        cat.setId(20);
        cat.setName("Garfield");
        owner.getPets().add(cat);
        Mockito
            .when(customersServiceClient.getOwner(1))
            .thenReturn(Mono.just(owner));

        Mockito
            .when(visitsServiceClient.getVisitsForPets(Collections.singletonList(cat.getId())))
            .thenReturn(Mono.error(new ConnectException("Simulate error")));

        client.get()
            .uri("/api/gateway/owners/1")
            .exchange()
            .expectStatus().isOk()
            .expectBody()
            .jsonPath("$.pets[0].name").isEqualTo("Garfield")
            .jsonPath("$.pets[0].visits").isEmpty();
    }

}
```

Following this migration, the microservice exposing the Hystrix Dashboard was simply deleted.
The Micrometer / Prometheus / Grafana integration had already been done and explained in a previous post:
[Dockerized Grafana dashboard](/en/2019/03/dockerized-grafana-dashboard/).
What remains is to modify the Grafana dashboard to display the metrics reported by Resilience4j.

## Conclusion

Started under Greenwich, paying off the Zuul, Ribbon and Hystrix debt was completed in
[Spring Petclinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) one year later,
following the release of Spring Cloud Hoxton RC2.
Functionally, nothing has changed for the user. But technically, we now rely on an up-to-date stack that has, I hope, a bright future.
The application's source code is available to all developers looking for inspiration from a
**concrete implementation of Spring Cloud Gateway, Spring Cloud Loadbalancer and Spring Cloud Circuit Breaker**.

References:

- [Spring Cloud Gateway - Reference manual](https://cloud.spring.io/spring-cloud-static/spring-cloud-gateway/2.2.0.RC2/reference/html/) (Pivotal)
- [Spring Cloud Gateway - Configuring a simple route](https://dzone.com/articles/spring-cloud-gateway-configuring-a-simple-route) (DZone)
- [Spring Cloud LoadBalancer - Reference manual](https://cloud.spring.io/spring-cloud-static/spring-cloud-commons/2.2.0.RC2/reference/html/#spring-cloud-loadbalancer) (Pivotal)
- [Spring Cloud Circuit Breaker - Reference manual](https://cloud.spring.io/spring-cloud-static/spring-cloud-commons/2.2.0.RC2/reference/html/#spring-cloud-circuit-breaker) (Pivotal)
- [Introducing Spring Cloud Circuit Breaker](https://spring.io/blog/2019/04/16/introducing-spring-cloud-circuit-breaker) (Pivotal)
