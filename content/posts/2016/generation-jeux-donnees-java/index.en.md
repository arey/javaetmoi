---
author: Antoine Rey
categories:
  - test
date: "2016-03-24T07:36:23+00:00"
toc: true
thumbnail: logo/logo-java-duke.png
featureImage: artist.png
featureImageAlt: "artist"
usePageBundles: true
summary: |-
  **Datasets** are an integral part of testing. Putting a dataset together requires **functional knowledge**,
  both of the nature of the data and of the test scenario you have in mind.
  Using **realistic** **datasets** helps people understand the **test scenario** and therefore contributes to its documentation.
  If you could **generate** these very datasets, would you be interested?
  That is precisely the subject of this post and of a modest **tool** named **JavaBean Marshaller**.

  ![artist](/2016/03/generation-jeux-donnees-java/artist.png)
tags:
  - javapoet
  - test
title: Generating test data in Java
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2016/03/generating-test-data-in-java/

---
**Datasets** are an integral part of testing. Putting a dataset together requires **functional knowledge**,
both of the nature of the data and of the test scenario you have in mind.
Using **realistic** **datasets** helps people understand the **test scenario** and therefore contributes to its documentation.
If you could **generate** these very datasets, would you be interested?
That is precisely the subject of this post and of a modest **tool** named **JavaBean Marshaller**.

## Context

Over the course of my assignments, I have come across several **in-house dataset generation tools** (often wrongly called mocks).
They work by letting you **save** object graphs in XML or JSON format, then **reload** them.
These datasets are used in tests or to stub out unavailable dependencies.
Saving the datasets can be triggered using AOP.

Very handy as they are, these tools nevertheless suffer from some **limitations**:

- XML and JSON files are relatively slow to reload, especially for unit tests, which must stay fast
- Pieces of datasets cannot be shared between several tests
- Maintenance and refactoring are made difficult
- Cyclic object graphs are complex (IDREF in XML or XStream JSON)
- Bidirectional relationships are complex
- The dataset format is coupled to a marshalling technology (e.g. JAXB, Jackson)

Based on this observation, I wondered whether these limitations could be overcome.
The solution that instantly came to mind was to use a format other than XML or JSON, namely **Java**.
After all, when we write datasets by hand, we do it in Java (unless we use tools such as DbUnit).
The Java language is still what comes most naturally to Java developers.
What's more, since they are checked at compile time, the datasets will be easy to maintain.

## JavaBean Marshaller

