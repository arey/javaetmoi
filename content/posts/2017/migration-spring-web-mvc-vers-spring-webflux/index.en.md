---
author: Antoine Rey
categories:
  - spring
thumbnail: spring-webflux.png
usePageBundles: true
date: "2017-12-07T17:26:12+00:00"
toc: true
summary: |-
  [**Spring WebFlux**](https://docs.spring.io/spring-framework/docs/5.0.1.RELEASE/spring-framework-reference/web-reactive.html#spring-webflux)
  is a **major feature** of **Spring Framework 5**. Shipped in its own Maven module (spring-webflux),
  this **new web framework** positions itself as an **alternative** **to Spring Web MVC.** The latter was designed on top of the Servlet API.
  Spring WebFlux was designed for **reactive applications**, with non-blocking, asynchronous, **low-latency** I/O,
  running on servers such as Netty, Undertow or Servlet 3.1+ containers.
  Spring WebFlux moves away from the one-thread-per-HTTP-request model
  and now relies on the [**Reactor**](https://projectreactor.io/) project to orchestrate request processing.
  Designed primarily to expose **REST APIs** backed by non-blocking NoSQL databases in microservice architectures,
  Spring WebFlux can also be used for web applications whose **UI** is rendered on the server side (e.g. with Thymeleaf or Freemarker).

  I recently migrated the [Kotlin and Spring Boot version of the Spring Petclinic demo application](http://github.com/spring-petclinic/spring-petclinic-kotlin)
  to Spring WebFlux. In this short post, I wanted to list the changes I made
  in [commit 279b2e7](https://github.com/spring-petclinic/spring-petclinic-kotlin/commit/279b2e7c58906d9a765e7229043c7d563f016b1c).
tags:
  - spring-mvc
  - spring-webflux
title: Migrating from Spring MVC to Spring WebFlux
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2017/12/migrating-from-spring-mvc-to-spring-webflux/

---
[![Spring WebFlux logo:left](spring-webflux.png)](spring-webflux.png)[**Spring WebFlux**](https://docs.spring.io/spring-framework/docs/5.0.1.RELEASE/spring-framework-reference/web-reactive.html#spring-webflux)
is a **major feature** of **Spring Framework 5**. Shipped in its own Maven module (spring-webflux),
this **new web framework** positions itself as an **alternative** **to Spring Web MVC.** The latter was designed on top of the Servlet API.
Spring WebFlux was designed for **reactive applications**, with non-blocking, asynchronous, **low-latency** I/O,
running on servers such as Netty, Undertow or Servlet 3.1+ containers.
Spring WebFlux moves away from the one-thread-per-HTTP-request model
and now relies on the [**Reactor**](https://projectreactor.io/) project to orchestrate request processing.
Designed primarily to expose **REST APIs** backed by non-blocking NoSQL databases in microservice architectures,
Spring WebFlux can also be used for web applications whose **UI** is rendered on the server side (e.g. with Thymeleaf or Freemarker).

I recently migrated the [Kotlin and Spring Boot version of the Spring Petclinic demo application](http://github.com/spring-petclinic/spring-petclinic-kotlin)
to Spring WebFlux. In this short post, I wanted to list the changes I made
in [commit 279b2e7](https://github.com/spring-petclinic/spring-petclinic-kotlin/commit/279b2e7c58906d9a765e7229043c7d563f016b1c).

## Dependency changes

The **Gradle build** was modified in 2 places:

1. The spring-boot-starter-web Spring Boot starter is replaced with **spring-boot-starter-webflux**
1. The **Expression Language** dependency (org.glassfish:javax.el) was added for the **tests**
   that require the Bean Validation support provided by Spring (LocalValidatorFactoryBean class).

Once the dependencies are resolved, the most noticeable change is that the **spring-webmvc JAR has been replaced by spring-webflux**.
Spring Web MVC relies on the Servlet API. As proof, all the classes of this module belong to the `org.springframework.web.servlet` package.
That is where you would find the **`DispatcherServlet`** and `ModelAndView` classes, for example. Spring WebFlux no longer uses them.

## An almost seamless migration

Spring WebFlux reuses the classes and annotations that Spring MVC developers know well:
`@Controller`, `@RequestMapping`, `@ModelAttribute`, `Model` and even `@InitBinder`.
Migrating production code to Spring WebFlux is therefore relatively simple.

The controllers must be adjusted so that they no longer use the classes of the `spring-webmvc` module.
These changes are spotted as early as the compilation phase.
In the example below, the `ModelAndView` class was replaced with the `Model` class:

Using `ModelAndView` with Spring Web MVC:

```java
@GetMapping("/owners/{ownerId}")
 fun showOwner(@PathVariable("ownerId") ownerId: Int): ModelAndView {
    val mav = ModelAndView("owners/ownerDetails")
    mav.addObject(this.owners.findById(ownerId))
    return mav
}

```

Code migrated to Spring WebFlux using the `Model` class:

```java
@GetMapping("/owners/{ownerId}")
fun showOwner(@PathVariable("ownerId") ownerId: Int, model: Model): String {
    model.addAttribute(this.owners.findById(ownerId))
    return "owners/ownerDetails"
}
```

During the migration, some incompatibilities were detected at runtime and when running the unit tests.
This was notably the case with the `ModelMap` class, which caused an error during parameter resolution:

_java.lang.IllegalStateException: Failed to invoke handler method with resolved arguments: \[0\]\[type=java.lang.Integer\]\[value=1\],\[1\]\[type=org.springframework.validation.support.BindingAwareConcurrentModel\]\[value={owner=org.springframework.samples.petclinic.owner.Owner@373c0f9b, types=\[bird, cat, dog, hamster, lizard, snake\]}\] on public java.lang.String org.springframework.samples.petclinic.owner.PetController.initUpdateForm(int,org.springframework.ui.ModelMap)_ _at org.springframework.web.reactive.result.method.InvocableHandlerMethod.lambda$invoke$0(InvocableHandlerMethod.java:160) ~\[spring-webflux-5.0.1.RELEASE.jar:5.0.1.RELEASE\]_ _at reactor.core.publisher.MonoFlatMap$FlatMapMain.onNext(MonoFlatMap.java:118) \[reactor-core-3.1.1.RELEASE.jar:3.1.1.RELEASE\]_

To fix this problem, the `ModelMap` class was replaced with `Model` in the request handlers.

Using `ModelMap` with Spring Web MVC:

```java
@GetMapping(value = "/pets/{petId}/edit")
 fun initUpdateForm(@PathVariable petId: Int, model: ModelMap): String {
     val pet = pets.findById(petId)
    model.put("pet", pet)
     return VIEWS_PETS_CREATE_OR_UPDATE_FORM
}

```

Replaced with the Model class in Spring WebFlux:

```java
@GetMapping(value = "/pets/{petId}/edit")
fun initUpdateForm(@PathVariable petId: Int, model: Model): String {
    val pet = pets.findById(petId)
    model.addAttribute("pet", pet)
    return VIEWS_PETS_CREATE_OR_UPDATE_FORM
}
```

## Refactoring the unit tests

The migration took more effort for the unit tests of the web layer. They had to be completely refactored.

Spring WebFlux no longer allows white-box testing of controllers. **The MockMvc class is gone**.
And it is now impossible to check the state of the model or the name of the view rendered by the controller.

To test controllers, Spring WebFlux offers the `WebTestClient` class,
the counterpart of the [WebClient](http://www.baeldung.com/spring-5-webclient) class for tests.
`WebTestClient` was primarily designed to test JSON responses. Testing HTML is less straightforward.
The Thymeleaf templates have to be evaluated, which at least has the advantage of testing them.
If you want to make XPath assertions, you need to normalize the HTML to XHTML (by closing the tags).

Taking the [OwnerControllerTest](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/d52b733dc1eabded1677622879a380b6a7b2ab3d/src/test/kotlin/org/springframework/samples/petclinic/owner/OwnerControllerTest.kt)
test class as an example, its header had to be modified in 3 places:

1. The `@WebMvcTest` annotation is replaced with `@WebFluxTest`
1. The `ThymeleafAutoConfiguration` configuration class was added
1. The injected `WebTestClient` bean replaces MockMvc

Header of a test class for a Spring Web MVC controller:

```java
@RunWith(SpringRunner::class)
 @WebMvcTest(OwnerController::class)
 class OwnerControllerTest {

    @Autowired
    lateinit private var mockMvc: MockMvc

```

Header of a test class migrated to Spring WebFlux:

```java
@RunWith(SpringRunner::class)
@WebFluxTest(OwnerController::class)
@Import(ThymeleafAutoConfiguration::class)
class OwnerControllerTest {

      @Autowired
    lateinit private var client: WebTestClient;

```

Let's now take a closer look at one of the test methods. For example, the one that tests the submission of an invalid form.
With Spring Web MVC, the assertions rely on the `attributeHasErrors` and `attributeHasFieldErrors` methods
of the object returned by the `model()` method:

```java
@Test
fun testProcessCreationFormHasErrors() {
    mockMvc.perform(post("/owners/new")
        .param("firstName", "Joe")
        .param("lastName", "Bloggs")
        .param("city", "London")
    )
        .andExpect(status().isOk)
    .andExpect(model().attributeHasErrors("owner"))
    .andExpect(model().attributeHasFieldErrors("owner", "address"))
    .andExpect(model().attributeHasFieldErrors("owner", "telephone"))
    .andExpect(view().name("owners/createOrUpdateOwnerForm"))
}
```

With Spring WebFlux, we **analyze the content of the generated HTML**.
The assertions are less precise here because the error messages are not tied to the input fields:

```java
@Test
fun testProcessCreationFormHasErrors() {
    val formData = LinkedMultiValueMap<String, String>(3)
    formData.put("firstName", Arrays.asList("Joe"))
    formData.put("lastName", Arrays.asList("Bloggs"))
    formData.put("city", Arrays.asList("London"))
    val res = client.post().uri("/owners/new")
            .header("Accept-Language", "en-US")
            .body(BodyInserters.fromFormData(formData))
            .exchange()
            .expectStatus().isOk
            .expectBody(String::class.java).returnResult()

    Assertions.assertThat(res.responseBody).contains("numeric value out of bounds (&lt;10 digits&gt;.&lt;0 digits&gt; expected")
    Assertions.assertThat(res.responseBody).contains("must not be empty")
}
```

When I migrated the [CrashControllerTest](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/d52b733dc1eabded1677622879a380b6a7b2ab3d/src/test/kotlin/org/springframework/samples/petclinic/system/CrashControllerTest.kt)
test, which checks that throwing a technical exception leads to a generic error page,
the **error.html template** could not be found after I had imported the **ErrorWebFluxAutoConfiguration** configuration class.
A (temporary?) workaround was to **rename it to error/5xx.html**.

## Startup

Once the code compiles and the unit tests are green, all that remains is to start the application.
In the logs, one significant change stands out:

```default
Netty started on port(s): 8080
```

It is no longer Tomcat but Netty that appears in the startup logs.
Netty is the default server chosen by Pivotal in Spring Boot to run Spring WebFlux applications.

## Going further

When a reactive application uses Spring WebFlux, 2 programming models are available to configure the web layer:

1. Using the **Spring MVC annotations**. This is the choice made for [spring-petclinic-kotlin](https://github.com/spring-petclinic/spring-petclinic-kotlin/)
   because it is the most transparent one for a migration.
1. Using functional programming through [**Functional Endpoints**](https://docs.spring.io/spring-framework/docs/5.0.1.RELEASE/spring-framework-reference/web-reactive.html#webflux-fn)
   to declare the routes and the HTTP request handlers.
   Spring Framework 5 comes with a new feature:
   the [Kotlin routing DSL](https://docs.spring.io/spring-framework/docs/5.0.0.RELEASE/spring-framework-reference/kotlin.html#webflux-functional-dsl).
   Using this DSL could make sense in [spring-petclinic-kotlin](https://github.com/spring-petclinic/spring-petclinic-kotlin/),
   at least for the REST part. Maybe the next step?

## Postscript

As Sébastien Deleuze pointed out in [Pull Request #9](https://github.com/spring-petclinic/spring-petclinic-kotlin/pull/9),
using Spring WebFlux with JPA can lead to scalability problems. JPA is a blocking API. A rollback to Spring MVC was carried out.
A complete migration to WebFlux would therefore require moving to a NoSQL database that supports non-blocking calls.
The UI would also have to be reworked to take advantage of data streaming.
Functionally, Petclinic does not really need it, so it is not a good fit for the WebFlux use case.

References:

- [Spring WebFlux](https://docs.spring.io/spring-framework/docs/5.0.1.RELEASE/spring-framework-reference/web-reactive.html#spring-webflux) (Spring Framework reference manual)
- [Project Reactor](https://projectreactor.io/) (official website)
- [GitHub commit](https://github.com/spring-petclinic/spring-petclinic-kotlin/commit/279b2e7c58906d9a765e7229043c7d563f016b1c)
  showing the differences between using Spring MVC and Spring WebFlux
- [Spring 5 WebClient](http://www.baeldung.com/spring-5-webclient) (Baeldung blog)
- [WebFlux Functional DSL](https://docs.spring.io/spring-framework/docs/5.0.0.RELEASE/spring-framework-reference/kotlin.html#webflux-functional-dsl)
  (Spring Framework reference manual)
