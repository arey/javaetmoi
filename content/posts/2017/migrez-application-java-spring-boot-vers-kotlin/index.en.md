---
author: Antoine Rey
categories:
  - experience-report
  - spring
thumbnail: Kotlin_logo.png
usePageBundles: true
date: "2017-09-25T16:50:26+00:00"
toc: true
summary: |-
  At the last Google I/O conference, held in May 2017, Google made **Kotlin support on Android** official.
  Google is not the only IT player betting on this new language, created by JetBrains (the company behind the IntelliJ IDE)
  and running on the JVM (but not only there).
  Indeed, as early as February 2016,
  [Pivotal was suggesting that developers build **Spring Boot** applications with Kotlin](https://spring.io/blog/2016/02/15/developing-spring-boot-applications-with-kotlin).
  In January 2017, they announced that
  [version 5 of the **Spring Framework** would offer **Kotlin-specific features**](https://spring.io/blog/2017/01/04/introducing-kotlin-support-in-spring-framework-5-0).
  At Gradle, the Kotlin language is now favored over Groovy.

  To discover this newcomer in the galaxy of programming languages, I set out to migrate to Kotlin the Spring Petclinic demo application,
  written in Java with Spring Boot.
  Here I wanted to share its source code, [**spring-petclinic-kotlin**](https://github.com/spring-petclinic/spring-petclinic-kotlin),
  and list the notable differences from its Java version.
tags:
  - kotlin
  - spring-boot
title: Discovering Kotlin by migrating a Spring Boot webapp
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2017/09/discover-kotlin-by-migrating-a-spring-boot-webapp/

---
![Kotlin logo:right](Kotlin_logo.png)

At the last Google I/O conference, held in May 2017, Google made **Kotlin support on Android** official.
Google is not the only IT player betting on this new language, created by JetBrains (the company behind the IntelliJ IDE)
and running on the JVM (but not only there).
Indeed, as early as February 2016,
[Pivotal was suggesting that developers build **Spring Boot** applications with Kotlin](https://spring.io/blog/2016/02/15/developing-spring-boot-applications-with-kotlin).
In January 2017, they announced that
[version 5 of the **Spring Framework** would offer **Kotlin-specific features**](https://spring.io/blog/2017/01/04/introducing-kotlin-support-in-spring-framework-5-0).
At Gradle, the Kotlin language is now favored over Groovy.

To discover this newcomer in the galaxy of programming languages, I set out to migrate to Kotlin the Spring Petclinic demo application,
written in Java with Spring Boot.
Here I wanted to share its source code, [**spring-petclinic-kotlin**](https://github.com/spring-petclinic/spring-petclinic-kotlin),
and list the notable differences from its Java version.

## A smooth migration

With the help of the [Kotlin reference manual](https://kotlinlang.org/docs/reference/), I was able to migrate the application
without too much difficulty and in just a few hours.
IntelliJ made the job much easier: copying and pasting a Java class into a Kotlin file (`.kt` extension) triggered the automatic conversion plugin.
A few manual adjustments were still necessary, though.

Thanks to Kotlin's interoperability with Java, I was able to have Kotlin classes and Java classes live side by side in the same IntelliJ project.
During the migration, this let me check regularly that the application was still working properly.

## Changing conventions

Kotlin changes some of the conventions of the Java language:

**1.** **Classes** and **methods** are **final** by default and cannot be **inherited / overridden** without the `open` keyword.
In Petclinic, the [BaseEntity](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/model/BaseEntity.kt)
class, the parent of all the JPA entities, is declared as follows:

```kotlin
@MappedSuperclass
open class BaseEntity

```

Omitting the `open` keyword triggers a compilation error in the child classes: _"This type is final, so it cannot be inherited from"_.

This change of behavior affects how some third-party libraries work.
Indeed, when annotations such as `@Cacheable` or `@Configuration` are used, the Spring Framework relies on inheritance to instrument the code.
Configuring the [Spring plugin for the Kotlin compiler](https://kotlinlang.org/docs/reference/compiler-plugins.html#kotlin-spring-compiler-plugin)
in the [pom.xml](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/pom.xml)
saves you from adding the open keyword to Spring beans of type `@Component`.

**2.** The **visibility** of methods and classes is **public** by default.
The [Visit](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/visit/Visit.kt)
class, which belongs to the `visit` package, is referenced by the
[Pet](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/owner/Pet.kt)
class from the sibling package `owner`:

```kotlin
class Visit : BaseEntity()
```

**3.** Java's **primitive types** disappear. No more choosing between an int and an Integer: you will use an `Int`.

**4.** The **type of variables** and the **return type of methods** are no longer **declared** on the left but **on the right**.
Excerpt from the `OwnerRepository` interface:
```kotlin
fun findById(@Param("id") id: Int): Owner
```
It takes some getting used to, and brings back habits from the good old Turbo Pascal days.

**5.** By default, no variable can be **null**. The compiler will keep you in line.
When a variable can hold the value null, you have to say so explicitly by following its type with the **?** character

```kotlin
var name: String? = null
```

**6.** The **getters/setters** (accessors) of a class's properties are generated automatically by Kotlin.
In the code, you access a property directly without going through the accessors. Kotlin automatically adds the call to the corresponding accessor.
Where in Java you went through a setter:

```java
james.setLastName("Carter");
```

in Kotlin, you assign the value directly to the property:

```kotlin
james.lastName = "Carter"
```

Of course, Kotlin lets you generate only one of the 2 accessors and/or redefine their implementation.
For example, in [BaseEntity](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/model/BaseEntity.kt).kt,
the isNew property is evaluated from the entity's ID:

```kotlin
val isNew: Boolean
    get() = this.id == null
```

## A lighter syntax

Compared to Java, Kotlin aims to bring **conciseness** without losing readability, and it does so through slight syntax changes.

**1.** The **semicolon `;`** at the end of a statement becomes optional. And when a method contains only a single statement,
**curly braces** and the **`return`** keyword are no longer needed.
Excerpt from the Java PetController:

```java
@ModelAttribute("types")
public Collection<PetType> populatePetTypes() {
    return this.pets.findPetTypes();
}
```

Excerpt from the Kotlin
[PetController](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/owner/PetController.kt):

```kotlin
@ModelAttribute("types")
fun populatePetTypes(): Collection<PetType> = this.pets.findPetTypes()
```

**2.** As for inheritance and interface implementation, the **extends** and **implements** keywords are replaced by the **:** symbol

Java code:

```default
public interface VetRepository extends Repository<Vet, Integer> {
```

Kotlin code:

```kotlin
interface VetRepository : Repository<Vet, Int> {
```

**3.** The Kotlin compiler can **infer** the **type of variables**.
When you declare a variable by assigning it a value (other than null), you no longer need to specify its type.
Example from Owner.kt:

```kotlin
@Column(name = "city")
@NotEmpty
var city = ""
```

4\. The **for each** statement, used to iterate over the elements of a collection, has a different syntax. Kotlin goes from : to **in**.
Note that the variable type is no longer required.

Java version:

```java
for (Pet pet : getPetsInternal()) {
```

Kotlin version:

```kotlin
for (pet in pets) {
```

## Interesting improvements

The added value of Kotlin over Java goes beyond the conventions and syntax changes covered in the 2 previous sections.

**1.** Kotlin can **automatically create** **POJOs** with getters, setters, and the `equals()`, `hashCode()`, `toString()` and `copy()` methods
(the last one being specific to Kotlin) through a mechanism called [**data class**](https://kotlinlang.org/docs/reference/data-classes.html).
The [Vets](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/vet/Vets.kt)
class benefits from this simplification:

```kotlin
@XmlRootElement
data class Vets(var vetList: Collection<Vet>? = null)
```

**2.** In Spring MVC controllers written in Java, it is common to have a **chain of _if else_ conditions** where each block returns a different page.
Excerpt from the `processFindForm` method of the Java class `OwnerController`:

```java
if (results.isEmpty()) {
    result.rejectValue("lastName", "notFound", "not found");
    return "owners/findOwners";
} else if (results.size() == 1) {
    owner = results.iterator().next();
    return "redirect:/owners/" + owner.getId();
} else {
    model.put("selections", results);
    return "owners/ownersList";
}
```

To reduce the number of `return`s, Kotlin lets you use
[if as an expression rather than as a statement](https://kotlinlang.org/docs/reference/control-flow.html).
When a branch contains several statements, the last one is assigned to the `if`; in the example below, that is the name of the page:

```kotlin
return if (results.isEmpty()) {
    result.rejectValue("lastName", "notFound", "not found")
    "owners/findOwners"
} else if (results.size == 1) {
    val foundOwner = results.iterator().next();
    "redirect:/owners/" + foundOwner.id
} else {
    model.put("selections", results)
    "owners/ownersList"
}
```

Safe to say that Kotlin knows how to please SonarQube by limiting the use of the `return` statement.

Another way to write this code is to use the `when` expression, which is a kind of super _switch_ _case_.
In the Kotlin class
[OwnerController](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/owner/OwnerController.kt),
the `if` / `else` give way to `->` branches:

```kotlin
return when {
    results.isEmpty() -> {
        result.rejectValue("lastName", "notFound", "not found")
        "owners/findOwners"
    }
    results.size == 1 -> {
       "redirect:/owners/" + results.first().id    }
    else -> {
        model.put("selections", results)
        "owners/ownersList"
    }
}
```

**3.** Compatible with Java 6, Kotlin introduced **lambdas** before Java 8.
**Collections** have been **enriched** with **methods** to iterate, filter, sort, find an element, get the last one...
You can access them directly, without going through a stream.

Excerpt from the Owner class written in Java 7:

```java
public List<Pet> getPets() {
    List<Pet> sortedPets = new ArrayList<>(getPetsInternal());
    PropertyComparator.sort(sortedPets, new MutableSortDefinition("name", true, true));
    return Collections.unmodifiableList(sortedPets);
}
```

Kotlin counterpart:

```kotlin
fun getPets(): List<Pet> =
        pets.sortedWith(compareBy({ it.name }))
```

The `find()` method searches for an element in a collection.
Note the use of the `?:` operator, which makes it possible to throw an exception if find returns null.
Excerpt from the
[PetTypeFormatter.kt](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/owner/PetTypeFormatter.kt)
class:

```kotlin
findPetTypes.find { it.name == text } ?:
            throw ParseException("type not found: " + text, 0)
```

**4.** Although variables cannot be null by default, we have seen that it is possible to make them nullable.
The **safe call operator `?.`** gives access to properties without fear of NullPointerExceptions:

```kotlin
val compName = pet.name?.toLowerCase()
```

Kotlin offers other very interesting features that I did not get the chance to use in Spring Petclinic.
I am thinking in particular of [**extension functions**](https://kotlinlang.org/docs/reference/extensions.html),
which let you add methods to a class without modifying it.

## More debatable changes

**1.** Declaring **constants** no longer involves putting the **`static final`** keywords in front of a class property.
Instead, Kotlin offers constants with global scope or **companion** objects.

Global constants (excerpt from
[PetControllerTest.kt](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/test/kotlin/org/springframework/samples/petclinic/owner/PetControllerTest.kt)):

```kotlin
const val TEST_OWNER_ID = 1
const val TEST_PET_ID = 1
```

Constants internal to a class (excerpt from
[PetValidator.kt](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/owner/PetValidator.kt)):

```kotlin
companion object {
    const val REQUIRED = "required"
}
```

**2.** A Spring and JPA developer makes heavy use of **annotations**.
However, when the property is multi-valued (an array), Kotlin requires the **arrayOf** function.
Example of a JPA `@OneToMany` mapping taken from
[Owner.kt](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/3e376fc529021c2a44ee235d6d5616ff4c95fe35/src/main/kotlin/org/springframework/samples/petclinic/owner/Owner.kt):

```kotlin
@OneToMany(cascade = arrayOf(CascadeType.ALL), mappedBy = "owner")
var pets: MutableSet<Pet> = HashSet()
```

Here, we do lose some readability compared to Java.
Fortunately, this annoyance should be fixed in a future version of Kotlin: [KT-11235](https://youtrack.jetbrains.com/issue/KT-11235)

## Conclusion

For a Java developer, learning Kotlin will not take too much effort.
Without revolutionizing Java, Kotlin modernizes its syntax. It brings a few new features that you really appreciate once you have had a taste of them.

As a Kotlin beginner, I welcome any suggestion for improvement (and there must be some!!). All contributors are welcome.

To take the exercise all the way, it would be interesting to migrate the Maven build to a Gradle build written in Kotlin
(see [#2](https://github.com/spring-petclinic/spring-petclinic-kotlin/issues/2)). Here again, volunteers are welcome.

Resources:

- [Kotlin version of Spring Petclinic](https://github.com/spring-petclinic/spring-petclinic-kotlin)
- [Kotlin language reference documentation](https://kotlinlang.org/docs/reference)
- [Developing Spring Boot applications with Kotlin](https://spring.io/blog/2016/02/15/developing-spring-boot-applications-with-kotlin)
- [Introducing Kotlin support in Spring Framework 5.0](https://spring.io/blog/2017/01/04/introducing-kotlin-support-in-spring-framework-5-0)
- [Java vs Kotlin: a comparison of the native Android languages (in French)](https://blog.kreactive.com/java-vs-kotlin-le-comparatif-des-langages-natifs-android)
