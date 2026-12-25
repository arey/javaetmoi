---
author: Antoine Rey
categories:
  - experience-report
date: "2024-08-25T15:54:14+00:00"
toc: true
thumbnail: Jakarta_ee_logo.png
usePageBundles: true
summary: |-
  ## From Java EE to Jakarta EE

  In **2017**, **Oracle** **donated the Java EE specification** (formerly known as J2EE) to the **Eclipse** Foundation.
  Java EE brings together various APIs used by application servers and servlet containers as well as by frameworks such as Quarkus or Spring:
  **Servlet**, JSP, JSF, JPA, JTA, JAX-WS, JAX-RS, JAXB, WebSocket, Bean Validation, CDI, EL... <br>

  Under the aegis of Eclipse, Java EE was renamed Jakarta EE. The foundation took over the Java code base and the TCKs.
  **2019** saw the release of **Jakarta EE 8**, fully compatible with Java EE 8.
  The only notable change for devs: **the groupId of the Maven artifacts was renamed from javax to jakarta**.
  The patch version number was incremented. For example, the `jakarta.faces:jakarta.faces-api:2.3.1` artifact is identical
  to `javax.faces:javax.faces-api:2.3`.
  This change of Maven GAV is not as trivial as it looks: through the transitive dependency mechanism, our build tool may end up
  putting the same artifact on the classpath twice, under different groupIds. Maven exclusions let you put things right.

  In December 2020, the Java community was shaken by the release of **Jakarta EE 9**. 20 years of backward compatibility came tumbling down.
  Oracle wanted to keep the **Java trademark**. The `javax.*` packages of the Java EE specification were renamed to `jakarta.*`.
  Some sub-packages were also renamed.

  For example, the `Marshaller` class of the JAXB API moves from `javax.xml.bind.Marshaller` to `jakarta.xml.bind.Marshaller`.
tags:
  - javaee
  - spring-boot
  - tomcat
title: Jakarta EE 9 compatibility of legacy frameworks
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2024/08/jakarta-ee-9-compatibility-of-legacy-frameworks/

---
_Article published in August 2024 and updated in December 2026._

## From Java EE to Jakarta EE

In **2017**, **Oracle** **donated the Java EE specification** (formerly known as J2EE) to the **Eclipse** Foundation.
Java EE brings together various APIs used by application servers and servlet containers as well as by frameworks
such as Quarkus or Spring: **Servlet**, JSP, JSF, JPA, JTA, JAX-WS, JAX-RS, JAXB, WebSocket, Bean Validation, CDI, EL...

![Jakarta EE 9 compatibility of legacy frameworks:left](Jakarta_ee_logo.png)

Under the aegis of Eclipse, Java EE was renamed Jakarta EE. The foundation took over the Java code base and the TCKs.
**2019** saw the release of **Jakarta EE 8**, fully compatible with Java EE 8.
The only notable change for devs: **the groupId of the Maven artifacts was renamed from javax to jakarta**.
The patch version number was incremented. For example, the `jakarta.faces:jakarta.faces-api:2.3.1` artifact is identical
to `javax.faces:javax.faces-api:2.3`. This change of Maven GAV is not as trivial as it looks: through the transitive dependency mechanism,
our build tool may end up putting the same artifact on the classpath twice, under different groupIds.
Maven exclusions let you put things right.

In December 2020, the Java community was shaken by the release of **Jakarta EE 9**. 20 years of backward compatibility came tumbling down.
Oracle wanted to keep the **Java trademark**. The `javax.*` packages of the Java EE specification were renamed to `jakarta.*`.
Some sub-packages were also renamed. For example, the `Marshaller` class of the JAXB API moves
from `javax.xml.bind.Marshaller` to `jakarta.xml.bind.Marshaller`.

The major version number was incremented on this occasion.
The Jakarta EE 8 Maven coordinates of the JSF API, `jakarta.faces:jakarta.faces-api:2.3.1`,
become `jakarta.faces:jakarta.faces-api:3.0.0` in Jakarta EE 9.

Note that the **javax packages of the JDK**, which are therefore not part of Java EE, are **not renamed**.
Examples include `javax.sql`, `javax.swing`, `javax.transaction.xa` and `javax.naming`.

The impact of this Java package change could hardly be greater:

1. **Java code that has not been migrated does not work with a newer container/runtime**
1. **An old container/runtime does not work with recent, migrated Java code**

This change affected the whole Java ecosystem: open source projects, proprietary / business code, IDEs, build tools...

