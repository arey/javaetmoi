---
author: Antoine Rey
categories:
  - conference
  - spring
date: "2025-04-21T12:04:33+00:00"
toc: true
thumbnail: logo/logo-spring-boot.webp
featureImage: word-image-2482-1.jpeg
featureImageAlt: "Sébastien Deleuze at Devoxx France 2025"
usePageBundles: true
summary: |-
  Conference: [Devoxx France 2025](https://www.devoxx.fr/)<br>
  Date: April 17, 2025<br>Speaker: [Sébastien Deleuze](https://seb.deleuze.fr/) (Broadcom)<br>
  Format: Talk (45 min) / [YouTube replay](https://www.youtube.com/watch?v=4EAxhhSWgw4)

  Sébastien is a Core Committer on [Spring Framework](https://spring.io/projects/spring-framework),
  and also works on topics that cut across the Spring portfolio: Kotlin support, null-safety (with [JSpecify](https://jspecify.dev/)) and optimization.
  The ambition of this talk is to show us **how to improve the efficiency of 80% of Spring applications**, whether new or legacy.

  There are many reasons to improve the efficiency of our applications:

  - **Lower the cost** of running applications
  - **Sustainability**, by reducing energy, memory and CPU consumption
  - **Optimize** applications for **containers** (in the Cloud or on-premises)

  To achieve this, Sébastien offers us 3 technologies:

  1. **CDS**: a relatively old technology that has improved with each version of Java
  2. **AOT cache**: Java 24 lets you use the AOT cache, an improved version of CDS. Sébastien predicts that AOT Cache will take off with the Java 25 LTS
  3. **AOT cache with profiling**: an experimental and promising technology

  ![Sébastien Deleuze at Devoxx France 2025](/2025/04/optimisez-vos-applications-spring-boot-avec-cds-et-le-projet-leyden/word-image-2482-1.jpeg)
tags:
  - devoxx
  - spring-boot
  - spring-framework
title: Optimize your Spring Boot applications with CDS and Project Leyden
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2025/04/optimize-your-spring-boot-applications-with-cds-and-project-leyden/

---
Conference: [Devoxx France 2025](https://www.devoxx.fr/)  
Date: April 17, 2025  
Speaker: [Sébastien Deleuze](https://seb.deleuze.fr/) (Broadcom)  
Format: Talk (45 min) / [YouTube replay](https://www.youtube.com/watch?v=4EAxhhSWgw4)

Sébastien is a Core Committer on [Spring Framework](https://spring.io/projects/spring-framework),
and also works on topics that cut across the Spring portfolio: Kotlin support, null-safety (with [JSpecify](https://jspecify.dev/)) and optimization.
The ambition of this talk is to show us **how to improve the efficiency of 80% of Spring applications**, whether new or legacy.

There are many reasons to improve the efficiency of our applications:

- **Lower the cost** of running applications
- **Sustainability**, by reducing energy, memory and CPU consumption
- **Optimize** applications for **containers** (in the Cloud or on-premises)

To achieve this, Sébastien offers us 3 technologies:

1. **CDS**: a relatively old technology that has improved with each version of Java
1. **AOT cache**: Java 24 lets you use the AOT cache, an improved version of CDS. Sébastien predicts that AOT Cache will take off with the Java 25 LTS
1. **AOT cache with profiling**: an experimental and promising technology

These 3 technologies require a **training run**. This practice run of the application consists of launching it to load the classes
and create a cache, which is then used for production deployments. The benefit is threefold:

- Reduced **startup time**
- Reduced **memory footprint**
- Faster JVM **warmup**

![Training run workflow](word-image-2482-2.png)

## 1\. Class Data Sharing (CDS)

Available since **Java 5**, **CDS** has kept evolving with each version of Java.

For convenience (especially for the extraction feature), Sébastien recommends **Java 17** and **Spring Boot 3.3** or later as a prerequisite.

To use the [CDS](https://docs.spring.io/spring-framework/reference/integration/cds.html) feature,
a CDS **archive** (**.jsa format**) must be created for the application's classpath.
Spring Framework provides a mechanism that makes this archive easier to create. Once the archive is available, you can use it through a JVM flag.

Creating the CDS archive requires 2 JVM parameters:

- `-Dspring.context.exit=onRefresh`: starts the non-lazy Spring singleton beans, then stops the application.
- `-XX:ArchiveClassesAtExit=spring-petclinic.jsa`: creates the CDS archive when the JVM stops.

![java -Dspring.context.exit=onRefresh](word-image-2482-3.png)

The **Spring Boot** **Maven** and **Gradle plugins** let you create a **executable JAR**.
Having a single JAR is very handy for deploying an application and downloading it from the company's Maven repository,
but it is **not efficient** with CDS, which does not support nested JARs.
Spring Boot 3.3 made [CDS support](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.3-Release-Notes#cds-support) easier
by adding a **JAR self-extraction feature** through the `-Djarmode=tools` parameter.
The following command shows how to use it:

```bash
java -Djarmode=tools -jar spring-petclinic.jar extract
```

![CDS file layout](cds-file-layout.png)

Sébastien gives a demo using the [Spring Petclinic](https://github.com/spring-projects/spring-petclinic) application.

Command that uses the CDS archive when starting the application:

```bash
java -XX:SharedArchiveFile=spring-petclinic.jsa -jar spring-petclinic.jar
```

In the demo, the **startup gain** is **19%.** Note that using CDS can cause side effects if you do not follow these **best practices**:

- Ideally, use the **same JVM** to capture the CDS archive and to run the application
- Specify the **classpath** with the **full list of JARs** and **do not use the \* wildcard**
- The **timestamp of the JARs** must be **preserved**
- Any additional JARs must be added at the end of the classpath.

The startup step needed to record the CDS archive is called the **training run**.
This step can be integrated into the CI/CD pipeline that builds the Spring application.
Spring Petclinic uses an in-memory H2 database. An enterprise application will connect to PostgreSQL or MongoDB.
The Spring settings differ depending on the external dependencies of the application. Sébastien recommends having a look at the
[spring-lifecycle-smoke-tests](https://github.com/spring-projects/spring-lifecycle-smoke-tests/tree/main#training-run-configuration) repository,
which gives various configuration examples for Spring Data, Spring Batch, Spring Cloud, Kafka, Spring Security...

![Training run configuration for your database](word-image-2482-5.png)

For example, to prevent a Spring Data JPA application from calling the database, you can **stop Hibernate from reading the metadata**.
Since Hibernate can no longer determine the dialect automatically, you then have to specify it.

```properties
# Specify explicitly the dialect (here for PostgreSQL, adapt for your database)
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect

# Disable Hibernate usage of JDBC metadata
spring.jpa.properties.hibernate.boot.allow_jdbc_metadata_access=false

# Database initialization should typically be performed outside of Spring lifecycle
spring.jpa.hibernate.ddl-auto=none
spring.sql.init.mode=never
```

The [Buildpack support](https://docs.spring.io/spring-boot/maven-plugin/build-image.html#build-image) in the Spring Boot Maven and Gradle plugins
turns a Spring Boot application into an OCI (Docker) image. Commands:

```bash
mvn spring-boot:build-image
gradle bootBuildImage
```

![CDS support in Buildpacks](word-image-2482-6.png)

CDS support is available in Buildpacks by enabling the [**BP\_JVM\_CDS\_ENABLED**](https://github.com/paketo-buildpacks/spring-boot) **flag**.
Example of Maven configuration:

```xml
<plugin>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-maven-plugin</artifactId>
	<configuration>
		<image>
			<env>
				<BP_JVM_CDS_ENABLED>true</BP_JVM_CDS_ENABLED>
			</env>
		</image>
	</configuration>
</plugin>
```

**Buildpack** performs the **training run** and **adds the jsa archive to the container**.

For a moderate effort, the **startup time of Spring Petclinic** drops, in the demo, **from 3 seconds** to 1.8 seconds.

## 2\. AOT Cache

The successor to CDS, **AOT Cache** (Ahead-Of-Time Cache) is a JVM feature built into **Java 24**
that **improves the efficiency of our Java applications**.
[**Spring AOT**](https://docs.spring.io/spring-framework/reference/core/aot.html), which reduces startup times,
is a Spring feature that is mandatory for native images but optional on the JVM.
Sébastien sees a synergy between AOT Cache and Spring AOT.

Using Spring AOT imposes some constraints, such as pre-configuring the **Spring profiles**.
The GitHub repo [sdeleuze/demo-profile-aot](https://github.com/sdeleuze/demo-profile-aot) shows how to enable Spring profiles in a Maven and Gradle build.

Designed as part of **Project Leyden**, [JEP 483 Ahead-of-Time Class Loading & Linking](https://openjdk.org/jeps/483) is available in Java 24,
and improvements are planned in later versions of Java. Using it is a good investment.

![AOT Cache and Spring AOT are different but they combine well](word-image-2482-7.png)

Creating the AOT cache takes 2 steps:

The **1st step** is to generate the `.aotconf` file with the `-XX:AOTMode=record` option and the following command line:

```bash
java -XX:AOTMode=record -XX:AOTConfiguration=spring-petclinic.aotconf \
-jar spring-petclinic.jar
```

Beforehand, as with CDS, the executable JAR must have been extracted using `-Djarmode=tools`.

The **2nd step** is to generate an `.aot` file with the `-XX:AOTMode=create` option and the following command line:

```bash
java -XX:AOTMode=create -XX:AOTConfiguration=spring-petclinic.aotconf -XX:AOTCache=spring-petclinic.aot -jar spring-petclinic.jar
```

The **startup time of Spring Petclinic** **drops to 2.61 seconds**, then to **2.2 seconds** when Spring AOT is added:

![Spring Petclinic startup time (seconds)](word-image-2482-8.png)

## 3\. AOT Cache with code compilation and Spring AOT

Sébastien reminds us that this is only the beginning of the story, and that these startup times with AOT Cache can only get better in the future.
Indeed, Project Leyden plans further improvements, including the 3 draft JEPs:

1. [**Ahead-of-Time Method Profiling**](https://openjdk.org/jeps/515): improved warmup time
1. [**Ahead-of-time Command Line Ergonomics**](https://openjdk.org/jeps/8350022): a single step instead of 2 to create the .aotconf and .aot files
1. [**Ahead-of-time Code Compilation**](https://openjdk.org/jeps/8335368): retrieves the native code from the JIT to reuse it in production

Sébastien gives us a live demo based on a **version of the JDK compiled locally with the latest Project Leyden features**.
This time, the workflow is slightly different: we do not stop after startup. We let the application run.
Sébastien uses the [**oha**](https://github.com/hatoo/oha) tool to warm up the JVM, and measures very significant improvements,
even though the technology is still a work in progress. Judge for yourself:

![Spring Petclinic startup time (seconds)](word-image-2482-9.png)

![Warmup with and without AOT cache](word-image-2482-10.png)

- Blue curve: classic JVM that takes its time to warm up
- Red curve: AOT profiling. Fairly fast warmup.
- Yellow curve: warmup down from 30 to 7 seconds. Works on legacy applications

## Summary

The summary table below compares 3 technologies for optimizing a Java application:

![Comparing GraalVM, Project CRaC and AOT cache](word-image-2482-11.png)

1. [**GraalVM**](https://www.graalvm.org/): the free version of GraalVM comes with the
   [serial Garbage Collector](https://www.graalvm.org/latest/reference-manual/native-image/optimizations-and-performance/MemoryManagement/),
   suited to applications with a low memory footprint and a small heap. The G1 GC is only available in Oracle GraalVM.
   Advantage: memory consumption cut to the minimum. Not made for applications that are deployed / built several times a day.
   It depends on the size of the app: fine for a microservice, but not for a monolith. Spring does the work of preconfiguring GraalVM.
   But what about the other libraries that do not support GraalVM, and for which developers have to add metadata?
   Sébastien considers GraalVM a niche for 5 to 10% of Spring applications. That said, work is under way to improve its support in Spring.
1. **JVM with** [**Project CRaC**](https://docs.azul.com/core/crac/crac-introduction): Sébastien is rather harsh on this technology,
   which has 2 huge flaws: it is Linux only and, above all, its lifecycle requires restoring the application (filesystem handles, network sockets...).
   What about support in other libraries? The API of these libraries can be a blocker.
   Worse still: the snapshot image of the JVM contains the credentials. So Sébastien does not recommend CRaC for production.
   The technology has its limits despite the efforts of the Spring team.
1. **JVM with AOT cache**: usable on a large number of legacy projects. Startup time is 2 to 4 times shorter. The side effects are limited.
   The CI must be adapted to run the warmup.

Project Leyden and the JVM keep evolving. Proof of this is Project Leyden's Pull Request [#44](https://github.com/openjdk/leyden/pull/44)
from February 2025: **8350488: \[leyden\] Experimental AOT-only mode**

Other improvements for legacy applications will be announced at the [Spring IO conference](https://2025.springio.net/),
to be held from May 21 to 23, 2025 in Barcelona.

Finally, Sébastien has a request: he is looking for larger open source applications based on Spring Boot
to use in his benchmarks, more realistic than the Petclinic demo application.

If you want to dig deeper into the topic, I recommend reading the article
[Spring Boot CDS support and Project Leyden anticipation](https://spring.io/blog/2024/08/29/spring-boot-cds-support-and-project-leyden-anticipation),
published by Sébastien on August 29, 2024.
