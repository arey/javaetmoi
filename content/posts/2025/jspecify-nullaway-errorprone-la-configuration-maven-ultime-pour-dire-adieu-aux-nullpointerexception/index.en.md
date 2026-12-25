---
author: Antoine Rey
categories:
  - maven
  - experience-report
date: "2025-07-05T17:06:00+00:00"
thumbnail: jspecify-logo.svg
usePageBundles: true
summary: |-
 Managing **nullability** in Java has long been a source of bugs and fragmentation.
 Unlike Kotlin, for example, Java does not yet have a native way to express whether a type can be null.
 Who has never cursed a `NullPointerException` in production? With the release of the [**JSpecify**](https://jspecify.dev/)
 specification in July 2024, backed by major players such as Google, Microsoft, JetBrains, Oracle, Sonar and Broadcom (Spring),
 the Java ecosystem finally has a **unified library of nullness annotations**.
 To detect potential NullPointerExceptions effectively at compile time, JSpecify must be combined with static analysis tools
 such as [**NullAway**](https://github.com/uber/NullAway) (Uber) and [**ErrorProne**](https://errorprone.info/) (Google).

 This short article explains how to set up the corresponding **Maven configuration** on an enterprise project.
 It will break your build and your CI whenever you try to pass a `null` variable to a method parameter that does not accept it.

 ![Screenshot of the JSpecify website](/2025/07/jspecify-nullaway-errorprone-la-configuration-maven-ultime-pour-dire-adieu-aux-nullpointerexception/Screenshot-site-JSpecify.png)
tags:
  - errorprone
  - jspecify
  - maven
  - nullaway
title: 'JSpecify + NullAway + ErrorProne: the ultimate Maven configuration to say goodbye to NullPointerException'
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2025/07/jspecify-nullaway-errorprone-ultimate-maven-configuration-to-say-goodbye-to-nullpointerexception/

---

Managing **nullability** in Java has long been a source of bugs and fragmentation.
Unlike Kotlin, for example, Java does not yet have a native way to express whether a type can be null.
Who has never cursed a `NullPointerException` in production? With the release of the [**JSpecify**](https://jspecify.dev/)
specification in July 2024, backed by major players such as Google, Microsoft, JetBrains, Oracle, Sonar and Broadcom (Spring),
the Java ecosystem finally has a **unified library of nullness annotations**.
To detect potential NullPointerExceptions effectively at compile time, JSpecify must be combined with static analysis tools
such as [**NullAway**](https://github.com/uber/NullAway) (Uber) and [**ErrorProne**](https://errorprone.info/) (Google).

This short article explains how to set up the corresponding **Maven configuration** on an enterprise project.
It will break your build and your CI whenever you try to pass a `null` variable to a method parameter that does not accept it.

![Screenshot of the official JSpecify website](Screenshot-site-JSpecify.png)

### JSpecify Maven dependency

Simply add the following dependency to the `<dependencies>` element of your pom.xml:

```xml
<dependency>
    <groupId>org.jspecify</groupId>
    <artifactId>jspecify</artifactId>
    <version>1.0.0</version>
</dependency>
```

At this stage, IDEs such as [IntelliJ, which supports JSpecify](https://www.jetbrains.com/idea/whatsnew/#page__content-jspecify-support),
can already detect errors. Here is an example from [Spring Petclinic](https://github.com/spring-projects/spring-petclinic),
whose Java packages are annotated with `@NullMarked`:

![JSpecify nullability warnings in IntelliJ IDEA on Spring Petclinic](word-image-2599-1.png)

If these warnings do not appear in IntelliJ, check that the **Nullability problems inspections** are enabled:

![Enabling the Nullability problems inspections in the IntelliJ IDEA settings](word-image-2599-2.png)

### Configuring the Maven Compiler Plugin with NullAway and ErrorProne

To make the Maven build fail when a developer does not comply with the JSpecify annotations, the Java compiler must be strictly
configured using Google's **Error Prone** plugin and its **NullAway** extension from Uber:

```xml
<plugin>
 <groupId>org.apache.maven.plugins</groupId>
 <artifactId>maven-compiler-plugin</artifactId>
 <configuration>
   <parameters>true</parameters>
   <compilerArgs>
     <arg>-XDcompilePolicy=simple</arg>
     <arg>--should-stop=ifError=FLOW</arg>
     <arg>-XDaddTypeAnnotationsToSymbol=true</arg>
     <arg>-Xplugin:ErrorProne
       -XepOpt:NullAway:AnnotatedPackages=com.javaetmoi.myapp
       -XepOpt:NullAway:UnannotatedSubPackages=com.javaetmoi.myapp.controller.api,com.javaetmoi.myapp.controller.dto
       -XepOpt:NullAway:JSpecifyMode=true
       -XepDisableAllChecks
       -Xep:NullAway:ERROR
       -XepExcludedPaths:.*/src/test/java/.*
       -XepDisableWarningsInGeneratedCode
       -XepOpt:NullAway:TreatGeneratedAsUnannotated=true
     </arg>
   </compilerArgs>
   <annotationProcessorPaths>
     <path>
       <groupId>com.google.errorprone</groupId>
       <artifactId>error_prone_core</artifactId>
       <version>2.42.0</version>
     </path>
     <path>
       <groupId>com.uber.nullaway</groupId>
       <artifactId>nullaway</artifactId>
       <version>0.12.11</version>
     </path>
   </annotationProcessorPaths>
 </configuration>
</plugin>
```

**Key points:**

- The `-Xep:NullAway:ERROR` option makes the Maven build fail when a potential NullPointerException is detected.
  Without it, the `-XepDisableAllChecks` option would also turn NullAway off, without any message.
  With `-Xep:NullAway:WARN`, only WARNING messages would be printed to the console, and they could go unnoticed.

- The `-Xplugin:ErrorProne` option enables the ErrorProne plugin.

- The `-XepDisableAllChecks` option disables all ErrorProne code checks. Here, ErrorProne is only used for null safety.
  You are free to use ErrorProne to its full extent or not.

- The `-XepOpt:NullAway:AnnotatedPackages=com.javaetmoi.myapp` option enables NullAway on the root Java package of the business application.
  Note that it can be replaced with `-XepOpt:NullAway:OnlyNullMarked` to scan only the packages annotated with `@NullMarked`.

- Conversely, the `-XepOpt:NullAway:UnannotatedSubPackages=com.javaetmoi.myapp.controller.api,com.javaetmoi.myapp.controller.dto` option
  disables NullAway on a list of subpackages. This makes it possible to exclude code generated by plugins such as cxf-codegen-plugin
  or MapStruct, which do not support JSpecify yet.

- The `-XepOpt:NullAway:TreatGeneratedAsUnannotated=true` option excludes classes annotated with `@Generated` from the analysis.
  The `-XepDisableWarningsInGeneratedCode` option is not enough here: it only hides warnings, not errors.

- When using JSpecify in a legacy project, it may be useful to exclude test classes from the analysis
  with the `-XepExcludedPaths:.*/src/test/java/.*` option.

- The `-XepOpt:NullAway:JSpecifyMode=true` option enables full JSpecify support and takes full advantage of the
  [JSpecify semantics](https://github.com/uber/NullAway/wiki/JSpecify-Support), especially for generic types.

- The `-XDaddTypeAnnotationsToSymbol=true` javac argument is required by NullAway 0.12.11 when
  [using a Java version earlier than **Java 22**](https://github.com/uber/NullAway/wiki/JSpecify-Support#supported-jdk-versions).

All the [NullAway](https://github.com/uber/NullAway) options are listed on its [Configuration](https://github.com/uber/NullAway/wiki/Configuration) page.

For Java 16 and later, the [Error Prone installation documentation](https://errorprone.info/docs/installation) explains how to pass flags
to the JVM through the **.mvn/jvm.config** file:

```bash
--add-exports jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.main=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.model=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.processing=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED
--add-exports jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED
--add-opens jdk.compiler/com.sun.tools.javac.code=ALL-UNNAMED
--add-opens jdk.compiler/com.sun.tools.javac.comp=ALL-UNNAMED
```

With this Maven configuration, any attempt to access a potentially null reference will be detected... at compile time,
whether on your development machine or in your Jenkins, GitHub or GitLab CI! No more surprise NullPointerExceptions in production.

Here is the output of the **_mvn compile_** command on the previous example:

```text
[ERROR] COMPILATION ERROR :
[INFO] -------------------------------------------------------------
[ERROR] /Users/arey/Dev/GitHub/spring-petclinic/spring-petclinic/src/main/java/org/springframework/samples/petclinic/owner/OwnerController.java:[106,82] [NullAway] passing @Nullable parameter 'lastName' where @NonNull is required
    (see http://t.uber.com/nullaway )
```

### Conclusion

It took the JSpecify working group five years to formalize and agree on **four Java annotations**.
Over the past year, our **tools**, **IDEs** and **frameworks** have been converging on this set of annotations.
A few **teething problems** remain, such as [this Maven Build Cache Extension bug](https://github.com/apache/maven-build-cache-extension/pull/358),
fixed by my colleague Marco, which caused the IntelliJ Maven sync to fail with the message "java: plug-in not found: ErrorProne".

It is now up to our **business projects** to adopt JSpecify and get ready for Spring Framework 7 and Spring Boot 4, due out in late 2025.
If your projects use the JSR-305 or JetBrains annotations, migrate to JSpecify with the OpenRewrite recipe
[MigrateToJSpecify](https://docs.openrewrite.org/recipes/java/jspecify/migratetojspecify).

Finally, note that Dan Smith has proposed the [JEP draft: Null-Restricted and Nullable Types (Preview)](https://openjdk.org/jeps/8303099),
which aims to add syntax markers directly to the Java language. Adopting JSpecify today will make it easier to adopt this JEP.