Four years later, the vast majority of active open source projects offer a jakarta-compatible version of their artifacts.
The most widely used frameworks, such as Quarkus or Spring, were eagerly awaited by their communities and delivered relatively quickly.
For example, [Spring Framework 6.0](https://spring.io/blog/2022/11/16/spring-framework-6-0-goes-ga)
and [Spring Boot 3.0](https://spring.io/blog/2022/11/24/spring-boot-3-0-goes-ga) were both released in November 2022.
To migrate to Jakarta EE 9 and the `jakarta` package, a project that itself relies on other third-party libraries has to wait
for its dependencies to be migrated. This created a certain inertia in the Java ecosystem.
For example, the Apache CXF framework, which provides Spring support, had to wait for the release of Spring Framework 6
before releasing [CXF 4](https://cxf.apache.org/docs/40-migration-guide.html) in turn, in December 2022.

## Migrating legacy applications

Let's take the example of an information system made up of dozens of Java applications that, for security and obsolescence reasons,
have to migrate to Tomcat 10.

The most modern applications, based on **Spring Boot**, **Quarkus** or **Micronaut**, generally rely on recent and active tech stacks.
Migrating from Spring Boot 2.7 to Spring Boot 3 poses no major difficulty.
Armed with the [Spring Boot 3 migration guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide) and
tools such as the [OpenRewrite recipe Migrate to Spring Boot 3.0](https://docs.openrewrite.org/recipes/java/spring/boot3/upgradespringboot_3_0),
the [Spring Boot Migrator](https://github.com/spring-projects-experimental/spring-boot-migrator) (SBM) project or
[IntelliJ IDEA's migration tool](https://www.jetbrains.com/guide/java/tutorials/migrating-javax-jakarta/use-migration-tool/),
developers get help with their work and find the resources they need on the Net.

Conversely, some of the oldest Java applications in the information system, which can be up to 25 years old, may still rely on
unmaintained frameworks and libraries, abandoned by their creators years ago. Whenever possible, identifying an alternative and migrating to it
is recommended. For example, the [Dozer](https://github.com/DozerMapper/dozer) project team encourages users to migrate to MapStruct or ModelMapper
and even suggests an IntelliJ plugin to make the job easier.


What about frameworks with a more structural role? I am thinking in particular of old frontend frameworks
on which hundreds of screens of business applications are built.

For example, **Struts 1** is not compatible with Jakarta EE 9 and the new `jakarta.*` packages.
It relies on the `javax.servlet.http.HttpServlet` API from the `javax.servlet` package.
The Tomcat 10 web container, for its part, works with the `jakarta.servlet.http.HttpServlet` class.
The same goes for **RichFaces**, abandoned by JBoss in 2016.

Migrating the screens of an application from Struts 1 to Struts 7 (released in December 2024, Struts 6 still being on `javax`), React or Angular
is an option. It will cost significantly more. And take longer.
Automation will have its limits. Another solution: use [Struts 1 Reloaded](https://github.com/weblegacy/struts1),
whose version 1.5.0, available as a release candidate, is compatible with Jakarta EE 9.
It is maintained by a single developer, and its code base has diverged from the original. There could be regressions.

Without a substantial budget, are these applications doomed to stay on Spring Boot 2 for all eternity?
No: the rest of this article explains how to automate the jakarta compatibility of old frameworks and old libraries.

## Technical solution

The developers of the Tomcat container addressed this issue when Tomcat 10 was released. Tomcat 10 can indeed convert
an existing web application from Java EE 8 to Jakarta EE 9 at deployment time,
using the [**Apache Tomcat migration tool for Jakarta EE**](https://github.com/apache/tomcat-jakartaee-migration).
Conveniently, this tool can be used outside Tomcat, as an **executable jar** or an Ant task.
Contrary to what its name might suggest, it is not tied to the Tomcat container and could be used to target recent versions of Jetty and WildFly.

The `tomcat-jakartaee-migration` project makes all the changes needed to migrate an application from Java EE 8
to Jakarta EE 9 by **renaming each** Java EE 8 **package** to its Jakarta EE 9 replacement.
This includes package references in classes, String constants, configuration files, JSPs, TLDs...
Not all `javax.*` packages are part of Java EE. Only those defined by Java EE are moved to the `jakarta.*` namespace.
It is not necessary to migrate references to XML schemas. The schemas do not directly reference javax packages, and
Jakarta EE 9 will continue to support the use of schemas from Java EE 8 and earlier.

Among others, this tool offers [2 profiles](https://github.com/apache/tomcat-jakartaee-migration/blob/main/src/main/java/org/apache/tomcat/jakartaee/EESpecProfiles.java):
the partial **TOMCAT** profile, targeting web containers such as Tomcat and Jetty, and the **EE profile**, targeting all Java EE 8 dependencies.


The tool can walk through different types of archives: jar, zip, war...
Through its converters ([TextConverter](https://github.com/apache/tomcat-jakartaee-migration/blob/1.0.8/src/main/java/org/apache/tomcat/jakartaee/TextConverter.java),
[ClassConverter](https://github.com/apache/tomcat-jakartaee-migration/blob/1.0.8/src/main/java/org/apache/tomcat/jakartaee/ClassConverter.java),
[ManifestConverter](https://github.com/apache/tomcat-jakartaee-migration/blob/1.0.8/src/main/java/org/apache/tomcat/jakartaee/ManifestConverter.java)),
it can also handle several file formats: compiled classes contained in JARs as well as Java source code, XML, JSON and properties files,
JSP pages (jsp, jspf, jspx), JSP tags (tag, tld, tagx)...

The **tomcat-jakartaee-migration tool** can therefore **work** on **third-party library JARs** as well as on
**business source code that you want to migrate to Jakarta EE 9**, a first step toward Jakarta EE 10.

## User guide

Making third-party libraries compatible with Jakarta EE 9 and then using them in business code takes 2 steps:

### Step 1: migrate the third-party libraries

1\. Get the binary from the [https://tomcat.apache.org/download-migration.cgi](https://tomcat.apache.org/download-migration.cgi) page

2\. Run the following command line (example with `jsf-api-1.2_14.jar`):

```batch
set MIGRATION_TOOL=C:\dev\jakartaee-migration\lib\jakartaee-migration-1.0.8.jar
set M2_REPO=C:\dev\maven\repository
java -jar %MIGRATION_TOOL% -profile=EE %M2_REPO%\javax\faces\jsf-api\1.2_14\jsf-api-1.2_14.jar %M2_REPO%\javax\faces\jsf-api\1.2_14-jakarta\jsf-api-1.2_14-jakarta.jar
```

The generated `jsf-api-1.2_14-jakarta.jar` JAR file is now compatible with Jakarta EE 9.  
Excerpt from the `FacesServlet` class:

| **jsf-api-1.2\_14.jar compatible with Java EE 8** | **jsf-api-1.2\_14-jakarta.jar migrated to Jakarta EE 9** |
|---|---|
| `package javax.faces.webapp;`<br><br>`import javax.faces.FacesException;`<br>`import javax.faces.FactoryFinder;`<br>`import javax.faces.context.FacesContext;`<br>`import javax.faces.context.FacesContextFactory;`<br>`import javax.faces.lifecycle.Lifecycle;`<br>`import javax.faces.lifecycle.LifecycleFactory;`<br>`import javax.servlet.Servlet;`<br>`import javax.servlet.ServletConfig;`<br>`import javax.servlet.ServletException;`<br>`import javax.servlet.ServletRequest;`<br>`import javax.servlet.ServletResponse;`<br>`import javax.servlet.UnavailableException;`<br>`import javax.servlet.http.HttpServletRequest;`<br>`import javax.servlet.http.HttpServletResponse;`<br><br>`import java.io.IOException;`<br>`import java.util.ResourceBundle;`<br>`import java.util.logging.Level;`<br>`import java.util.logging.Logger;`<br><br>`public final class FacesServlet implements Servlet {` | `package jakarta.faces.webapp;`<br><br>`import jakarta.faces.FacesException;`<br>`import jakarta.faces.FactoryFinder;`<br>`import jakarta.faces.context.FacesContext;`<br>`import jakarta.faces.context.FacesContextFactory;`<br>`import jakarta.faces.lifecycle.Lifecycle;`<br>`import jakarta.faces.lifecycle.LifecycleFactory;`<br>`import jakarta.servlet.Servlet;`<br>`import jakarta.servlet.ServletConfig;`<br>`import jakarta.servlet.ServletException;`<br>`import jakarta.servlet.ServletRequest;`<br>`import jakarta.servlet.ServletResponse;`<br>`import jakarta.servlet.UnavailableException;`<br>`import jakarta.servlet.http.HttpServletRequest;`<br>`import jakarta.servlet.http.HttpServletResponse;`<br><br>`import java.io.IOException;`<br>`import java.util.ResourceBundle;`<br>`import java.util.logging.Level;`<br>`import java.util.logging.Logger;`<br><br>`public final class FacesServlet implements Servlet {` |

3\. Repeat the operation for the source code JAR.  
Example with jsf-api-1.2\_14-sources.jar:

```batch
java -jar %MIGRATION_TOOL% -profile=EE %M2_REPO%\javax\faces\jsf-api\1.2_14\jsf-api-1.2_14-sources.jar %M2_REPO%\javax\faces\jsf-api\1.2_14-jakarta\jsf-api-1.2_14-jakarta-sources.jar
```

4\. Upload the JAR and its sources to the enterprise binary repository (e.g. [Artifactory](https://jfrog.com/fr/artifactory/)
or [Sonatype Nexus](https://www.sonatype.com/products/sonatype-nexus-oss-download)).
Prefer adding the -jakarta suffix to the Maven version number over using a Maven classifier.

This migration step can be **fully automated** by a **Jenkins** or **GitLab** CI pipeline.

### Step 2: use the migrated third-party libraries

1\. As a prerequisite, the migration of the application's source code to Jakarta EE 9 (or higher) must have started.

2\. Once the various libraries and frameworks have been migrated and uploaded to the enterprise repository,
they can be referenced in the application's `pom.xml` files.

3\. The business code using the classes of these libraries whose package has changed must then be adapted,
in the imports of the Java source code but also in the XML files.
Example of a `web.xml` referencing `jakarta.faces.webapp.FacesServlet`:

```xml
<servlet>
    <servlet-name>Faces Servlet</servlet-name>
    <servlet-class>jakarta.faces.webapp.FacesServlet</servlet-class>
    <load-on-startup>1</load-on-startup>
</servlet>
```

To do so, we have 4 options:

- Manual changes using search / replace
- Apply the OpenRewrite recipe [javaxmigrationtojakarta](https://docs.openrewrite.org/recipes/java/migrate/jakarta/javaxmigrationtojakarta)
  (does not handle the `web.xml`)
- Use [IntelliJ IDEA's migration tool](https://www.jetbrains.com/guide/java/tutorials/migrating-javax-jakarta/use-migration-tool/)
- Use the **tomcat-jakartaee-migration** tool once again

```batch
java -jar %MIGRATION_TOOL% -logLevel=FINEST -profile=EE C:\dev\project\my-webapp C:\dev\project\my-webapp-jakarta
```

This last option is the preferred one. My colleague [Marco](https://github.com/marcosemiao) helped make it easier to exclude the .git subdirectory
and use the source directory as the target: version 1.0.9 of the tool includes part of [PR #60](https://github.com/apache/tomcat-jakartaee-migration/pull/60)
(the `matchExcludesAgainstPathName` option now applies to files) and version 1.0.10, building on [PR #78](https://github.com/apache/tomcat-jakartaee-migration/pull/78),
no longer rewrites unconverted files during an in-place migration.

4\. Check that everything compiles

```bash
mvn clean install
```

## Conclusion

This solution has several advantages:

- **Simplicity**
- Unbeatable **cost**
- Reuse of an **open source tool maintained by the Tomcat team** and massively battle-tested
- Can be **automated**

Its main drawback is that **the application keeps using an unmaintained library**.
In the medium term, finding the funding to rewrite the application or migrate it to a target technology is therefore still recommended.

Finally, there are other tools besides Apache's, for example [Eclipse Transformer](https://github.com/eclipse/transformer).
Compare them before you take the plunge.

**Resources**:

- [Apache Tomcat migration tool for Jakarta EE](https://github.com/apache/tomcat-jakartaee-migration) (GitHub)
- [Transition from Java EE to Jakarta EE](https://web.archive.org/web/20200918085151/https://blogs.oracle.com/javamagazine/transition-from-java-ee-to-jakarta-ee) (Oracle Java Magazine)
- [Javax to Jakarta Namespace Ecosystem Progress](https://jakarta.ee/blogs/javax-jakartaee-namespace-ecosystem-progress/) (Jakarta EE)
- [Using IntelliJ IDEA's migration tool](https://www.jetbrains.com/guide/java/tutorials/migrating-javax-jakarta/use-migration-tool/) (JetBrains)
- [Eclipse Transformer](https://github.com/eclipse/transformer) (GitHub)
- [Javax to Jakarta Tales From the Crypt](https://communityovercode.apache.org/slides/na-2023/javax-to-jakarta-tales-from-the-crypt-v2-shawn-mckinney.pdf) (Shawn McKinney)