Available as open source on GitHub, the [**JavaBean Marshaller project**](https://github.com/arey/javabean-marshaller) provides
the [JavaBeanMarshaller](https://github.com/arey/javabean-marshaller/blob/master/src/main/java/com/javaetmoi/javabean/JavaBeanMarshaller.java) utility class.
You pass the root object of your Java object graph as a parameter of the `generateJavaCode` method.
As output, **a Java class that can reinstantiate your object graph is created.**

An example will make things much clearer. Let's take the class diagram below.
![artist](artist.png)
Although not shown on this diagram, the `Album` and `Artist` classes have getters / setters and a no-arg constructor.

Let's imagine an instance of an `Artist` class referencing one single `Album`.
Here is the corresponding, deliberately very compact, piece of code:

```java
Artist u2 = new Artist(1, "U2", ArtistType.GROUP);
Album joshuaTree = new Album("The Joshua Tree", LocalDate.of(1987, Month.MARCH, 9), u2);
u2.getAlbums().add(joshuaTree);
```

Let's add the Maven dependency, along with `commons-logging`, which Commons BeanUtils needs at runtime:

```xhtml
<dependency>
    <groupId>com.javaetmoi.util</groupId>
    <artifactId>javaetmoi-javabean-marshaller</artifactId>
    <version>1.0.3</version>
</dependency>
<dependency>
    <groupId>commons-logging</groupId>
    <artifactId>commons-logging</artifactId>
    <version>1.2</version>
</dependency>
```

Then let's call the `JavaBeanMarshaller.generateJavaCode(u2)` method.

An `ArtistFactory` class containing the following code is generated:

```java
import com.javaetmoi.javabean.domain.Album;
import com.javaetmoi.javabean.domain.Artist;
import com.javaetmoi.javabean.domain.ArtistType;
import java.time.LocalDate;
import java.time.Month;
import java.util.ArrayList;
import java.util.List;

public class ArtistFactory {
  public static Artist newArtist() {
    Artist artist1 = new Artist();
    List<Album> albums1 = new ArrayList<>();
    Album album1 = new Album();
    album1.setArtist(artist1);
    album1.setReleaseDate(LocalDate.of(1987, Month.MARCH, 9));
    album1.setName("The Joshua Tree");
    albums1.add(album1);
    artist1.setAlbums(albums1);
    artist1.setName("U2");
    artist1.setId(1L);
    artist1.setType(ArtistType.GROUP);
    return artist1;
  }
}
```

This class compiles. More verbose than the original code, it has the merit of structuring the creation of an instance,
and its code is readable by any Java developer.
Depending on your test cases, you are free to change the values, add other albums...

## Features

In version 1.0.0, the **_JavaBean marshaller_** project supports:

- JDK 7 and 8
- Collections
- Maps
- 1- and 2-dimensional object arrays
- Unidirectional and bidirectional relationships
- Cyclic graphs
- Many JDK types:
  - Primitive types: `boolean`, `short`, `float`...
  - Common object types: `Boolean`, `String`, `BigDecimal`
  - Enums
  - Dates: `java.util.Date`, `java.sql.Date`, `Calendar`, `XMLGregorianCalendar`
  - Java 8 Date & Time API: `LocalDate`, `Period`, `Instant`...
- Third-party libraries:
  - JodaTime: `DateTime`, `Period`, `Instant`...

## Extensible

Open to extension, the **_JavaBean marshaller_** generator lets you add to the supported types:

- Other JDK classes
- Classes from third-party frameworks
- Classes from a business application

The extension mechanism relies on the [`CodeGenerator`](https://github.com/arey/javabean-marshaller/blob/master/src/main/java/com/javaetmoi/javabean/generator/CodeGenerator.java) interface.
All you have to do is implement this interface, then register the instance
with the [`JavaBeanMarshaller`](https://github.com/arey/javabean-marshaller/blob/master/src/main/java/com/javaetmoi/javabean/JavaBeanMarshaller.java).
The [`DefaultCodeGenerator`](https://github.com/arey/javabean-marshaller/blob/master/src/main/java/com/javaetmoi/javabean/generator/DefaultCodeGenerator.java) abstract class
makes the implementation lighter.

Let's go back to the previous example and try to change the generated code.
Instead of calling the no-arg constructor of the [`Album`](https://github.com/arey/javabean-marshaller/blob/master/src/test/java/com/javaetmoi/javabean/domain/Album.java) class,
we want to use the constructor that takes its properties as parameters.
To do so, we create an [`AlbumGenerator`](https://github.com/arey/javabean-marshaller/blob/master/src/test/java/com/javaetmoi/javabean/generator/AlbumGenerator.java) class
extending [`DefaultCodeGenerator`](https://github.com/arey/javabean-marshaller/blob/master/src/main/java/com/javaetmoi/javabean/generator/DefaultCodeGenerator.java).

```java
public class AlbumGenerator extends DefaultCodeGenerator<Album> {

    @Override
    public void generateSetter(MethodSpec.Builder method, SetterParam param) {
        Album album = getValue(param);
        Item releaseDate = param.getMarshaller().buildItem(album.getReleaseDate());
        String artistVarName = param.getMarshaller().getVariableName(album.getArtist());
        method.addStatement("$L.add(new $T(\"$L\", "+releaseDate.getPattern()+", $L))", param.getVarName(), param.getValueClass(), album.getName(), releaseDate.getVal(), artistVarName);
    }
}
```

As you can see, implementing the `generateSetter` method requires working with the generator's API.
The `$T` and `$L` tokens and the `MethodSpec.Builder` class come from the [Javapoet](https://github.com/square/javapoet) framework,
on which the generator relies. We will come back to it in the next section.
The many [existing implementations](https://github.com/arey/javabean-marshaller/tree/master/src/main/java/com/javaetmoi/javabean/generator)
can serve as documentation.

Taking the same object graph and using the `AlbumGenerator`,

```default
Artist u2 = new Artist(1, "U2", ArtistType.GROUP);
Album joshuaTree = new Album("The Joshua Tree", LocalDate.of(1987, Month.MARCH, 9), u2);
u2.getAlbums().add(joshuaTree);
JavaBeanMarshaller.register(new AlbumGenerator());
JavaBeanMarshaller.generateJavaCode(u2);
```

the `newArtist` method becomes more concise:

```default
public static Artist newArtist() {
  Artist artist1 = new Artist();
  List<Album> albums1 = new ArrayList<>();
  albums1.add(new Album("The Joshua Tree", LocalDate.of(1987, 3, 9), artist1));
  artist1.setAlbums(albums1);
  artist1.setName("U2");
  artist1.setId(1L);
  artist1.setType(ArtistType.GROUP);
  return artist1;
}
```

## How it works

Internally, the `JavaBeanMarshaller` class performs a graph traversal. To do this, it relies on the `PropertyUtils` class
from **Commons BeanUtils**. The beans already processed are remembered in a `Set`.

Java code generation relies on the **Javapoet** library created by Square.
Although the generated code is simple and could have been produced without a third-party library, Javapoet brings:

1. Management of package imports
1. The addition of the ; at the end of each statement
1. A syntax inspired by `String.format()` that avoids string concatenation (`$T`, `$L` and `$N` tokens)

A dataset generation tool that makes testing easier had a duty to be tested itself. And so it is.
Its [test coverage is available on Coveralls.io](https://coveralls.io/github/arey/javabean-marshaller?branch=master).

The unit tests all rely on the same strategy:

1. Create an object graph
1. Call the `generateJavaCode` method, which generates the Java class
1. Compile the class (using the JDK's `getSystemJavaCompiler` method)
1. Call the static method that recreates the object graph
1. Compare the 2 object graphs (Unitils' `assertReflectionEquals` method)

## Conclusion

In this post, you have become acquainted with a very young Java dataset generator (its 1st release dates from March 19, 2016).
I am counting on you to confirm (or not) that it is useful. Feel free to send me the cases I did not anticipate, too.
And if you would like to contribute, you are most welcome.

A next step will be to make this generator less intrusive. Indeed, once the dataset has been generated,
you have to remember to remove the call to `JavaBeanMarshaller` from the production code, as well as the Maven dependency.
Using an agent and an annotation would be one solution. To be continued...
