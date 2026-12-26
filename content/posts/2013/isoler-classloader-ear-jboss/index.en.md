---
author: Antoine Rey
categories:
  - experience-report
date: "2013-01-05T09:41:40+00:00"
toc: true
thumbnail: /logo/logo-jboss.svg
usePageBundles: true
summary: |-
  When **migrating** an application from one **application server** to another, it is common to run into **library conflicts**.
  This is the case, for example, when an application initially deployed on a Websphere Application Server 6.1
  has to migrate to **JBoss 5.1 EAP** (the commercial version of JBoss AS).
  As a reminder, WAS 6.1 implements J2EE 1.4 and therefore runs on Java 5. As for JBoss 5.1 EAP, it implements the Java EE 5 standard,
  therefore ships with many implementations of standards such as JPA 1, JSF 1.2 and JAX-WS 2, and runs on Java 6.

  ![@Copyright JBoss - Class loaded first from the EAR](/2013/01/isoler-classloader-ear-jboss/JBoss-ClassLoading-Scoped-Java2ParentDelegationOff-300x202.png)
tags:
  - classloader
  - hibernate
  - javaee
  - jboss
  - jpa
  - maven
  - was
title: Isolating the classloader of your EAR in JBoss
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/01/isolating-the-classloader-of-your-ear-in-jboss/

---
![JBoss logo:right](/logo/logo-jboss.svg)When **migrating** an application from one **application server** to another, it is common to run into **library conflicts**.
This is the case, for example, when an application initially deployed on a Websphere Application Server 6.1
has to migrate to **JBoss 5.1 EAP** (the commercial version of JBoss AS).
As a reminder, WAS 6.1 implements J2EE 1.4 and therefore runs on Java 5. As for JBoss 5.1 EAP, it implements the Java EE 5 standard,
therefore ships with many implementations of standards such as JPA 1, JSF 1.2 and JAX-WS 2, and runs on Java 6.<!--more-->

As an illustration, let's take an application relying on Hibernate 3.6 for its persistence layer and JAXB 2.2 for marshalling when calling web services.
These 2 libraries are embedded in the lib directory of its EAR and do not cause any particular problem for WAS 6.1.
On JBoss 5.1 EAP, however, it is a whole different story. Indeed, its JPA implementation relies on version 3.3 of Hibernate.
What is more, JAXB 2.1 has been integrated into Java 6.
If you try to deploy such an application on a JBoss installed with the default configuration, chances are you will run into one of the following exceptions:
`ClassCastException`, `NoSuchMethodException`, `IllegalAccessError`, `VerifyError`.
From what I understood by going through the documentation, but also deduced from my tests, various mechanisms explain these behaviors:

1. By default, when loading a class, the EAR's classloader starts by asking its parent classloader (in this case JBoss's) to find the class.
   So, for example, it is the Session class of Hibernate 3.3 that will be loaded, and not the one from version 3.6 as expected.
   This is the standard behavior of a classloader. And it is what is commonly called "j2se classloading compliance".
   On WAS, this loading strategy can be changed by setting the classloader to `PARENT_LAST`.
1. Classes loaded by other applications deployed on the same JBoss instance can be shared by your application.
   For example, the JBoss admin console `admin-console.war` embeds its own version of Richfaces and Seam and can, in spite of itself, let you benefit from them.

## _Solutions considered_

To carry out the migration successfully, several options were considered:

| No. | Solutions | Drawbacks | Advantages |
|----|-----------|---------------|-----------|
| 1 | Downgrade the framework versions to use those embedded in JBoss 5.1 | Significant refactoring work to make up for the missing features.<br/>Existing bugs brought back. | Compliance with the Java EE 5 standard.<br/>Maximum vendor support. |
| 2 | Customize the JBoss installation directory (e.g. remove EJB 3 and JPA support) | Sharing the installation directory is no longer possible.<br/>Control over production required. | A JBoss that starts faster.<br/>No impact on the code. |
| 3 | Isolate the deployment of the application | Read the JBoss documentation.<br/>Possible increase in PermGen. | Zero risk.<br/>Simple configuration.<br/>Configuration embedded in the EAR. |

## Configuring the application's classloader

[![@Copyright JBoss - Class loaded first from the EAR:right](JBoss-ClassLoading-Scoped-Java2ParentDelegationOff-300x202.png)](JBoss-ClassLoading-Scoped-Java2ParentDelegationOff.png)

