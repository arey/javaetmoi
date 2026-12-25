---
author: Antoine Rey
categories:
  - experience-report
thumbnail: gradle-logo.png
usePageBundles: true
date: "2017-11-22T07:40:41+00:00"
toc: true
summary: |-
  To conclude [my previous post](http://javaetmoi.com/en/2017/09/discover-kotlin-by-migrating-a-spring-boot-webapp/), I suggested **migrating the
  [Maven build](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/c66b152b83be2cdf8c28ca4e3e8869158b47a40b/pom.xml)
  of a Spring Boot 2 web application to a Gradle build based on the Kotlin language**.
  That is now done. But although Gradle now **favors** the **Kotlin** **DSL** over **Groovy**,
  its [user guide](https://docs.gradle.org/4.3.1/userguide/userguide.html) has not been updated yet and documentation is hard to find.
  You have to go through the [kotlin-dsl](https://github.com/gradle/kotlin-dsl) GitHub project to get a few tutorials and examples.
  Fortunately, GitHub is teeming with other examples, especially among the projects backed by Pivotal's Spring Boot contributors.

  Without further ado, here is the [build.gradle.kts](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/master/build.gradle.kts) configuration file
  of the Kotlin version of Spring Petclinic.
tags:
  - gradle
  - kotlin
  - spring-boot
title: Gradle build in Kotlin for a Spring Boot webapp
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2017/11/gradle-build-with-kotlin-dsl-for-a-spring-boot-webapp/

---
[![Gradle logo:right](gradle-logo.png)](gradle-logo.png) To conclude [my previous post](/en/2017/09/discover-kotlin-by-migrating-a-spring-boot-webapp/), I suggested **migrating the
[Maven build](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/c66b152b83be2cdf8c28ca4e3e8869158b47a40b/pom.xml)
of a Spring Boot 2 web application to a Gradle build based on the Kotlin language**.
That is now done. But although Gradle now **favors** the **Kotlin** **DSL** over **Groovy**,
its [user guide](https://docs.gradle.org/4.3.1/userguide/userguide.html) has not been updated yet and documentation is hard to find.
You have to go through the [kotlin-dsl](https://github.com/gradle/kotlin-dsl) GitHub project to get a few tutorials and examples.
Fortunately, GitHub is teeming with other examples, especially among the projects backed by Pivotal's Spring Boot contributors.

Without further ado, here is the [`build.gradle.kts`](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/master/build.gradle.kts) configuration file
of the Kotlin version of Spring Petclinic.

## The build.gradle.kts file

```java
import org.jetbrains.kotlin.gradle.tasks.KotlinCompile

buildscript {

    extra["kotlinVersion"] = "1.1.60"
    extra["springBootVersion"] = "2.0.0.M6"
    extra["jUnitVersion"] = "5.0.0"
    extra["boostrapVersion"] = "3.3.6"
    extra["jQueryVersion"] = "2.2.4"
    extra["jQueryUIVersion"] = "1.11.4"

    val springBootVersion: String by extra

    repositories {
        mavenCentral()
        maven("https://repo.spring.io/milestone")
    }

    dependencies {
        classpath("org.springframework.boot:spring-boot-gradle-plugin:$springBootVersion")
        classpath("org.junit.platform:junit-platform-gradle-plugin:1.0.2")
    }
}

plugins {
    val kotlinVersion = "1.1.60"

    id("org.jetbrains.kotlin.jvm") version kotlinVersion
    id("org.jetbrains.kotlin.plugin.spring") version kotlinVersion
    id("io.spring.dependency-management") version "1.0.3.RELEASE"
}

apply {
    plugin("org.springframework.boot")
}

val kotlinVersion: String by extra
val springBootVersion: String by extra
val jUnitVersion: String by extra
val boostrapVersion: String by extra
val jQueryVersion: String by extra
val jQueryUIVersion: String by extra

version = springBootVersion

tasks {
    withType<KotlinCompile> {
        kotlinOptions {
            jvmTarget = "1.8"
            freeCompilerArgs = listOf("-Xjsr305=strict")
        }
    }
}

repositories {
    mavenCentral()
    maven("https://repo.spring.io/milestone")
}

dependencies {
    compile("org.springframework.boot:spring-boot-starter-actuator")
    compile("org.springframework.boot:spring-boot-starter-cache")
    compile("org.springframework.boot:spring-boot-starter-data-jpa")
    compile("org.springframework.boot:spring-boot-starter-web")
    compile("org.springframework.boot:spring-boot-starter-thymeleaf")
    compile("javax.cache:cache-api")
    compile("org.jetbrains.kotlin:kotlin-stdlib:$kotlinVersion")
    compile("org.jetbrains.kotlin:kotlin-reflect:$kotlinVersion")
    compile("org.webjars:webjars-locator")
    compile("org.webjars:jquery:$jQueryVersion")
    compile("org.webjars:jquery-ui:$jQueryUIVersion")
    compile("org.webjars:bootstrap:$boostrapVersion")

    testCompile("org.springframework.boot:spring-boot-starter-test")
    testCompile("org.junit.jupiter:junit-jupiter-api:$jUnitVersion")
    testRuntime("org.junit.jupiter:junit-jupiter-engine:$jUnitVersion")

    runtime("org.hsqldb:hsqldb")
    runtime("mysql:mysql-connector-java")
}
```

## A few explanations

The **Kotlin DSL for Gradle** makes declaring plugins easier by relying on the
[`plugins {}` block](https://github.com/gradle/kotlin-dsl/blob/v0.12.3/doc/getting-started/Configuring-Plugins.md).
For example, the plugin that compiles the application's Kotlin source code is declared in this block.
Because of [a JUnit 5 bug](https://github.com/junit-team/junit5/issues/768), the `junit-platform-gradle-plugin` plugin had to stay declared
in the `buildscript {}` block. A workaround exists, but it does not work properly when plugins are pulled from several Maven repositories,
which is the case for the `spring-boot-gradle-plugin` plugin in its 2.0.0.M6 milestone version, not yet published to Maven Central.

The Spring Boot plugin for Gradle, `org.springframework.boot`, plays a triple role:

1. **Building** the **executable uber-JAR**
1. **Running** the webapp from the command line with `gradle bootRun`
1. **Dependency management**

Let's dwell for a moment on dependency management. Working hand in hand with the
[Dependency Management plugin](https://github.com/spring-gradle-plugins/dependency-management-plugin/) `io.spring.dependency-management`,
the Spring Boot plugin saves you from declaring the version of the dependencies declared in the `dependencies {}` block;
at least, those declared in the `spring-boot-dependencies` Maven BOM that it imports.

Centralizing the versions that are not declared in the BOM is done with the `extra` property, declared as a Kotlin extension.
It is a pity, though, that `extra` is not visible from the `plugins {}` block.

## Conclusion

Compared with the original [`pom.xml`](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/c66b152b83be2cdf8c28ca4e3e8869158b47a40b/pom.xml),
the Gradle build does not yet include generating the CSS from LESS
([issue #4](https://github.com/spring-petclinic/spring-petclinic-kotlin/issues/4)).
As I am new to both Kotlin and Gradle, any suggestion for improving the
[`build.gradle.kts`](https://github.com/spring-petclinic/spring-petclinic-kotlin/blob/master/build.gradle.kts) is welcome.
I look forward to your pull requests :-)

References:

- [Better dependency management for Gradle](https://spring.io/blog/2015/02/23/better-dependency-management-for-gradle) (Andy Wilkinson)
- [Spring Boot Gradle plugin](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#build-tool-plugins-gradle-plugin)
  (Spring Boot reference manual)
- [sdeleuze/spring-kotlin-functional](https://github.com/sdeleuze/spring-kotlin-functional) GitHub project (Sébastien Deleuze)
- [mixitconf/mixit](https://github.com/mixitconf/mixit) GitHub project (MiXiT website)
