---
author: Antoine Rey
categories:
  - experience-report
date: "2015-09-16T05:20:37+00:00"
toc: true
thumbnail: logo-java-performance.png
usePageBundles: true
summary: |-
  This post grew out of a comment on [my previous post](http://javaetmoi.com/en/2015/08/java-code-and-architecture-review-checklist/),
  in which Laurent asked for **hands-on feedback** on using **Java object-to-object mapping frameworks**
  such as [Dozer](https://github.com/DozerMapper/dozer) or [ModelMapper](http://modelmapper.org/).

  In the architecture of an **n-tier application**, an object/object mapping layer can come into play at several levels:

  1. At the entry or exit point of a SOAP web service, to convert the DTOs generated from the WSDL into business objects, or the other way round.
  2. Between the presentation layer and the business service layer, when the former exposes DTOs and the latter works with business objects.
  3. Between the business service layer and the data access layer, to map persistent entities to business objects.

  In the first example, the developer hardly has a choice. In the other 2, it is an architectural decision.
  Introducing a mapping layer is not a decision to be taken lightly: while its purpose is to decouple the layers,
  it makes the application more complex and can degrade its performance.
  Choosing to introduce one, and to use a framework to make it easier to implement, is not a clear-cut decision either.

  This post is divided into 2 parts:

  1. The first one lists the **pros** and **cons** of using **Dozer** compared with a **manual approach**,
  2. and the second one presents the results of a **micro-benchmark** comparing several frameworks:
     **Dozer**, **Orika**, **Selma**, **MapStruct** and **ModelMapper**.
tags:
  - benchmark
  - dozer
  - mapstruct
  - modelmapper
  - orika
  - selma
title: Benchmark of Java object mapping frameworks
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/09/benchmark-of-java-object-mapping-frameworks/

---
[![logo-java-performance:left](logo-java-performance.png)](logo-java-performance.png)
This post grew out of a comment on [my previous post](/en/2015/08/java-code-and-architecture-review-checklist/),
in which Laurent asked for **hands-on feedback** on using **Java object-to-object mapping frameworks**
such as [Dozer](https://github.com/DozerMapper/dozer) or [ModelMapper](http://modelmapper.org/).

In the architecture of an **n-tier application**, an object/object mapping layer can come into play at several levels:

1. At the entry or exit point of a SOAP web service, to convert the DTOs generated from the WSDL into business objects, or the other way round.
1. Between the presentation layer and the business service layer, when the former exposes DTOs and the latter works with business objects.
1. Between the business service layer and the data access layer, to map persistent entities to business objects.

In the first example, the developer hardly has a choice. In the other 2, it is an architectural decision.
Introducing a mapping layer is not a decision to be taken lightly: while its purpose is to decouple the layers,
it makes the application more complex and can degrade its performance.
Choosing to introduce one, and to use a framework to make it easier to implement, is not a clear-cut decision either.

This post is divided into 2 parts:

1. The first one lists the **pros** and **cons** of using **Dozer** compared with a **manual approach**,
1. and the second one presents the results of a **micro-benchmark** comparing several frameworks:
   **Dozer**, **Orika**, **Selma**, **MapStruct** and **ModelMapper**.

## Comparison table: Dozer vs manual mapping in Java

Taken from **real project experience**, the table below lists the pros and cons of Dozer compared with a manual approach.
It is up to you to weigh each pro / con according to your requirements.
| | **Dozer** | **Java** |
|---|---|---|
| **Pros** | - Readable XML for mapping fields: depth of the property path, decoupling between the source/destination mapping and the transformation rule, implicit conversion based on the source and destination types<br>- Code reuse: reusable transformations<br>- Gives structure to the development of mappings<br>- The same mapping can be used both to create a new object and to populate an existing one<br>- Bidirectional mapping for free | - Simplicity<br>- Clear call stack when debugging<br>- Type safe |
| **Cons** | - Poor performance<br>- Mapping is not compiled: no completion in the IDE, refactoring requires searching through the XML<br>- Converters needed to handle complicated cases (and to avoid calling Java code after the Dozer mapping).<br>- Learning the framework and its best practices | - Verbose Java code for null checks and instantiation |

Depending on your expertise, this table could be adapted to other frameworks.

Whichever approach you choose (framework or manual code), only **unit tests** will let you validate the mapping.
Since they cannot be automated, these tests unfortunately turn out to be long and tedious.

## Micro-benchmark

As I could not find any recent comparison of mapping framework performance,
I created the [java-object-mapper-benchmark](http://github.com/arey/java-object-mapper-benchmark) project on GitHub.
It uses **[JMH](https://github.com/openjdk/jmh)** (Java Microbenchmark Harness) to run a micro-benchmark
between Dozer, Selma, ModelMapper, Orika, MapStruct and a hand-written mapping.

The chart below shows the results obtained with the following configuration:

- OS: MacOSX
- CPU: Core i7 2.8GHz 6MB cache x 4 cores
- RAM: 16GB
- JVM: Oracle 1.8.0\_25 64 bits

[![Performance chart: comparison of Java mapping frameworks (Manual, Selma, MapStruct, Orika, ModelMapper, Dozer)](2015-09-mapping-objet-objet2.png)](2015-09-mapping-objet-objet2.png)

As you might expect, hand-written code performs best.
Selma and MapStruct come closest to the performance of hand-written code.
This is because they generate the source code using the **Annotation Processor** introduced in Java 6 (JSR-269).
Based on code **introspection**, Dozer and ModelMapper perform poorly.
Between these 2 categories comes Orika, which uses the **Javassist** library at runtime to generate the mapping bytecode.

To run the benchmark yourself, all you need is Maven, a JDK and 4 command lines:

```sh
git clone https://github.com/arey/java-object-mapper-benchmark.git
cd java-object-mapper-benchmark
mvn clean install
java -jar target/benchmarks.jar
```

## Conclusion

In 2015, using an object/object mapping framework based on code generation rather than introspection seems preferable.
Not only is performance much better, but coupling with the framework is also loose,
since you can remove it and keep the generated code in your SCM.
**Selma** and **MapStruct** are the 2 winners of the benchmark.

Once again, before going down this road, take some time to think it over.
Business entities annotated with Bean Validation and passing through all the layers remain the simplest architecture to implement.
I have already worked on an application where a mapping layer had been put in place from the very start for decoupling reasons,
then gradually removed because its added value was too low.

References:

- [Dozer vs Orika vs Manual (2013)](http://blog.sokolenko.me/2013/05/dozer-vs-orika-vs-manual.html)
- [Java Bean Mapper Performance Tests](http://www.christianschenk.org/blog/java-bean-mapper-performance-tests/) (2007)
- [Selma, le mapping Java à la compilation](http://blog.xebia.fr/2014/04/24/selma-le-mapping-java-a-la-compilation/)
  (Selma, compile-time Java mapping) (2014)
- [Using JMH for Java Microbenchmarking](http://nitschinger.at/Using-JMH-for-Java-Microbenchmarking) (2013)