To implement solution no. 3, which consists of "scoping" the application, JBoss class loading has to be configured.
A detailed description of how it works is available on the [JBossClassLoadingUseCases](https://community.jboss.org/wiki/JBossClassLoadingUseCases) page
of the JBoss wiki.
In our case, the required classloader configuration is **deployment scoped** with `Java2ParentDelegation` **disabled**.
This configuration is represented by the figure opposite.

This configuration has the following 2 advantages:

1. The JARs embedded in the EAR take precedence over those provided by JBoss 5.1 and the JRE.
1. Each application deployed on the same server has its own UnifiedLoaderRepository (ULR). Class loading is isolated and does not interfere.
   The classes are also isolated from the class loading of third-party applications (e.g. jmx-console and admin-console).

The configuration of the `jboss-app.xml` file, to be placed in the META-INF directory of the EAR, is described on
the [ClassLoadingConfiguration](https://community.jboss.org/wiki/ClassLoadingConfiguration) page of the JBoss wiki. Here is an example:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE jboss-app PUBLIC
"-//JBoss//DTD Java EE Application 5.0//EN"
"http://www.jboss.org/j2ee/dtd/jboss-app_5_0.dtd">
<jboss-app>
  <loader-repository>com.javaetmoi:archive=monapplication-ear
      <loader-repository-config>java2ParentDelegation=false</loader-repository-config>
  </loader-repository>
</jboss-app>
```

## Maven configuration

The `maven-ear-plugin` plugin can generate this `jboss-app.xml` file:

```xml
<!-- Generation of the classPath in the EAR's Manifest, classloader configuration -->
<!-- and centralized copy of the WARs' JARs into the lib directory -->
<plugin>
  <artifactId>maven-ear-plugin</artifactId>
  <configuration>
    <version>5</version>
    <defaultJavaBundleDir>lib/</defaultJavaBundleDir>
    <applicationXml>${project.build.directory}/application.xml</applicationXml>
    <archive>
      <manifest>
        <addClasspath>true</addClasspath>
      </manifest>
    </archive>
    <!-- Generates the jboss-app.xml file located in the META-INF subdirectory of the EAR -->
    <jboss>
      <version>5</version>
      <!-- Ensures that the application has its own UnifiedLoaderRepository (ULR) -->
      <!-- The deployment of the EAR is said to be "scoped" -->
      <loader-repository>com.javaetmoi:archive=${project.artifactId}</loader-repository>
      <!-- The Java2ParentDelegation flag is disabled so that classes are loaded
         first from the EAR's libs -->
      <loader-repository-config>java2ParentDelegation=false</loader-repository-config>
    </jboss>
  </configuration>
</plugin>
```

## Conclusion

Scoping the EAR deployed on JBoss leaves you free to choose the version of the frameworks you want, rather than having it imposed on you.
You will thus be able to use Hibernate as a JPA 2 implementation (in embedded mode with the support offered by Spring),
Hibernate Validator 4 as an implementation of JSR 303 Bean Validation, or even SLF4J 1.6 and Logback 1.0.9 to manage your logs.
For debugging purposes, any JMX client lets you browse the classes available in the UnifiedLoaderRepository.
Finally, for finer tuning of the classloader, and although I did not need to resort to it,
an [advanced configuration of jboss-classloading.xml](http://java.dzone.com/articles/jboss-microcontainer-classloading) is apparently possible.

References:

1. JBossClassLoadingUseCases: [https://community.jboss.org/wiki/JBossClassLoadingUseCases](https://community.jboss.org/wiki/JBossClassLoadingUseCases)
1. ClassLoadingConfiguration: [https://community.jboss.org/wiki/ClassLoadingConfiguration](https://community.jboss.org/wiki/ClassLoadingConfiguration)
1. A Look Inside JBoss Microcontainer's ClassLoading Layer: [http://java.dzone.com/articles/jboss-microcontainer-classloading](http://java.dzone.com/articles/jboss-microcontainer-classloading)
1. Demystifying the JBoss5 jboss-classloading.xml file: [http://phytodata.wordpress.com/2010/10/21/demystifying-the-jboss5-jboss-classloading-xml-file/](http://phytodata.wordpress.com/2010/10/21/demystifying-the-jboss5-jboss-classloading-xml-file/)
