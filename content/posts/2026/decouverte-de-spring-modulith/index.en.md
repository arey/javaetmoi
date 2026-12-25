---
author: Antoine Rey
categories:
  - experience-report
  - spring
thumbnail: logo-spring-modulith.png
featureImage: banner-spring-petclinic-modulith.png
featureImageAlt: Spring PetClinic Modulith banner
usePageBundles: true
date: "2026-04-06T13:26:43+00:00"
toc: true
summary: |-
  In 2025, I had the opportunity to set up [**Spring Modulith**](https://spring.io/projects/spring-modulith) on a new web application.
  To share this experience with my colleagues, I prepared a live demo showing how to integrate Spring Modulith into a Spring Boot application.

  For that, I needed a simple and universal application. You are getting to know me by now:
  I naturally settled on the canonical version of **Spring Petclinic**.

  I got caught up in the game and gradually enriched the application to illustrate several key features of Spring Modulith.
  I then made this fork available to the Spring Petclinic community.
  Its full source code is on GitHub: [spring-petclinic-modulith](https://github.com/spring-petclinic/spring-petclinic-modulith).

  In this post, I invite you to discover Spring Modulith, then to follow step by step how the Spring Petclinic demo application
  was enriched to take advantage of its features.

  ![Spring PetClinic Modulith banner](/2026/04/decouverte-de-spring-modulith/banner-spring-petclinic-modulith.png)
tags:
  - spring-boot
  - spring-modulith
  - spring-petclinic
title: Discovering Spring Modulith
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2026/04/discovering-spring-modulith/

---
![:left](logo-spring-modulith.png)

In 2025, I had the opportunity to set up [**Spring Modulith**](https://spring.io/projects/spring-modulith) on a new web application.
To share this experience with my colleagues, I prepared a live demo showing how to integrate Spring Modulith into a Spring Boot application.

For that, I needed a simple and universal application. You are getting to know me by now:
I naturally settled on the canonical version of **Spring Petclinic**.

I got caught up in the game and gradually enriched the application to illustrate several key features of Spring Modulith.
I then made this fork available to the Spring Petclinic community.
Its full source code is on GitHub: [spring-petclinic-modulith](https://github.com/spring-petclinic/spring-petclinic-modulith).

In this post, I invite you to discover Spring Modulith, then to follow step by step how the Spring Petclinic demo application
was enriched to take advantage of its features.

![Illustration of the Spring Petclinic application split into modules with Spring Modulith](illustration-spring-petclinic-modulith-v2.png)

### Modular architecture

**Microservices** architecture has been all the rage for some fifteen years. Yet the fact remains that many business applications are still **monoliths**.
This is not necessarily a bad thing. Systematically starting with a monolith before breaking it up (or not) into microservices is an approach recommended
by many software architects (see the article [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html) by Martin Fowler).
A well-structured monolith, the kind that [Oliver Drotbohm](https://github.com/odrotbohm) (the creator of Spring Modulith) calls a **modulith**
and that others refer to as a **modular monolith**, is often the best compromise between operational simplicity and day-to-day maintainability.
The Spring Modulith project provides the tooling for this approach.

After several years in the making, Spring Modulith went GA in **August 2023**. This relatively young project brings a structuring framework
to monolithic Spring Boot applications by introducing the notion of **application modules**.
Architecture verification at build time, automatically generated documentation, event-based communication between modules, targeted integration tests...
all without necessarily requiring any external infrastructure.

### Spring Modulith features

Before diving into the code, let's step back a little. Spring Modulith is based on a simple principle:
**each direct sub-package of the package of the main Spring Boot class** (the one annotated with `@SpringBootApplication`)
**constitutes an application module**. By convention, the root package of the module exposes the public API; all sub-packages are considered private.

Building on this organizational convention, Spring Modulith offers a set of complementary features:

| **Feature** | **Description** |
|---|---|
| **Structural verification** | When the application is built, the `ApplicationModules.verify()` architecture test checks that no module accesses the internal packages of another module and that there are no cyclic dependencies. |
| **Event-based communication** | `ApplicationEventPublisher` and `@ApplicationModuleListener` decouple modules, with no direct calls between Spring beans. |
| **Event publication registry** | Persists each event in the database (`event_publication` table) before the listener runs, which guarantees that events are delivered at least once (_at-least-once delivery_). |
| **Moments** | Automatically publishes time-based events (`DayHasPassed`, `HourHasPassed`...) to replace `@Scheduled` methods. |
| **Modular integration tests** | `@ApplicationModuleTest` restricts the loading of the Spring Boot context to the application module under test. The `Scenario` API orchestrates asynchronous tests. |
| **Documentation** | The `Documenter` API produces C4 PlantUML diagrams and AsciiDoc _Application Module Canvases_ describing the code architecture. |
| **Actuator** | The `/actuator/modulith` endpoint exposes the graph of application modules at runtime. |
| **Observability** | The `spring-modulith-observability` artifact automatically instruments exposed beans and generates Micrometer _spans_ for each interaction between modules. |

The [official Spring Modulith documentation](https://docs.spring.io/spring-modulith/reference/index.html) is very comprehensive.
I encourage you to refer to it. In the following sections, we will see concretely how each feature was integrated into
[Spring Petclinic](https://github.com/spring-projects/spring-petclinic), in 11 steps. As a reminder, this application created in 2003,
now based on Spring Boot, depicts a veterinary clinic with its pet owners, its vets and its appointment booking.

### Step 1 - Adding the Maven dependencies

The Spring Petclinic application supports the two main build systems of the Java world: Maven and Gradle. So does Spring Petclinic Modulith.
In this post, for the sake of simplicity, we will focus on the **Maven** **build**.

Any Spring Modulith integration starts with **adding the BOM** and the first dependencies.
In the [pom.xml](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/pom.xml),
we first declare the version as a property (a Maven best practice):

```xml
<spring-modulith.version>2.0.5</spring-modulith.version>
```

Spring Modulith 2.x is compatible with Spring Boot 4.

Then we import the BOM in `<dependencyManagement>`:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.modulith</groupId>
      <artifactId>spring-modulith-bom</artifactId>
      <version>${spring-modulith.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```

And finally the minimal dependencies:

```xml
<!-- Spring Modulith annotations and public API -->
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-api</artifactId>
</dependency>
<!-- JUnit 5 support for modular verification -->
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-starter-test</artifactId>
  <scope>test</scope>
</dependency>
```

Two dependencies are enough to get started. More will be added over the course of the article.

### Step 2 - The modular verification test

This is the essential entry point to Spring Modulith. In a few lines, we write a JUnit test that analyzes the structure of the code
and checks that the modules respect their boundaries:

```java
package org.springframework.samples.petclinic;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;

class ModularityTests {

    ApplicationModules modules = ApplicationModules.of(PetClinicApplication.class);

    @Test
    void verifiesModularStructure() {
        modules.verify();
    }
}
```

The `ApplicationModules.of(...)` call scans the application packages and builds an in-memory model of the detected modules.
The call to the `verify()` method then checks three aspects:

1. **No cycles** between application modules
1. **No access to the internal packages** of a module from another module
1. **Compliance with explicit dependencies** (if configured through the `@ApplicationModule` annotation)

If one of these rules is violated, the test fails with a precise error message. Here is an example in which a cycle is detected:

```text
org.springframework.modulith.core.Violations: - Cycle detected: Slice owner ->
                Slice vet ->
                Slice owner
```

The Ultimate edition of **IntelliJ IDEA** comes bundled with the **Spring Modulith plugin**. Spring Modulith support allows IntelliJ to highlight
usages of Spring beans (or of any other class) that break the Spring Modulith rules. IntelliJ offers to refactor the code to make it comply with
the modular structure. I refer you to the
[documentation of this feature](https://www.jetbrains.com/help/idea/spring-modulith.html#apply-the-spring-modulith-guidelines).

### Step 3 - Identifying the application modules

Spring Modulith automatically detects modules from the **direct sub-packages** of the package containing the `@SpringBootApplication` main class.
In Spring Petclinic, the `PetClinicApplication` class is located in the `org.springframework.samples.petclinic` package.

At this stage, four modules were identified:

| **Module** | **Root package** |
|---|---|
| owner | `org.springframework.samples.petclinic.owner` |
| vet | `org.springframework.samples.petclinic.vet` |
| system | `org.springframework.samples.petclinic.system` |
| model | `org.springframework.samples.petclinic.model` |

![Tree of the model, owner, system and vet packages of Spring Petclinic in the IDE](word-image-2642-1.png)

This functional modularization of the Spring Petclinic application was carried out in 2016 by Dave Syer in PR
[#200 Modernize Spring apps structure](https://github.com/spring-projects/spring-petclinic/pull/200).
Oliver Drotbohm had in fact taken part in the conversation.

The `model` module held 3 JPA base classes, `BaseEntity`, `Person` and `NamedEntity`, shared between the `owner` and `vet` modules.
It had been kept in 2016 but, 10 years later, in the age of the Modulith, I preferred to reconsider this choice.
Indeed, in DDD, each **Bounded Context** fully owns its business domain model.
The `BaseEntity`, `Person` and `NamedEntity` classes are not business concepts. They are technical shortcuts.
Inlining the content of these technical classes into `vet` and `owner` makes each module ready for a possible split into microservices,
without any shared type. Rather than being exposed as a shared module, the `model` package was purely and simply deleted.

![Structure of the Spring Petclinic project after removal of the shared model package](word-image-2642-2.png)

### Step 4 - Separating the public API from implementation details

Spring Modulith assigns a well-defined role to each package:

1. The **root package of the module** (e.g. `vet/`) exposes the public API: the types that other modules are allowed to use
1. The **sub-packages** (e.g. `vet/internal/`) are considered internal: other modules are forbidden to use them

For each Spring Petclinic module, I therefore started by moving the implementation classes - controllers, repositories, JPA entities -
into a sub-package named `internal` (a conventional package name, but any other name is possible).
To my great surprise, the root package of each module was empty: the 3 modules were perfectly decoupled.

The test classes follow the same organization. Trivial as it is, this refactoring may seem disconcerting. Yet it brings an immediate benefit:
it makes explicit what belongs to the public API of the module and what is an implementation detail.
And it is Spring Modulith that guarantees this boundary is respected, through the `verify()` test.

Within an application module, developers are free to organize the code as they see fit. Each module can even have its own organization:
technical layers for one, hexagonal architecture for another.  
In Petclinic, the `internal` package of the `owner` module contained 13 classes in a flat structure. That is a lot. We are drifting away from the SRP.
So I chose to spread these classes across 3 different packages: `ui`, `application` and `domain`.

![Organization of the owner module into ui, application and domain packages](word-image-2642-3.png)

### Step 5 - Event-based communication between modules

Event-based communication is a flagship feature of Spring Modulith. You can use it by declaring the `spring-modulith-events-api` artifact:

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-events-api</artifactId>
</dependency>
```

To illustrate this mechanism, I added a new business use case to Spring Petclinic: when a visit is booked,
the system automatically assigns the least busy vet.

![Screenshot of the Veterinarians menu of the Spring Modulith version of Spring Petclinic](screenshot-spring-petclinic-modulith.png)

Rather than injecting a bean from the `vet` module into the `owner` module, we replace the direct method call with the publication of an application event.
When a visit is booked, the [VisitScheduler](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/main/java/org/springframework/samples/petclinic/owner/application/VisitScheduler.java) class
uses Spring Framework's `ApplicationEventPublisher` interface to emit the
[VisitBooked](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/main/java/org/springframework/samples/petclinic/owner/VisitBooked.java) event.

```java
@Transactional
public void bookVisit(Owner owner, Integer petId, Visit visit) {
    Owner managedOwner = owners.findById(owner.getId()).orElseThrow();
    managedOwner.addVisit(petId, visit);
    owners.flush();
    eventPublisher.publishEvent(new VisitBooked(visit.getId(), petId, visit.getDate()));
}
```

The [VisitBooked](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/main/java/org/springframework/samples/petclinic/owner/VisitBooked.java) record
is part of the **public interface** of the `owner` module. We therefore declare it in the root package of the `owner` module:

```java
package org.springframework.samples.petclinic.owner;

public record VisitBooked(int visitId, int petId, LocalDate date) {
}
```

The [VetEventListener](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/main/java/org/springframework/samples/petclinic/vet/internal/VetEventListener.java) class
of the `vet` module reacts to this event through Spring Modulith's `@ApplicationModuleListener` annotation:

```java
@Component
class VetEventListener {

    private final VetRoster vetRoster;

    VetEventListener(VetRoster vetRoster) {
       this.vetRoster = vetRoster;
    }

    @ApplicationModuleListener
    void on(VisitBooked event) {
       vetRoster.assignVet(event);
    }
}
```

The `@ApplicationModuleListener` annotation (source: `spring-modulith-events-api`) is syntactic sugar combining three annotations in one:
`@Async` (source: `spring-context`), **`@Transactional`** (source: `spring-tx`) and **`@TransactionalEventListener`** (source: `spring-tx`).
This listener runs after the commit of the emitting transaction, in a new transaction, asynchronously.
The `owner` module does not know about the `vet` module. Decoupling is guaranteed by the package structure.

The vets' duty roster is updated by the [VetRoster](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/main/java/org/springframework/samples/petclinic/vet/internal/VetRoster.java) service.
The assignment is persisted in a new `visit_assignments` table, which conceptually belongs to the `vet` module.
Here is its PostgreSQL DDL:

```sql
CREATE TABLE IF NOT EXISTS visit_assignments (
  visit_id   INT  NOT NULL PRIMARY KEY,
  vet_id     INT  NOT NULL REFERENCES vets (id),
  visit_date DATE NOT NULL
);
```

Note an important point here: the `visit_id` column of this table is a **loose reference**, intentionally without a foreign key
to the `visits` table of the `owner` module. It is the database mirror of the Java decoupling: the `vet` module only knows the identifier published in the
[VisitBooked](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/main/java/org/springframework/samples/petclinic/owner/VisitBooked.java) event,
not the [Visit](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/main/java/org/springframework/samples/petclinic/owner/domain/Visit.java) entity itself.
Modules communicate through identifiers, not through object references or cross-module foreign keys.

### Step 6 - Declaring the allowed dependencies

This step lets you name the system and explicitly declare the allowed dependencies between modules.
Two annotations come into play here: **`@Modulithic`** and `@ApplicationModule`.

We start by annotating the main class of the Petclinic application with **`@Modulithic`**:

```java
@Modulithic(systemName = "PetClinic")
@SpringBootApplication
public class PetClinicApplication { ...}
```

Then, in the `package-info.java` file of each module, we use `@ApplicationModule`:

```java
// owner/package-info.java — no dependency
@ApplicationModule(allowedDependencies = {})
package org.springframework.samples.petclinic.owner;

// vet/package-info.java — depends on the owner module
@ApplicationModule(allowedDependencies = { "owner" })
package org.springframework.samples.petclinic.vet;

// system/package-info.java — no dependency
@ApplicationModule(allowedDependencies = {})
package org.springframework.samples.petclinic.system;
```

These architectural guardrails are used here by
[ModularityTests](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/test/java/org/springframework/samples/petclinic/ModularityTests.java).
If a developer (or a coding agent) introduces an unauthorized dependency, the test fails immediately.

### Step 7 - The Event Publication Registry

Without a safety harness, an event that is published but whose listener fails would be lost forever.
The [Event Publication Registry](https://docs.spring.io/spring-modulith/reference/events.html#publication-registry) solves this problem
by persisting each event in the database **before** the listener runs.  
Spring Modulith supports 4 persistence technologies: JDBC, JPA, MongoDB and Neo4j.  
Although Spring Petclinic relies on Spring Data JPA repositories, I chose to use Spring Modulith's **JDBC** **support**.
Compatible with JPA, it offers the **`spring.modulith.events.jdbc.schema-initialization.enabled` property**,
which creates the **`event_publication` table**.

Setting it up takes a single dependency:

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-starter-jdbc</artifactId>
</dependency>
```

And three properties in the `application.properties` configuration file:

```properties
# Automatically creates the event_publication table on startup
spring.modulith.events.jdbc.schema-initialization.enabled=true

# Deletes completed publications immediately
spring.modulith.events.completion-mode=DELETE

# Re-publishes unprocessed events on restart
spring.modulith.events.republish-outstanding-events-on-restart=true
```

Spring Modulith intercepts each call to `publishEvent()` and inserts one row per transactional listener
into the `event_publication` table within the initial transaction.
If the listener runs successfully, the entry is deleted (**`DELETE`** mode). If the listener fails or the application crashes,
the entry stays in the database and will be replayed when Petclinic restarts.
This _at-least-once delivery_ guarantee works without any external infrastructure: no need for Kafka, RabbitMQ or any other message broker.
A simple relational database is enough.

### Step 8 - Moments: time-based events

Spring Modulith provides a **`spring-modulith-moments`** module that automatically publishes events marking the passage of time:
**`HourHasPassed`**, **`DayHasPassed`**, **`WeekHasPassed`**, etc. It is an elegant alternative to Spring's classic **`@Scheduled`**.

In our application, the vet module uses the **`DayHasPassed`** event for the daily cleanup of vet assignments whose date has passed.
In the [VetEventListener](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/main/java/org/springframework/samples/petclinic/vet/internal/VetEventListener.java) class,
we declare a second method:

```java
@EventListener
void on(DayHasPassed event) {
    vetRoster.cleanupPastAssignments(event.getDate());
}
```

Note the use of Spring Framework's `@EventListener` annotation (and not `@ApplicationModuleListener`):
the **`DayHasPassed`** event is published by Spring Modulith itself, outside of any application transaction.

### Step 9 - Modular integration tests

The modularity brought by Spring Modulith has another advantage: its ability to **bootstrap a single module** in isolation.
The `@ApplicationModuleTest` annotation thus replaces **`@SpringBootTest`** and only loads the Spring application context needed by the module
in which the test is located. In theory, the test execution time should improve.

Example of use in the
**[VisitSchedulerTests](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/test/java/org/springframework/samples/petclinic/owner/application/VisitSchedulerTests.java)** test:

```java
@ApplicationModuleTest
class VisitSchedulerTests {

    @Autowired
    OwnerRepository owners;

    @Autowired
    VisitScheduler visitScheduler;

    @Test
    void bookVisitShouldPublishVisitBookedEvent(Scenario scenario) {
       // Given
       Owner owner = owners.findById(1).orElseThrow();
       Pet pet = owner.getPets().iterator().next();
       Visit visit = new Visit();
       visit.setDescription("Annual checkup");

       // When / Then
       scenario.stimulate(() -> visitScheduler.bookVisit(owner, pet.getId(), visit))
          .andWaitForEventOfType(VisitBooked.class)
          .matching(event -> event.petId() == pet.getId())
          .toArriveAndVerify(event -> then(event.petId()).isEqualTo(pet.getId()));
    }

}
```

Note the use of the **Scenario API** from Spring Modulith Test. We define a stimulus (the call to `bookVisit`), declare the expected event
([VisitBooked](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/main/java/org/springframework/samples/petclinic/owner/VisitBooked.java)),
set a _matching_ criterion and verify. All in a fluent style.

The test execution logs give an overview of the Spring beans loaded by `@ApplicationModuleTest`:

```text
Bootstrapping @org.springframework.modulith.test.ApplicationModuleTest for Owner in mode STANDALONE (class org.springframework.samples.petclinic.PetClinicApplication)…

# Owner
> Logical name: owner
> Base package: org.springframework.samples.petclinic.owner
> Excluded packages: none
> Direct module dependencies: none
> Spring beans:
 o ….application.VisitScheduler  
 o ….domain.OwnerRepository  
 o ….domain.PetTypeRepository  
 o ….ui.OwnerController  
 o ….ui.PetController  
 o ….ui.PetTypeFormatter  
 o ….ui.VisitController
```

The existing test class
[CrashControllerIntegrationTests](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/main/src/test/java/org/springframework/samples/petclinic/system/internal/CrashControllerIntegrationTests.java),
which belongs to the system module, was able to benefit from the `@ApplicationModuleTest` annotation.  
Unlike `@SpringBootTest`, `@ApplicationModuleTest` does not expose a `properties` attribute.
This limitation was worked around with the `@TestPropertySource` annotation from Spring Test.

```java
// Before
@SpringBootTest(webEnvironment = RANDOM_PORT,
       properties = { "spring.web.error.include-message=ALWAYS", "management.endpoints.access.default=none" })
@AutoConfigureTestRestTemplate
class CrashControllerIntegrationTests {

// After
@ApplicationModuleTest(webEnvironment = RANDOM_PORT)
@TestPropertySource(
       properties = { "spring.web.error.include-message=ALWAYS", "management.endpoints.access.default=none" })
@AutoConfigureTestRestTemplate
class CrashControllerIntegrationTests {
```

Contrary to what one might expect, the execution time increased slightly, going from 500 to 520 ms on average.
Detecting the beans of the module probably explains this overhead. To be checked on other tests, in other, larger applications.

### Step 10 - Generating documentation

Spring Modulith can automatically generate documentation from the module model.
Since the **`spring-modulith-docs`** artifact is already pulled in by `spring-modulith-starter-test`, just extend our
[ModularityTests](https://github.com/spring-petclinic/spring-petclinic-modulith/blob/4.0.0/src/test/java/org/springframework/samples/petclinic/ModularityTests.java) class:

```java
@Test
void writeDocumentation() {
    new Documenter(modules).writeDocumentation();
}
```

The call to `writeDocumentation()` produces the following in the `target/spring-modulith-docs/` directory:

1. **C4 diagrams in PlantUML format** (_.puml_) representing the relationships between modules
1. **Module Canvases in AsciiDoc format** (_.adoc_) listing, for each module, the exposed Spring beans (not visible on Petclinic)
   as well as the events published and listened to
1. A **summary document** (_all-docs.adoc_) aggregating all the diagrams and canvases

Example rendering of the `module-vet.puml` file:

![PlantUML diagram of the vet module generated by Spring Modulith](word-image-2642-4.png)

Example rendering of the `module-vet.adoc` file:  
![AsciiDoc documentation of the vet module generated by Spring Modulith](word-image-2642-5.png)

The benefit of this living documentation is twofold: the code architecture is rendered before our eyes,
and the documentation stays in sync with the code without any extra effort.

That said, in an enterprise application, I recommend not regenerating the docs systematically on every Maven build,
but on demand, when you (or your AI agent) need to publish or consult them.

### Step 11 - The Actuator endpoint

This last step consists of exposing the module graph at runtime. A single Maven dependency is required
(it pulls in `spring-modulith-runtime`):

```xml
<dependency>
  <groupId>org.springframework.modulith</groupId>
  <artifactId>spring-modulith-actuator</artifactId>
  <scope>runtime</scope>
</dependency>
```

A GET call to the `http://localhost:8080/actuator/modulith` URL returns the complete module graph in JSON format: names, packages and dependencies.
This endpoint is handy for visualizing the architecture of the deployed application without having to look at the code or the documentation.
Petclinic exposes all the endpoints (`management.endpoints.web.exposure.include=*`). In production, however, remember to disable or secure this actuator.

```json
{
  "owner": {
    "displayName": "Owner",
    "basePackage": "org.springframework.samples.petclinic.owner",
    "nested": [],
    "type": "closed",
    "shared": false,
    "namedInterfaces": {
      "<<UNNAMED>>": [
        "org.springframework.samples.petclinic.owner.VisitBooked"
      ]
    },
    "initializers": [],
    "dependencies": []
  },
  "system": {
    "displayName": "System",
    "basePackage": "org.springframework.samples.petclinic.system",
    "nested": [],
    "type": "closed",
    "shared": false,
    "namedInterfaces": {
      "<<UNNAMED>>": []
    },
    "initializers": [],
    "dependencies": []
  },
  "vet": {
    "displayName": "Vet",
    "basePackage": "org.springframework.samples.petclinic.vet",
    "nested": [],
    "type": "closed",
    "shared": false,
    "namedInterfaces": {
      "<<UNNAMED>>": []
    },
    "initializers": [],
    "allowedDependencies": [
      "owner"
    ],
    "dependencies": [
      {
        "target": "owner",
        "types": [
          "EVENT_LISTENER"
        ]
      }
    ]
  }
}
```

### Conclusion

As you have seen, **integrating Spring Modulith** into **Spring Petclinic** was done **easily** and very **gradually**.
An enterprise project will not necessarily use all the features presented in this article. Only steps 1 to 4 are mandatory.
Being able to open certain sub-packages to other modules makes it possible to integrate Spring Modulith into legacy applications
while the code is being refactored. In my experience, **the simplest option is nevertheless to integrate Spring Modulith from the very start,
when putting in place the software architecture of a new modular monolith**.

Since the 3 initial modules of Spring Petclinic were isolated and independent, the public interface exposed by each module through its root package
was of little interest. Adding the automatic assignment of a vet to an upcoming visit made it possible to show how 2 modules can communicate
using **events**, and then how to use the **Event Publication Registry**. The existing database was reused, which makes adoption easier
(no need for external infrastructure).

As I still have little experience with Spring Modulith, I am open to any suggestions for improvement.
The source code of the Spring Petclinic Modulith fork is available in the GitHub repo:
[spring-petclinic-modulith](https://github.com/spring-petclinic/spring-petclinic-modulith).
All the changes made are visible in
[**this single commit**](https://github.com/spring-petclinic/spring-petclinic-modulith/commit/512e6b5b41857f85dfa30f77f84a48e81dd1338f).
Feel free to study it, experiment and submit your contributions through issues and pull requests.

**Resources**

- [spring-petclinic-modulith](https://github.com/spring-petclinic/spring-petclinic-modulith): the full source code of the demo
- [Official Spring Modulith documentation](https://docs.spring.io/spring-modulith/reference/index.html)
- [Spring Modulith examples](https://github.com/spring-projects/spring-modulith/tree/main/spring-modulith-examples):
  the examples provided by the Spring team
- [Guide to Modulith with Spring Boot](https://piotrminkowski.com/2023/10/13/guide-to-modulith-with-spring-boot/):
  a 2023 blog post by Piotr Mińkowski
- [spring-modulith-with-ddd](https://github.com/xsreality/spring-modulith-with-ddd):
  source code of a Modular Monolith application based on Spring Modulith and Domain-Driven Design
- [Migrating to Modular Monolith using Spring Modulith and IntelliJ IDEA](https://blog.jetbrains.com/idea/2026/02/migrating-to-modular-monolith-using-spring-modulith-and-intellij-idea)
- [Monolith First](https://martinfowler.com/bliki/MonolithFirst.html): a 2015 article by Martin Fowler
