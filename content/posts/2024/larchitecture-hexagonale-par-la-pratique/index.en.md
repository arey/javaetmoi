---
author: Antoine Rey
categories:
  - conference
  - spring
date: "2024-04-21T16:38:47+00:00"
thumbnail: logo/logo-devoxx-france.png
featureImage: word-image-2317-1.png
usePageBundles: true
summary: |-
  ## The live coding session that will make your applications last longer

  Conference: [Devoxx France 2024](https://www.devoxx.fr/)<br>Date: April 19, 2024 <br>
  Speaker: [Julien Topçu](https://twitter.com/JulienTopcu) ([Shodo](https://shodo.io/)) <br>Format: Conference (45 min) <br>
  GitLab repo: [https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot)<br>
  YouTube video: [https://www.youtube.com/watch?v=-dXN8wkN0yk](https://www.youtube.com/watch?v=-dXN8wkN0yk)

  This live coding session takes place in the Star Wars universe and starts with a **quote from Master Yoda**.

  In 45 minutes, Julien has to develop the **Rebels Rescue** system, which aims to assemble rescue fleets.
  With all due respect to the Empire, the technologies will be Spring Boot and Java 21.

  To do so, Julien will rely on the public [SWAPI](https://swapi.dev/) API, which gives access to a repository of available starships.
  The application selects the starships that can carry out the rescue mission.
  The source code is available in Julien's GitLab repo:
  [hexagonal-architecture-java-springboot](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot)

  Julien starts by recalling the drawbacks of a **3-tier architecture** based on the **Controller -> Service -> Persistence** trio
tags:
  - architecture
  - ddd
  - devoxx
  - hexagonal
  - spring-boot
title: Hexagonal Architecture in practice
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2024/04/hexagonal-architecture-in-practice/

---
## The live coding session that will make your applications last longer

Conference: [Devoxx France 2024](https://www.devoxx.fr/)  
Date: April 19, 2024  
Speaker: [Julien Topçu](https://twitter.com/JulienTopcu) ([Shodo](https://shodo.io/))  
Format: Conference (45 min)  
GitLab repo: [https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot)  
YouTube video: [https://www.youtube.com/watch?v=-dXN8wkN0yk](https://www.youtube.com/watch?v=-dXN8wkN0yk)

This live coding session takes place in the Star Wars universe and starts with a **quote from Master Yoda**:

![Quote from Master Yoda introducing the hexagonal architecture live coding session](word-image-2317-1.png)

In 45 minutes, Julien has to develop the **Rebels Rescue** system, which aims to assemble rescue fleets.
With all due respect to the Empire, the technologies will be Spring Boot and Java 21.

To do so, Julien will rely on the public [SWAPI](https://swapi.dev/) API, which gives access to a repository of available starships.
The application selects the starships that can carry out the rescue mission.
The source code is available in Julien's GitLab repo:
[hexagonal-architecture-java-springboot](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot)

Julien starts by recalling the drawbacks of a **3-tier architecture** based on the **Controller -> Service -> Persistence** trio

![Diagram showing the drawbacks of the 3-tier architecture (Controller-Service-Persistence)](word-image-2317-2.jpeg)

Although very useful, this n-tier architecture ages badly.
In theory, the **business logic** should be centralized in the service layer.
But in practice, you find it **diluted** everywhere, even in stored procedures...
Another major problem: **technical responsibilities leak** all over the place.
Julien takes an example of GitHub code with an `Exercice` class mixing JPA annotations (e.g. `@Column`) related to data persistence and
Jackson annotations (e.g. `@JsonProperty`) related to the presentation layer. The coupling is obvious.
The business code breaks if you migrate from a relational database to MongoDB, or from a REST API to GraphQL.
Upgrading the Spring Boot version should not break the functional code. Unfortunately, that is all too often the case with this type of architecture.

Legacy applications are often built on very old stacks. They are up and running, and they keep the business going.
Their coupling to old frameworks such as Servlets and EJBs makes them particularly difficult to migrate to Spring Boot or Quarkus.  
**Coupling leads to fragility**.

By contrast, **hexagonal architecture enshrines what brings business value.**
It lets you test the business logic. The business code is placed in the **Domain**.
At first glance, the Domain looks a bit like the Service we had before. Except that **the Domain must be agnostic**.
The dependency is inverted so that the **Persistence** depends on the Domain and not the other way around.

**The Domain must not depend on frameworks.** To avoid reinventing the wheel, you can still put a few libraries in it.

As an example, the Rebels Rescue Domain only contains 2 test dependencies: `junit-jupiter` and `assertj-core`.
To prevent a developer from breaking this rule, Julien relies on the
[**maven-enforcer-plugin**](https://maven.apache.org/enforcer/maven-enforcer-plugin/) plugin:

```xml
<plugin>
    <artifactId>maven-enforcer-plugin</artifactId>
    <version>3.0.0</version>
    <executions>
        <execution>
            <goals>
                <goal>enforce</goal>
            </goals>
            <configuration>
                <rules>
                    <bannedDependencies>
                        <excludes>
                            <!-- forbids non domain dependencies -->
                            <exclude>*</exclude>
                        </excludes>
                        <includes>
                            <include>*:*:*:*:test</include>
                        </includes>
                    </bannedDependencies>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

The `maven-enforcer-plugin` bans all libraries that are not in the `test` scope.
Using **ArchUnit** could be an option with, I imagine, rules on package imports (JDK and domain).

In a hexagonal architecture, the outside of the Domain is called the **infrastructure.**

![Diagram of the infrastructure in hexagonal architecture](word-image-2317-3.jpeg)

The input and output interfaces of the domain are placed at the boundaries, named **API** and **SPI**:

- **Application Programming Interface**: a Java one, not to be confused with a REST API.
- **Service Provider Interface**: the SPI only depends on domain objects. This way, ORM annotations do not pollute the Domain.
  The structure of the database has no impact on the modeling of the business domain.

In the literature, hexagonal architecture is also called **Ports and Adapters**.

When you develop an application with a hexagonal architecture, you start by implementing the Domain.
In our example, there are two classes:
[**StarShip**](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/domain/src/main/java/rebelsrescue/fleet/StarShip.java)
and [**Fleet**](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/domain/src/main/java/rebelsrescue/fleet/Fleet.java).

```java
public record Fleet (UUID id, List<StarShip> starships){
    public Fleet(List<StarShip> starships) {
        this(UUID.randomUUID(),starships);
    }
}

public record StarShip(String name, int passengersCapacity, BigDecimal cargoCapacity) {
}
```

It was not common practice 10 years ago, but in 2024 **Julien recommends creating a functional test** to verify the input contract of the domain.
To this end, the `should_assemble_a_fleet_for_1050_passengers` method of the
[AssembleAFleetFunctionalTest](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/domain/src/test/java/rebelsrescue/fleet/AssembleAFleetFunctionalTest.java)
class assembles a fleet for 1050 passengers.

```java
// When
Fleet fleet = assembleAFleet.forPassengers(numberOfPassengers);
```

Implementing the test requires creating the
[AssembleAFleet](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/domain/src/main/java/rebelsrescue/fleet/api/AssembleAFleet.java)
interface:

```java
public interface AssembleAFleet {
    Fleet forPassengers(int numberOfPassengers);
}
```

As the entry point into the Domain, this interface must be placed in the `api` package.
If the naming bothers you, the `api` package can be named `features`.
The [FleetAssembler](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/domain/src/main/java/rebelsrescue/fleet/FleetAssembler.java)
class implements the `AssembleAFleet` interface.
Note that the interface is named after a command (a verb in the present tense), and the implementation after a common noun.

```java
class FleetAssembler implements AssembleAFleet {

    @Override
    public Fleet forPassengers(int numberOfPassengers) {
        List<StarShip> starShips = getStarShipsHavingPassengersCapacity();
        List<StarShip> rescueStarShips = selectStarShips(numberOfPassengers, starShips);
        return fleets.save(new Fleet(rescueStarShips));
    }
}
```

Implementing the `getStarShipsHavingPassengersCapacity()` method requires introducing the
[StarShipInventory](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/domain/src/main/java/rebelsrescue/fleet/spi/StarShipInventory.java)
interface, which contains a single method, `starShips()`. This interface is added to the `spi` package to fetch the inventory by calling an external API.

```java
private List<StarShip> getStarShipsHavingPassengersCapacity() {
    return starshipsInventory.starShips().stream()
            .filter(starShip -> starShip.passengersCapacity() > 0)
            .sorted(comparingInt(StarShip::passengersCapacity))
            .collect(Collectors.toCollection(ArrayList::new));
}

public interface StarShipInventory {
    List<StarShip> starShips();
}
```

In the `FleetAssembler` class, the `StarShipInventory` inventory is injected through the constructor:

```java
private final StarShipInventory starshipsInventory;

public FleetAssembler(StarShipInventory starShipsInventory) {
    this.starshipsInventory = starShipsInventory;
}
```

Writing the unit test requires an instance of `FleetAssembler`. To simulate the outside world, a **stub** is used.
An interesting technique: here Julien does without Mockito and **creates the stub with a lambda function**:

```java
//Given
var starShips = asList(
        new StarShip("no-passenger-ship", 0, ZERO),
        new StarShip("xs", 10, new BigDecimal("1000")),
        new StarShip("s", 50, new BigDecimal("50000")),
        new StarShip("m", 200, new BigDecimal("70000")),
        new StarShip("l", 800, new BigDecimal("150000")),
        new StarShip("xl", 2000, new BigDecimal("500000")));

StarShipInventory starShipsInventory = () -> starShips;
```

The Rebels Rescue Domain is ready.

Julien goes on to implement a REST controller exposing this logic over the network. A Maven module dedicated to the **infrastructure** is created.
This infrastructure module depends on the domain module.

It contains a Spring MVC REST controller,
[RescueFleetController](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/infrastructure/src/main/java/rebelsrescue/controllers/RescueFleetController.java),
exposing a POST `/rescueFleets` endpoint:

```java
@PostMapping
public ResponseEntity<FleetResource> assembleAFleet(@RequestBody RescueFleetRequest rescueFleetRequest){
    var fleet = assembleAFleet.forPassengers(rescueFleetRequest.numberOfPassengers);
    return created(fromMethodCall(on(this.getClass()).getFleetById(fleet.id())).build().toUri())
            .body(new FleetResource(fleet));
}
```

The IDE cannot find an instance of the `AssembleAFleet` bean. This is expected, because the Domain has no dependency on Spring
and the `FleetAssembler` class therefore cannot be annotated with Spring's `@Component` annotation.
To solve this problem, some developers use bean factories. Julien is not a fan
and prefers to use **component scanning**. **Julien makes sure that Spring knows about our domain, and not the other way around**.
To do this, Julien introduces TWO custom annotations,
[@DomainService](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/domain/src/main/java/ddd/DomainService.java)
and [@Stub](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/domain/src/main/java/ddd/Stub.java),
placed in a `ddd` package.

```java
/**
 * <p>
 * A Domain Service, i.e. a feature that belongs to the domain and the
 * ubiquitous language.
 * </p>
 *
 * @see <a href=
 * "https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf">Domain-Driven Design Reference</a>
 */
@Retention(RetentionPolicy.RUNTIME)
public @interface DomainService {}
```

This annotation documents the classes by referring to the
[Domain-Driven Design Reference](https://www.domainlanguage.com/wp-content/uploads/2016/05/DDD_Reference_2015-03.pdf) document by Eric Evans, the father of DDD.

In the infrastructure layer, the
[DomainConfiguration](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/infrastructure/src/main/java/rebelsrescue/configuration/DomainConfiguration.java)
class configures Spring to scan the beans annotated with `@DomainService` and `@Stub`

```java
@Configuration
@ComponentScan(
        basePackageClasses = {Fleet.class},
        includeFilters = {@ComponentScan.Filter(type = FilterType.ANNOTATION, classes = {DomainService.class, Stub.class})},
        excludeFilters = {@ComponentScan.Filter(type = FilterType.ASSIGNABLE_TYPE, classes = {StarShipInventoryStub.class})})
public class DomainConfiguration {}
```

This approach is interesting. Another approach is to bring in the JSR-330 Dependency Injection annotations through the `jakarta.inject-api` artifact.

At first, to get the application working, you can stub the implementation of `StarShipInventory` by reusing the test stub
[StarShipInventoryStub](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/domain/src/main/java/rebelsrescue/fleet/spi/stubs/StarShipInventoryStub.java),
which is therefore placed in the production code and annotated with the `@Stub` annotation.
Adding this stub makes it possible to deploy the application to production or pre-production.
Julien used this technique at Expedia to save time with the mobile team.

To complete the application, all that remains is to develop the Swapi client using the **StarWars API** [https://swapi.dev/](https://swapi.dev/),
a repository about the Star Wars universe that anyone can use.

The [SwapiClient](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/infrastructure/src/main/java/rebelsrescue/swapi/SwapiClient.java)
class implements the `StarShipInventory` interface. Note that in the infrastructure, you can use Spring's `@Component` annotation.
The Swapi REST API is paginated. The domain will not be polluted by Swapi's technical choice.
Likewise, the unused data returned by Swapi will have no place in the Domain.
Using Swapi will have no impact on the Domain: passengers typed as a String whereas Julien wants an integer in the Domain, fields named differently...

The `SwapiClient` class models the Swapi model with two records,
[SwapiResponse](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/infrastructure/src/main/java/rebelsrescue/swapi/model/SwapiResponse.java)
and [SwapiStarShip](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/infrastructure/src/main/java/rebelsrescue/swapi/model/SwapiStarShip.java).
It uses Spring's `RestTemplate` and converts the Swapi model to the domain (the notion of **adapters**).
It also handles special cases such as the `n/a` and `unknown` strings returned by the Swapi API in the number of passengers,
as well as the thousands separator. This processing is done in the adapter.

The adapter acts as an **anticorruption layer** and removes the `n/a` and `unknown` values. It cleans up the data to keep the Domain clean.

To simulate real SWAPI responses in the unit tests, the
[StarwarsRebelsRescueApplicationTests](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/infrastructure/src/test/java/rebelsrescue/StarwarsRebelsRescueApplicationTests.java)
test class uses a mock server based on [wiremock](https://wiremock.org/)

Julien ends the presentation by deliberately introducing a regression. Following the addition of the `cargoCapacity` field,
`capacity` is renamed to `passengersCapacity`.
This breaks the consumers of our REST API. At this stage of the demo, the REST controller is coupled to the business domain.
The REST resources are the domain objects.
We need to create a representation of what a REST resource is. Julien introduces the
[FleetResource](https://gitlab.com/beyondxscratch/hexagonal-architecture-java-springboot/-/blob/main/infrastructure/src/main/java/rebelsrescue/controllers/FleetResource.java)
record and adds a `deprecations` field to the `StarShipResource` record to warn consumers about the renaming.

Final architecture of the Rebels Rescue application:

![Final hexagonal architecture diagram of the Rebels Rescue application](word-image-2317-4.jpeg)
