---
author: Antoine Rey
categories:
  - experience-report
  - spring
date: "2025-04-13T16:55:14+00:00"
toc: true
featured: true
thumbnail: logo/logo-quarkus.svg
usePageBundles: true
summary: |-
  Spring and Quarkus in the same Git repository, or almost. Intrigued?<br>
  A few months ago, reading Antonio Goncalves's excellent
  **book [Understanding Quarkus 2.x](https://agoncal.teachable.com/p/ebook-understanding-quarkus)**
  made me want to get some hands-on practice with this alternative to Spring Boot.
  And when it comes to learning a new technology, what could be more motivating than setting yourself a goal?
  So I took on the challenge of migrating to Quarkus the Spring Boot demo application I know so well.
  Once migrated, the application had to remain **functionally equivalent**.<br>
  With their [quarkus-petclinic](https://github.com/redhat-developer-demos/quarkus-petclinic) repo, Red Hat had done the exercise before me.
  Unfortunately, the Git history was squashed, leaving no trace of the migration path they followed.
  So I spent 3 months working on a new fork that I am proud to present to you:
  [**quarkus-spring-petclinic**](https://github.com/arey/quarkus-spring-petclinic).
  Now part of the Spring Petclinic community, this fork has two goals:

  1. Show how to **migrate a Spring Boot 3.4 application to Quarkus 3.21** with minimal effort and by changing as little code as possible
  2. Use the **Spring extensions** provided by **Quarkus** to keep a link with the Spring world,
     while highlighting the Quarkus team's effort to support Spring, a key framework of the Java ecosystem

  Four **Spring extensions for Quarkus** are used: **Spring DI**, **Spring Web**, **Spring Data JPA** and **Spring Cache**.<br>
  The biggest change was porting the HTML page templating from **Thymeleaf** to **Qute**.

  As I am a Quarkus beginner, the code may not follow all the best practices advocated by the Quarkus dev team. I apologize in advance.
  If you would like to contribute and set things straight,
  [issues](https://github.com/spring-petclinic/quarkus-spring-petclinic/issues)
  and [Pull Requests](https://github.com/spring-petclinic/quarkus-spring-petclinic/pulls) are welcome.

  The [full diff](https://github.com/spring-petclinic/quarkus-spring-petclinic/compare/spring-boot-version...v3.21.0)
  between the Spring Boot and Quarkus versions of Petclinic can be viewed on GitHub.

  ![List of owners in the Quarkus version of Spring Petclinic](/2025/04/spring-petclinic-sous-extensions-quarkus/word-image-2443-1.png)
tags:
  - quarkus
  - spring-boot
title: Spring Petclinic with Quarkus Spring extensions
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2025/04/spring-petclinic-with-quarkus-spring-extensions/

---
Spring and Quarkus in the same Git repository, or almost. Intrigued?  
A few months ago, reading Antonio Goncalves's excellent
**book [Understanding Quarkus 2.x](https://agoncal.teachable.com/p/ebook-understanding-quarkus)**
made me want to get some hands-on practice with this alternative to Spring Boot.
And when it comes to learning a new technology, what could be more motivating than setting yourself a goal?
So I took on the challenge of migrating to Quarkus the Spring Boot demo application I know so well.
Once migrated, the application had to remain **functionally equivalent**.  
With their [quarkus-petclinic](https://github.com/redhat-developer-demos/quarkus-petclinic) repo, Red Hat had done the exercise before me.
Unfortunately, the Git history was squashed, leaving no trace of the migration path they followed.
So I spent 3 months working on a new fork that I am proud to present to you:
[**quarkus-spring-petclinic**](https://github.com/arey/quarkus-spring-petclinic).
Now part of the Spring Petclinic community, this fork has two goals:

1. Show how to **migrate a Spring Boot 3.4 application to Quarkus 3.21** with minimal effort and by changing as little code as possible
1. Use the **Spring extensions** provided by **Quarkus** to keep a link with the Spring world,
   while highlighting the Quarkus team's effort to support Spring, a key framework of the Java ecosystem

Four **Spring extensions for Quarkus** are used: **Spring DI**, **Spring Web**, **Spring Data JPA** and **Spring Cache**.  
The biggest change was porting the HTML page templating from **Thymeleaf** to **Qute**.

As I am a Quarkus beginner, the code may not follow all the best practices advocated by the Quarkus dev team. I apologize in advance.
If you would like to contribute and set things straight,
[issues](https://github.com/spring-petclinic/quarkus-spring-petclinic/issues)
and [Pull Requests](https://github.com/spring-petclinic/quarkus-spring-petclinic/pulls) are welcome.

![List of owners in the Quarkus version of Spring Petclinic](word-image-2443-1.png)

The [full diff](https://github.com/spring-petclinic/quarkus-spring-petclinic/compare/spring-boot-version...v3.21.0)
between the Spring Boot and Quarkus versions of Petclinic can be viewed on GitHub.

## Maven and Gradle build configuration

Spring Petclinic supports the 2 main **build** platforms of the Java ecosystem, namely **Maven** and **Gradle**.
For each Spring Boot dependency, the table below lists the equivalent used in the Quarkus version:

| **Spring Boot dependencies** | **Matching Quarkus dependencies** | **Comment** |
|---|---|---|
| `spring-boot-starter-actuator` | `quarkus-smallrye-health` | [SmallRye Health](https://github.com/smallrye/smallrye-health/) is an implementation of [MicroProfile Health](https://github.com/eclipse/microprofile-health/). |
| `spring-boot-starter-cache` | `quarkus-spring-cache` | Spring Cache extension for Quarkus<br>Quarkus uses Caffeine by default. |
| `spring-boot-starter-data-jpa` | `quarkus-spring-data-jpa`<br>`quarkus-narayana-jta` | Spring Data JPA extension for Quarkus<br>Quarkus relies on Hibernate ORM and Panache. The JTA transaction manager has to be added manually. |
| `spring-boot-starter-web` | `quarkus-spring-web`<br>`quarkus-rest-jackson` | The Spring Web extension for Quarkus requires quarkus-rest-jackson or quarkus-resteasy-jackson. |
| `spring-boot-starter-validation` | `quarkus-hibernate-validator` | The Spring Boot and Quarkus versions of Petclinic both rely on Hibernate Validator. |
| `spring-boot-starter-thymeleaf` | `quarkus-rest-qute` | No direct match, because Quarkus uses Qute for templating. |
| `spring-boot-starter-test` | `quarkus-junit5`<br>`quarkus-junit5-mockito`<br>`quarkus-test-h2`<br>`rest-assured` | Rest Assured replaces MockMvc for testing REST controllers. |
| `h2` | `quarkus-jdbc-h2` | |
| `mysql-connector-j` | `quarkus-jdbc-mysql` | In addition to the JDBC drivers, pulls in the Agroal connection pool, which replaces HikariCP. |
| `postgresql` | `quarkus-jdbc-postgresql` | |
| `webjars-locator-lite` | `quarkus-web-dependency-locator` | Useful for webjars. |
| `spring-boot-devtools` | | No direct match. Quarkus includes dev mode by default. |
| `spring-boot-docker-compose` | | Used by the `PostgresIntegrationTests` integration test.<br>No equivalent on the Quarkus side, which natively knows how to start Docker containers when no configuration is specified. |
| `(spring-core and spring-beans)` | `quarkus-spring-di` | Support for Spring dependency injection annotations, but pulling in ArC, a lightweight CDI implementation specific to Quarkus. |
| | `quarkus-container-image-docker` | Creation of multi-platform Docker images. |

The dependencies on the 2 **webjars**, **bootstrap** and **font-awesome**, remained unchanged.  
The migration followed a bottom-up approach: start from the persistence layer and work up to the presentation layer.

## Adapting the Spring Data JPA layer

The [Spring Data JPA extension](https://quarkus.io/guides/spring-data-jpa) for Quarkus has the advantage of letting you keep
the **naming conventions of Spring Data JPA repository interfaces**.
Under the hood, the implementation is generated with **[Panache](https://quarkus.io/guides/hibernate-orm-panache)**.
The migrated repositories can still implement the **JpaRepository** and **ListCrudRepository** interfaces,
and use the Spring Data **Page** and **Pageable** interfaces for pagination.

This port preserved 90% of the existing code in Spring Petclinic's persistence layer. Personally, I found it stricter than the original.
Case in point, here is a first example that is possible with Spring Data JPA but does not work with Quarkus:
declaring on the OwnerRepository interface the findPetTypes method, which handles JPA entities of type PetType and not of type Owner.  
The following error was raised during the build:


> Query annotations may only use interfaces to map results to non-entity types.
> Offending query string is "SELECT ptype FROM PetType ptype ORDER BY ptype.name" on method findPetTypes
> of Repository org.springframework.samples.petclinic.owner.OwnerRepository


The error messages are not explicit. So, to debug and find the cause, I had to temporarily add the following dependency:

```xml
<dependency>
  <groupId>io.quarkus</groupId>
  <artifactId>quarkus-spring-data-jpa-deployment</artifactId>
</dependency>
```

The workaround was simply to split the
[OwnerRepository](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java)
interface in two. The
[PetTypeRepository](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/PetTypeRepository.java)
interface was added and is responsible for accessing PetType entities. This gives us better decoupling.

A second case that misbehaves with Quarkus:

```java
public interface VetRepository extends Repository<Vet, Integer> {
	Collection<Vet> findAll();
}
```

Quarkus throws the following exception:

```text
Caused by: io.quarkus.spring.data.deployment.UnableToParseMethodException: Method 'findAll' of repository 'org.springframework.samples.petclinic.vet.VetRepository' cannot be parsed as there is no proper 'By' clause in the name.
```

Quarkus only generates the **findAll()** method if its return type is **List** or **Iterable**.
With **Collection**, it is handled as a query derived from its name by the
[**MethodNameParser**](https://github.com/quarkusio/quarkus/blob/main/extensions/spring-data-jpa/deployment/src/main/java/io/quarkus/spring/data/deployment/MethodNameParser.java)
class, which expects a `By` clause. The fix was trivial: change the return type to **List**.

One last minor change to the persistence layer: the unchecked exception **DataAccessException** is not supported by Quarkus.
It was therefore removed from the method signatures of the Repository interfaces.

Once migrated, the
[OwnerRepository](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/OwnerRepository.java)
interface has no ties to Quarkus or Panache. It keeps its **imports** of **Spring Data Commons** and **Spring Data JPA** classes:

```java
package org.springframework.samples.petclinic.owner;

import java.util.Optional;

import jakarta.annotation.Nonnull;
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.data.jpa.repository.JpaRepository;

public interface OwnerRepository extends JpaRepository<Owner, Integer> {

	Page<Owner> findByLastNameStartingWith(String lastName, Pageable pageable);

	Optional<Owner> findById(@Nonnull Integer id);

	Page<Owner> findAll(Pageable pageable);
```

## Adapting the SQL scripts

Migrating the Spring Data JPA repositories is good. Testing them is better.
The Quarkus Spring Petclinic unit tests use the H2 embedded database.  
Running the [data.sql](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/resources/db/h2/data.sql)
script failed with the following error:

```text
Caused by: org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Intégrité référentielle violation de contrainte: "FK35UIBOYRPFN1BNDRR5JORCJ0M: PUBLIC.VET_SPECIALTIES FOREIGN KEY(SPECIALTY_ID) REFERENCES PUBLIC.SPECIALTIES(ID) (4)"
Referential integrity constraint violation: "FK35UIBOYRPFN1BNDRR5JORCJ0M: PUBLIC.VET_SPECIALTIES FOREIGN KEY(SPECIALTY_ID) REFERENCES PUBLIC.SPECIALTIES(ID) (4)"; SQL statement:
INSERT INTO vet_specialties VALUES (4, 2) [23506-230]
```

This difference in behavior is explained by the fact that Quarkus uses Hibernate to generate the DDL script that creates the schema,
rather than directly using the
[schema.sql](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/resources/db/h2/schema.sql) DDL script.
The column order differs between the DDL script generated by Hibernate and the existing SQL script.
I found no way to use the schema.sql script.
[Apparently I am not the only one](https://github.com/quarkusio/quarkus/discussions/30193).
If you have an idea, you can contribute to [issue #8](https://github.com/spring-petclinic/quarkus-spring-petclinic/issues/8).

While waiting for a solution, I modified the SQL script to specify the column names in the INSERT statement, which is good practice anyway:

![Adding the column names to the INSERT statements of the data.sql script](word-image-2443-2.png)

## Porting the AssertJ tests to Hamcrest

For unit tests, Quarkus recommends **JUnit 5**, which Spring Petclinic already uses. JUnit assertions are limited.
Where Spring Petclinic uses the [AssertJ](https://docs.assertj.dev/) library,
Quarkus recommends [**Hamcrest**](https://hamcrest.org/JavaHamcrest/).
According to [issue #38689](https://github.com/quarkusio/quarkus/issues/38689) "Include AssertJ with Quarkus releases",
AssertJ support in Quarkus does not seem to be planned.

Migrating Hamcrest matchers to AssertJ assertions can be made easier by the OpenRewrite recipe
[MigrateHamcrestToAssertJ](https://docs.openrewrite.org/recipes/java/testing/hamcrest/migratehamcresttoassertj).
The reverse is not true. This is where GitHub Copilot or Codeium makes the job easier.
You migrate a first test, and the AI helps you with the rest.

Example with the `shouldFindSingleOwnerWithPet()` method from the
[ClinicServiceTests](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/test/java/org/springframework/samples/petclinic/service/ClinicServiceTests.java)
class:

Before the migration, with AssertJ:

```java
@Test
void shouldFindSingleOwnerWithPet() {
	Optional<Owner> optionalOwner = this.owners.findById(1);
	assertThat(optionalOwner).isPresent();
	Owner owner = optionalOwner.get();
	assertThat(owner.getLastName()).startsWith("Franklin");
	assertThat(owner.getPets()).hasSize(1);
	assertThat(owner.getPets().get(0).getType()).isNotNull();
	assertThat(owner.getPets().get(0).getType().getName()).isEqualTo("cat");
}
```

After the migration, with Hamcrest:

```java
@Test
void shouldFindSingleOwnerWithPet() {
	Optional<Owner> optionalOwner = this.owners.findById(1);
	assertThat(optionalOwner.isPresent(), is(true));
	Owner owner = optionalOwner.get();
	assertThat(owner.getLastName(), startsWith("Franklin"));
	assertThat(owner.getPets(), hasSize(1));
	assertThat(owner.getPets().get(0).getType(), notNullValue());
	assertThat(owner.getPets().get(0).getType().getName(), is(equalTo("cat")));
}
```

## Switching to the @TestTransaction annotation

In the test classes that call Repositories, the `org.springframework.transaction.annotation.Transactional` annotation
from the `spring-tx` module was replaced by `io.quarkus.test.TestTransaction` from the `quarkus-test-common` module.
These annotations roll back the transaction at the end of a test method, leaving the database unchanged for the next test.

Example with the `shouldInsertOwner()` method from the
[ClinicServiceTests](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/test/java/org/springframework/samples/petclinic/service/ClinicServiceTests.java)
class:

```java
@Test
@TestTransaction
void shouldInsertOwner() {
	Page<Owner> owners = this.owners.findByLastNameStartingWith("Schultz", pageable);
	int found = (int) owners.getTotalElements();

	Owner owner = new Owner();
	owner.setFirstName("Sam");
	owner.setLastName("Schultz");
	owner.setAddress("4, Evans Street");
	owner.setCity("Wollongong");
	owner.setTelephone("4444444444");
	this.owners.save(owner);
	assertThat(owner.getId(), is(not(0)));

	owners = this.owners.findByLastNameStartingWith("Schultz", pageable);
	assertThat(owners.getTotalElements(), is(equalTo(found + 1L)));
}
```

## From DataJpaTest to QuarkusTest

To test JPA Repositories, Spring Boot provides the `@DataJpaTest` annotation, which automates the configuration of test classes.
Among other things, it takes care of starting an in-memory H2 embedded database, creating its schema and loading a test dataset.

To get a similar result with Quarkus, the `@DataJpaTest` annotation was replaced by 2 annotations:

```java
@QuarkusTest
@QuarkusTestResource(H2DatabaseTestResource.class)
class ClinicServiceTests {
```

The `@QuarkusTestResource` annotation references the `H2DatabaseTestResource` class
(provided by the `io.quarkus:quarkus-test-h2` artifact), which is in charge of starting / stopping an H2 server.

By default, the Spring Petclinic application starts an H2 database, the same one used for the tests.
The `quarkus.datasource.db-kind` property in the
[application.properties](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/resources/application.properties)
file was set to **h2**:

```properties
quarkus.datasource.db-kind=h2
quarkus.hibernate-orm.log.sql=true
quarkus.hibernate-orm.sql-load-script=db/${quarkus.datasource.db-kind}/data.sql
```

As for the `quarkus.hibernate-orm.sql-load-script` property, it made it possible to reuse the existing DML script
[data.sql](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/resources/db/h2/data.sql),
which inserts some **test data**.

At this stage of the migration to Quarkus, the unit tests of the persistence layer and of the service layer pass.

## Internationalization

Support for internationalization (**i18n** to its friends) is incomplete in Spring Petclinic
(see issue [#1854](https://github.com/spring-projects/spring-petclinic/issues/1854)).
The [**messages**](https://github.com/spring-petclinic/quarkus-spring-petclinic/tree/v3.21.0/src/main/resources/messages)
**resource bundle** contains several translation properties files.
The keys are used in some Thymeleaf templates (e.g. welcome) and for error messages (e.g. required, typeMismatch.birthDate).
This resource bundle could be reused in the Quarkus version.

Qute offers a [**type-safe resource bundle mechanism**](https://quarkus.io/guides/qute-reference#type-safe-message-bundles)
based on the `@MessageBundle` annotation. The
[AppMessages](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/system/AppMessages.java)
class was added to Petclinic. Here is an excerpt with 3 keys:

```java
import io.quarkus.qute.i18n.Message;
import io.quarkus.qute.i18n.MessageBundle;

@MessageBundle(value = "messages", locale = "en")
public interface AppMessages {

  @Message
  String welcome();

	@Message
	String required();

	@Message
	String typeMismatch_birthDate();
```

Property key names do not seem to accept the **dot character** (e.g. `@Message(key = "typeMismatch.birthDate")`).
Some keys therefore had to be renamed (e.g. `typeMismatch.birthDate` to `typeMismatch_birthDate`).

At runtime, the Quarkus resource bundle can be used in a Qute template through the message bundle's namespace. Example:

```html
 {#for err in errors}
  {#if err == 'notFound'}
    <p>{messages:notFound}</p>
  {#else}
    <p>{err}</p>
  {/if}
{/for}
```

The same resource bundle can also be used from a REST controller. Creating the
[I18nHelper](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/system/I18nHelper.java)
class makes it possible to use the **Accept-Language** HTTP header dynamically:

```java
@GetMapping("/")
public TemplateInstance processFindForm(@RequestParam(defaultValue = "1") int page, @RequestParam String lastName,
		@HeaderParam("Accept-Language") String language) {
	Page<Owner> ownersResults = findPaginatedForOwnersLastName(page, lastName);

if (ownersResults.isEmpty()) {
	// no owners found
	String notFound = I18nHelper.lookupAppMessages(language).notFound();
	return OwnerTemplates.findOwners(List.of(notFound));
}
```

For template rendering, Quarkus natively offers a similar mechanism: with the `quarkus-rest-qute` extension,
the locale is derived from the `Accept-Language` header.
[Quarkus Renarde](https://docs.quarkiverse.io/quarkus-renarde/dev/advanced.html#localisation), for its part,
uses the `Accept-Language` header and a cookie.

Incidentally, the previous example shows the **Spring annotations @GetMapping** and `@RequestParam` in use.
The Spring `@RequestHeader` annotation, also supported by Quarkus, was replaced by the JAX-RS `@HeaderParam` annotation.

Debugging the `MessageBundleProcessor::parseKeyToTemplateFromLocalizedFile` method required temporarily adding
the `io.quarkus:quarkus-qute-deployment` dependency to the classpath.

## Static resources

To comply with Quarkus conventions, the static resources (fonts, css and images) were **moved**
from the `static/resources` directory to the `META-INF/resources` directory.

## Migrating Thymeleaf templates to Qute

Spring Petclinic's Thymeleaf templates use the **Thymeleaf fragments** mechanism both for the **page layout** (layout.html)
and for the reusable **HTML tags** (`inputField.html` and `selectField.html`).

The first step was therefore to migrate these Thymeleaf fragments to a Qute equivalent.
The syntax of these two Java template engines differs a lot.
With the help of the [Qute reference guide](https://quarkus.io/guides/qute-reference),
the `layout.html` page layout was migrated without any major difficulty.
The dynamic handling of the menu is now done in JavaScript. This layout is referenced in the other Qute templates through the
[{#include fragments/layout} section](https://quarkus.io/guides/qute-reference#include_helper).

Thymeleaf template of the original welcome page:

```html
<!DOCTYPE html>
<html xmlns:th="https://www.thymeleaf.org" th:replace="~{fragments/layout :: layout (~{::body},'home')}">
  <body>
    <h2 th:text="#{welcome}">Welcome</h2>
    <div class="row">
        <div class="col-md-12">
          <img class="img-responsive" src="../static/resources/images/pets.png" th:src="@{/resources/images/pets.png}"/>
        </div>
    </div>
  </body>
</html>
```

Equivalent Qute template of the welcome page:

```html
{#include fragments/layout}
  <body>
    <h2>{messages:welcome}</h2>
    <div class="row">
        <div class="col-md-12">
          <img class="img-responsive" src="/images/pets.png" />
        </div>
    </div>
  </body>
{/include}
```

To be registered automatically by Quarkus, the [**user-defined tags**](https://quarkus.io/guides/qute-reference#user_tags)
`inputField` and `selectField` were moved to the `src/main/resources/templates/tags` directory.
The following two tag examples let you compare the Thymeleaf and Qute syntaxes.

Example of the Thymeleaf tag inputField.html:

```html
<html>
<body>
  <form>
    <th:block th:fragment="input (label, name, type)">
      <div th:with="valid=${!#fields.hasErrors(name)}"
        th:class="${'form-group' + (valid ? '' : ' has-error')}"
        class="form-group">
        <label class="col-sm-2 control-label" th:text="${label}">Label</label>
        <div class="col-sm-10">
            <div th:switch="${type}">
                <input th:case="'text'" class="form-control" type="text" th:field="*{__${name}__}" />
                <input th:case="'date'" class="form-control" type="date" th:field="*{__${name}__}"/>
            </div>
          <span th:if="${valid}"
            class="fa fa-ok form-control-feedback"
            aria-hidden="true"></span>
          <th:block th:if="${!valid}">
            <span
              class="fa fa-remove form-control-feedback"
              aria-hidden="true"></span>
            <span class="help-inline" th:errors="*{__${name}__}">Error</span>
          </th:block>
        </div>
      </div>
    </th:block>
  </form>
</body>
</html>
```

Equivalent example of the Qute tag `inputField.html`:

```html
 {#let invalid=result.hasErrors(name)}
      <div class="form-group {#if invalid} has-error {/if}">
        <label for="{name}" class="col-sm-2 control-label">{it}
        </label>
        <div class="col-sm-10">
          <input class="form-control" id="{name}" name="{name}" type="{type}" value="{field}" />
          <span class="fa {#if invalid}fa-remove{#else}fa-ok{/if} form-control-feedback" aria-hidden="true"></span>
          {#if invalid}
            <span class="help-inline">{result.getErrorMessage(name)}</span>
          {/if}
        </div>
      </div>
{/let}
```

## Model binding

Once the Thymeleaf templates were converted to Qute, some adjustments were needed on the web controller side,
notably for the **binding of form fields**.
Binding is the process by which the data sent by the user, usually through a form, is automatically mapped to a model object.
Spring Web MVC handles binding with **DataBinder** classes that automatically convert HTTP request parameters into the properties of a Java object,
relying on form field names and naming conventions.
In the following example, the `processCreationForm` method takes as a parameter an object of type `Owner` bound to the fields of the form
[createOrUpdateOwnerForm.html](https://github.com/spring-projects/spring-petclinic/blob/main/src/main/resources/templates/owners/createOrUpdateOwnerForm.html):

```java
@PostMapping("/owners/new")
public String processCreationForm(@Valid Owner owner, BindingResult result, RedirectAttributes redirectAttributes) {
```

Placed on the `owner` parameter, the `@Valid` annotation triggers **Bean Validation / Hibernate Validator** validation.
I did not find an equivalent of the `BindingResult` and `RedirectAttributes` classes in Quarkus.
As a result, the signature of this method gets lighter with Quarkus:

```java
@PostMapping("/owners/new")
public TemplateInstance processCreationForm(Owner owner) {
```

Here again is the Spring **@PostMapping** annotation, supported by the Quarkus extension.
The return type is no longer a String matching the MVC view to display, but a **TemplateInstance**.

To bind the Owner class, a change had to be made to the
[Owner](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/Owner.java)
class and its parent class
[Person](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/model/Person.java),
as well as to [NamedEntity](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/model/NamedEntity.java), the parent class of `Pet`:
**add the JAX-RS @FormParam annotation** to the bound attributes such as address. Excerpt from the
[Owner](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/Owner.java)
class:

```java
public class Owner extends Person {

	@Column(name = "address")
	@NotBlank
	@FormParam("address")
	private String address;
```

Without this change, here is the error message you get when creating a new pet owner:

```text
2025-04-12 17:36:04,095 ERROR [org.spr.sam.pet.sys.ExceptionMappers] (executor-thread-1) Internal server error: jakarta.ws.rs.NotSupportedException: HTTP 415 Unsupported Media Type
        at org.jboss.resteasy.reactive.server.handlers.RequestDeserializeHandler.handle(RequestDeserializeHandler.java:75)
```

This explicit targeting of the fields bound from an HTML form could be justified as a security measure.

One last word on model binding: the `org.springframework.ui.Model` interface is kept in `quarkus-spring-context-api`,
but [does not seem to be used by Quarkus](https://github.com/search?q=org%3Aquarkusio+%22org.springframework.ui.Model%22&type=code).

## Data validation

In the previous section, we saw how to retrieve, in a typed way, the data entered by the user in the Petclinic web interface.
Let's now see how to **validate the data** before inserting it into the database.

The [Validation with Hibernate Validator](https://quarkus.io/guides/validation#a-frontend) guide explains how to set up Bean Validation on a REST API.
The `@jakarta.validation.Valid` annotation is supported by Quarkus. Even so, it could not be kept in Petclinic.
Indeed, if you leave it in place, Quarkus validates the `Owner` data and, in case of an error, does not enter the `processCreationForm` method.
It directly returns a text stream containing the full error report. Example when submitting an empty form:

```text
ViolationReport{title='Constraint Violation', status=400, violations=[Violation{field='processCreationForm.owner.address', message='must not be blank'}, Violation{field='processCreationForm.owner.telephone', message='must not be blank'}, Violation{field='processCreationForm.owner.telephone', message='Telephone must be a 10-digit number'}, Violation{field='processCreationForm.owner.city', message='must not be blank'}, Violation{field='processCreationForm.owner.lastName', message='must not be blank'}, Violation{field='processCreationForm.owner.firstName', message='must not be blank'}]}
```

In Petclinic, we want to return the invalid HTML form with the error message next to each incorrect field.

In the Quarkus Qute documentation, I did not find an equivalent of what Spring Web MVC offers, in particular through the `BindingResult` class.
To work around this limitation, I introduced the
[**Result**](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/system/Result.java)
record. The Bean Validation **Validator** is called imperatively.
Its result (a set of ConstraintViolation) is used to build a Result instance.

Example with Spring:

```java
@PostMapping("/owners/new")
public String processCreationForm(@Valid Owner owner, BindingResult result, RedirectAttributes redirectAttributes) {
	if (result.hasErrors()) {
		redirectAttributes.addFlashAttribute("error", "There was an error in creating the owner.");
		return VIEWS_OWNER_CREATE_OR_UPDATE_FORM;
	}

	this.owners.save(owner);
	redirectAttributes.addFlashAttribute("message", "New Owner Created");
	return "redirect:/owners/" + owner.getId();
}
```

Equivalent example with Quarkus:

```java
@PostMapping("/new")
public TemplateInstance processCreationForm(Owner owner) {
	Result result = Result.from(validator.validate(owner));
	if (result.hasErrors()) {
		return OwnerTemplates.createOrUpdateOwnerForm(owner, result);
	}

	this.owners.save(owner);
	return OwnerTemplates.ownerDetails(owner, Result.success("New Owner Created"));
}
```

Note the call to the `OwnerTemplates::ownerDetails()` method, whose workings we will look at in the next section.

Also note a difference in behavior between the Spring Boot and Quarkus versions of Petclinic: when a form is submitted (POST),
the Spring version uses an **HTTP redirect** to send the user to the display URL (GET).
The Quarkus version directly returns the display page, although [Quarkus REST supports redirecting after a POST](https://quarkus.io/guides/rest#redirect-support).
To be functionally equivalent, one solution would have been to use
[Quarkus Renarde, which supports redirects](https://docs.quarkiverse.io/quarkus-renarde/1.x/index.html#_redirects_after_post)
and the [flash scope](https://docs.quarkiverse.io/quarkus-renarde/1.x/index.html#_flash_scope).

Finally, in the Spring version, the
[PetValidator](https://github.com/spring-projects/spring-petclinic/blob/main/src/main/java/org/springframework/samples/petclinic/owner/PetValidator.java)
class validates the mandatory fields name, type and birthDate.
In the Quarkus version, this class was removed in favor of the `@NotNull` annotation, added to the Pet class, and Bean Validation support.

## Type-safe Qute templates

The Quarkus version of Petclinic introduces 3 new classes, each annotated with `@CheckedTemplate`:
[OwnerTemplates](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/OwnerTemplates.java),
[PetTemplates](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/PetTemplates.java)
and [VetTemplates](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/vet/VetTemplates.java).
Called from the REST controllers, their native methods select the template to render, in a type-safe way. Example of the
[OwnerTemplates](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/OwnerTemplates.java)
class:

```java
@CheckedTemplate(basePath = "owners")
public class OwnerTemplates {

	public static native TemplateInstance findOwners(List<String> errors);

	public static native TemplateInstance ownersList(List<Owner> owners, int currentPage, Page<Owner> page);

	public static native TemplateInstance ownerDetails(Owner owner, Result result);

	public static native TemplateInstance createOrUpdateOwnerForm(Owner owner, Result result);

}
```

The method **parameters** match the **data model** required when **rendering the Qute templates**.
During the build, the `QuteProcessor` class checks that they are consistent. That is the **magic of Quarkus**.
Here is an explicit example of the error reported if you omit the owners parameter from the `ownersList` method:

```text
io.quarkus.qute.TemplateException: owners/ownersList.html:20:36 - {owner.firstName}: Only type-safe expressions are allowed in the checked template defined via: org.springframework.samples.petclinic.owner.OwnerTemplates.ownersList(); an expression must be based on a checked template parameter [page, currentPage], or bound via a param declaration, or the requirement must be relaxed via @CheckedTemplate(requireTypeSafeExpressions = false)
```

On the `@CheckedTemplate` annotation, the `basePath` attribute lets us point to the `templates/owners` directory
and leave the location of the html template files untouched.
Quarkus uses the method name to find the html file of the same name in the `templates/owners` directory.

## Testing the controllers

The Spring Boot unit test of the `OwnerController` class uses the `@WebMvcTest` annotation to configure a limited application context,
targeting only the components related to the web layer, in order to test the HTTP endpoints without loading the application's entire Spring context.
The `MockMvc` utility class lets Spring simulate HTTP requests and test Spring MVC controllers without starting a web server.

Migrating the REST controller tests to Quarkus takes a bit of work.
Indeed, Quarkus recommends the [**REST-assured**](https://rest-assured.io/) library.
It lets you test REST APIs by making it easy to send HTTP requests and check the responses in a smooth and intuitive way, thanks to a fluent API.

Combined with the `@QuarkusTest` annotation, the `@TestHTTPEndpoint` annotation makes it possible to test a specific REST controller.
Quarkus's support for Spring annotations requires a few adjustments. Indeed, the QuarkusTestExtension class calls the
[SpringWebEndpointProvider](https://github.com/quarkusio/quarkus/blob/3.21.0/extensions/spring-web/core/runtime/src/main/java/io/quarkus/spring/web/runtime/SpringWebEndpointProvider.java)
class, which expects the REST controller under test to carry a `@RequestMapping` annotation.
To be testable, **the production code had to be refactored**:
a `@RequestMapping` annotation had to be declared at the top level of each REST controller.

Before setting up the `OwnerControllerTests` test:

```java
@RestController
class OwnerController {

	@GetMapping("/owners/new")
	public TemplateInstance initCreationForm() {
```

After setting up the `OwnerControllerTests` test:

```java
@RestController
@RequestMapping("/owners")
class OwnerController {

	@GetMapping("/new")
	public TemplateInstance initCreationForm() {
```

Taking the `testProcessCreationFormSuccess` method as an example, you can compare the code of a test migrated from Spring MockMvc to REST-assured.  
Test with Spring MockMvc:

```java
@Test
void testProcessCreationFormSuccess() throws Exception {
	mockMvc
		.perform(post("/owners/new").param("firstName", "Joe")
			.param("lastName", "Bloggs")
			.param("address", "123 Caramel Street")
			.param("city", "London")
			.param("telephone", "1316761638"))
		.andExpect(status().is3xxRedirection());
}
```

Equivalent test with REST-assured:

```java
@Test
void testProcessCreationFormSuccess() {
	RestAssured
    .given()
		    .param("firstName", "Joe")
	      .param("lastName", "Bloggs")
  	    .param("address", "123 Caramel Street")
		    .param("city", "London")
		    .param("telephone", "1316761638")
		.when()
		    .post("/new")
		.then()
		    .statusCode(200)
		    .body("html.body.div.span", is("New Owner Created"));
}
```

## From the Spring formatter to the JAX-RS ParamConverter

In the Spring version, the
[PetTypeFormatter](https://github.com/spring-projects/spring-petclinic/blob/main/src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java)
class is in charge of parsing and displaying a
[PetType](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/PetType.java)
instance. It relies on Spring Framework's
[Formatter](https://github.com/spring-projects/spring-framework/blob/v6.2.5/spring-context/src/main/java/org/springframework/format/Formatter.java)
interface, supported by Spring MVC.

Migrating this class to Quarkus meant using the JAX-RS
[**ParamConverter**](https://docs.redhat.com/en/documentation/red_hat_fuse/6.3/html/apache_cxf_development_guide/restparamconverter#RESTParamConverter)
interface. The [Parameter mapping](https://quarkus.io/guides/rest#parameter-mapping) section of the
[Writing REST Services with Quarkus REST](https://quarkus.io/guides/rest) guide explains how to implement such a class
and make it available through a provider implementing the `ParamConverterProvider` interface, which was done with the
[PetclinicParamConverterProvider](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/system/PetclinicParamConverterProvider.java)
class.

Example of the
[PetTypeFormatter](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/owner/PetTypeFormatter.java)
class:

```java
@Component
public class PetTypeFormatter implements ParamConverter<PetType> {

	private final PetTypeRepository petTypes;

	public PetTypeFormatter(PetTypeRepository petTypes) {
		this.petTypes = petTypes;
	}

	@Override
	public String toString(PetType petType) {
		return petType.getName();
	}

	@Override
	public PetType fromString(String text) {
		Collection<PetType> findPetTypes = this.petTypes.findAllByOrderByName();
		for (PetType type : findPetTypes) {
			if (type.getName().equals(text)) {
				return type;
			}
		}
		throw new IllegalArgumentException("type not found: " + text);
	}

}
```

Although the method names have changed, the functional code that looks up a pet type in the reference data remained unchanged.

## Date conversion

The forms of the Petclinic application let you enter a pet's birth date as well as the date of its visit to the veterinary clinic.
These date fields can be left empty.
The data entered is validated on the server side.

However, the `org.jboss.resteasy.reactive.server.core.parameters.converters.LocalDateParamConverter` class does not support empty strings:

> Caused by: java.time.format.DateTimeParseException: Text '' could not be parsed at index 0
> at java.base/java.time.format.DateTimeFormatter.parseResolved0(DateTimeFormatter.java:2108)
> at java.base/java.time.format.DateTimeFormatter.parse(DateTimeFormatter.java:2010)
> at java.base/java.time.LocalDate.parse(LocalDate.java:435)
> at org.jboss.resteasy.reactive.server.core.parameters.converters.LocalDateParamConverter.convert(LocalDateParamConverter.java:24)
> at org.jboss.resteasy.reactive.server.core.parameters.converters.LocalDateParamConverter.convert(LocalDateParamConverter.java:6)
> at org.jboss.resteasy.reactive.server.core.parameters.converters.TemporalParamConverter.convert(TemporalParamConverter.java:29) ... 14 more

Following the same model as the PetTypeFormatter seen earlier, the
[LocalDateParamConverter](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/system/LocalDateParamConverter.java)
class implementing the `ParamConverter` interface was introduced, then declared in the
[PetclinicParamConverterProvider](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/system/PetclinicParamConverterProvider.java)
provider.

## Application cache

Spring Petclinic uses Spring Cache and **Caffeine** to cache the list of veterinarians.
The Quarkus version relies on the [Quarkus Extension for Spring Cache API](https://quarkus.io/guides/spring-cache),
which lets you keep using the **Spring Cache** `@Cacheable` annotation.

A **difference in behavior** between Quarkus and Spring Boot was identified during testing.
Initially placed on the methods of the VetRepository repository, the `@Cacheable` annotations were not taken into account by Quarkus.
One fix was to move the `@Cacheable` annotation to the
[VetController](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/vet/VetController.java)
controller:

```java
@GetMapping
@Cacheable("vets")
public TemplateInstance showVetList(@RequestParam(defaultValue = "1") int page) {
	Vets vets = new Vets();
	Page<Vet> paginated = findPaginated(page);
	vets.getVetList().addAll(paginated.toList());
	return VetTemplates.vetList(paginated.getContent(), page, paginated);
}
```

No longer needed with Quarkus, the
[CacheConfiguration](https://github.com/spring-projects/spring-petclinic/blob/main/src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java)
class was removed.

## Transaction management

The [Narayana JTA](https://quarkus.io/extensions/io.quarkus/quarkus-narayana-jta/) extension gives Quarkus a JTA transaction manager
that Hibernate ORM can use.

The Spring annotation `org.springframework.transaction.annotation.Transactional` was replaced by its JTA equivalent `jakarta.transaction.Transactional`.

As with the `@Cacheable` annotation, the `@Transactional` annotation is not taken into account by Quarkus when used on the `VetRepository`.
As Spring Petclinic no longer has a service layer, the `@Transactional` annotation was moved to the
[VetController](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/java/org/springframework/samples/petclinic/vet/VetController.java)
controller:

```java
@GetMapping
@Cacheable("vets")
@Transactional
public TemplateInstance showVetList(@RequestParam(defaultValue = "1") int page) {
	Vets vets = new Vets();
	Page<Vet> paginated = findPaginated(page);
	vets.getVetList().addAll(paginated.toList());
	return VetTemplates.vetList(paginated.getContent(), page, paginated);
}
```

## Spring Boot properties

Declared for the migration and still present in version 3.21.0, the
[Quarkus extension for Spring Boot properties](https://quarkus.io/extensions/io.quarkus/quarkus-spring-boot-properties/)
helped identify the Quarkus keys to convert in the
[application.properties](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/resources/application.properties) file.
This is the case, for example, of the **cache duration of static resources**, set to 24h by default in Quarkus and reduced to 12h in Petclinic.

```properties
# Before
spring.web.resources.cache.cachecontrol.max-age=12h
# After
quarkus.http.static-resources.max-age=12h
```

## Integration tests with Testcontainers

In addition to unit tests, Spring Petclinic uses [**Testcontainers**](https://testcontainers.com/)
for its integration tests with the MySQL and PostgreSQL databases.
This is the case, for example, of the `@SpringBootTest` test
[MySqlIntegrationTests](https://github.com/spring-projects/spring-petclinic/blob/main/src/test/java/org/springframework/samples/petclinic/MySqlIntegrationTests.java), which starts a MySQL container.
As for the
[PostgresIntegrationTests](https://github.com/spring-projects/spring-petclinic/blob/main/src/test/java/org/springframework/samples/petclinic/PostgresIntegrationTests.java)
test, it starts a PostgreSQL database configured in the
[docker-compose.yml](https://github.com/spring-projects/spring-petclinic/blob/main/docker-compose.yml) file,
using the `spring-boot-docker-compose` dependency for this purpose.

Quarkus's support for the Testcontainers library is particularly mature and almost transparent.
The `@QuarkusTest` version of
[PostgresIntegrationTests](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/test/java/org/springframework/samples/petclinic/PostgresIntegrationTests.java)
looks like a test without Docker:

```java
@QuarkusTest
@TestProfile(Profiles.Postgres.class)
class PostgresIntegrationTests {

	@Autowired
	private VetRepository vets;

	@Test
	void testFindAll() {
		vets.findAll();
	}

	@Test
	void testOwnerDetails() {
		RestAssured.when()
			.get("/owners/1")
			.then()
			.statusCode(200)
			.contentType(ContentType.HTML)
			.body(containsString("Owner Information"))
			.body(containsString("George Franklin"))
			.body(containsString("110 W. Liberty St."))
			.body(containsString("Madison"))
			.body(containsString("6085551023"))
			.body(containsString("Leo"))
			.body(containsString("cat"));
	}

}
```

The Quarkus `@TestProfile` annotation references the Postgres inner class, which implements the `QuarkusTestProfile` interface.

```java
import io.quarkus.test.junit.QuarkusTestProfile;

public class Profiles {

	public static class Postgres implements QuarkusTestProfile {
		@Override
		public String getConfigProfile() {
			return "postgres-it";
		}
	}

	public static class MySQL implements QuarkusTestProfile {
		@Override
		public String getConfigProfile() {
			return "mysql-it";
		}
	}
}
```

Note the presence of **2 Quarkus profiles**, `postgres-it` and `mysql-it`, dedicated to integration tests.  
In the [application.properties](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/src/main/resources/application.properties) file,
one line was added for each of these profiles:

```properties
%postgres-it.quarkus.datasource.db-kind=postgresql
%mysql-it.quarkus.datasource.db-kind=mysql
```

These 2 profiles were added so that the JDBC URL of the database is left unset and Quarkus uses
**[Dev Services](https://quarkus.io/guides/dev-services)** to start the PostgreSQL Docker image.

## GraalVM native binary

Thanks to the `native-maven-plugin` and `spring-boot-maven-plugin` plugins,
the Spring Boot version of Petclinic can generate a native binary with GraalVM.

The [Building a Native Executable guide](https://quarkus.io/guides/building-native-image) made it easy to set up the generation
of a **native executable of Quarkus Spring Petclinic**.
In the [pom.xml](https://github.com/spring-petclinic/quarkus-spring-petclinic/blob/v3.21.0/pom.xml),
configuring a `native` Maven profile enables the `quarkus.native.enabled` property.

Unlike the Spring Boot version, which relied on an H2 database, the Quarkus version requires a PostgreSQL or MySQL database to be started.

You need to install GraalVM (e.g. `sdk install java 21-graal`) and declare the `GRAALVM_HOME` environment variable.

```bash
./mvnw package -Dnative -Dquarkus.profile=postgres
docker compose up postgres
./target/quarkus-spring-petclinic-*-runner
```

Quarkus Spring Petclinic starts in 126 milliseconds:

```text
2025-04-13 15:54:29,755 INFO [io.quarkus] (main) quarkus-spring-petclinic 3.21.0 native (powered by Quarkus 3.21.0) started in 0.126s. Listening on: http://0.0.0.0:8080
2025-04-13 15:54:29,755 INFO [io.quarkus] (main) Profile postgres activated.
2025-04-13 15:54:29,755 INFO [io.quarkus] (main) Installed features: [agroal, cache, cdi, hibernate-orm, hibernate-orm-panache, hibernate-validator, jdbc-h2, jdbc-mysql, jdbc-postgresql, narayana-jta, qute, rest, rest-jackson, rest-qute, smallrye-context-propagation, smallrye-health, spring-cache, spring-data-jpa, spring-di, spring-web, vertx, web-dependency-locator]
```

## Conclusion

In this post, you have had a glimpse of the various **steps required** to **migrate to Quarkus and Qute** a **Spring Web MVC application**
with **Thymeleaf** as its template engine and **Spring Data JPA** for persistence.
Using the **Quarkus extensions for Spring** makes this migration much easier. The Quarkus engineers have done a very good job.
Despite the few differences in behavior highlighted in this article, I was quite blown away. Hats off to them!

I took advantage of this migration to submit about ten Pull Requests to the original version of Spring Petclinic
(e.g. PR [#1775](https://github.com/spring-projects/spring-petclinic/pull/1775)).

As a Quarkus beginner, I would not be surprised to hear from my readers about areas for improvement.
As a Spring user and enthusiast for 20 years, I have tried to remain neutral.
**It is up to you to compare the 2 versions of Petclinic and form your own opinion**.
My personal feeling is that the Java ecosystem is doing well and that the competition is healthy and stimulating!

## Resources

- [Quarkus Spring Petclinic GitHub repo](https://github.com/arey/quarkus-spring-petclinic)
- [Spring Boot Petclinic GitHub repo](https://github.com/spring-projects/spring-petclinic)
- [Quarkus for Spring developers: Getting started](https://developers.redhat.com/articles/2021/09/20/quarkus-spring-developers-getting-started)
- [Migrating a Spring Boot microservices application to Quarkus](https://developers.redhat.com/blog/2020/04/10/migrating-a-spring-boot-microservices-application-to-quarkus)
- [Migrating SpringBoot PetClinic REST to Quarkus](https://aytartana.wordpress.com/2020/08/26/migrating-springboot-petclinic-rest-to-quarkus/)
