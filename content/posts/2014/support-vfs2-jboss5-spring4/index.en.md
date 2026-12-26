---
author: Antoine Rey
categories:
  - spring
date: "2014-04-01T04:50:09+00:00"
toc: true
thumbnail: logo-spring-framework.png
usePageBundles: true
summary: |-
  This post solves a problem encountered when **upgrading the Spring framework** from version 3.2 to **version** **4.0**.
  Deploying an application on **JBoss 5.1 EAP** failed as soon as the Spring context was initialized.
  More precisely, an exception was thrown when Spring scanned the classpath looking for Spring beans annotated with
  the @Repository, @Service, @Controller ... annotations.<br>As the full stack trace below shows, the exception
  **java.lang.ClassNotFoundException: org.jboss.vfs.VFS** is wrapped in the exception
  **java.lang.IllegalStateException: Could not detect JBoss VFS infrastructure**

  I had not initially come across this problem while developing in Eclipse with the JBoss Tools plugin for WTP:
  Spring has no trouble finding the beans of an exploded WAR or EAR.
  This error showed up when manually deploying the EAR to the JBoss deploy directory and then starting the server with the run.bat command.<br>
tags:
  - bug
  - jboss
  - spring-framework
title: JBoss 5 VFS 2 support in Spring 4
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/04/jboss-5-vfs-2-support-in-spring-4/

---
![logo-spring-framework:right](logo-spring-framework.png)
This post solves a problem encountered when **upgrading the Spring framework** from version 3.2 to **version** **4.0**.
Deploying an application on **JBoss 5.1 EAP** failed as soon as the Spring context was initialized.
More precisely, an exception was thrown when Spring scanned the classpath looking for Spring beans annotated with
the @Repository, @Service, @Controller ... annotations.  
As the full stack trace below shows, the exception **java.lang.ClassNotFoundException: org.jboss.vfs.VFS** is wrapped in the exception
**java.lang.IllegalStateException: Could not detect JBoss VFS infrastructure**

I had not initially come across this problem while developing in Eclipse with the JBoss Tools plugin for WTP:
Spring has no trouble finding the beans of an exploded WAR or EAR.
This error showed up when manually deploying the EAR to the JBoss deploy directory and then starting the server with the run.bat command.

```java
14:01:54,811 INFO  [STDOUT] 14:01:54.811 | ERROR | Context initialization failed
	| org.springframework.web.context.ContextLoader.initWebApplicationContext(ContextLoader.java:336)
java.lang.ExceptionInInitializerError: null
        at org.springframework.core.io.support.PathMatchingResourcePatternResolver$VfsResourceMatchingDelegate.findMatchingResources(PathMatchingResourcePatternResolver.java:652) ~[spring-core-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.core.io.support.PathMatchingResourcePatternResolver.findPathMatchingResources(PathMatchingResourcePatternResolver.java:347) ~[spring-core-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.core.io.support.PathMatchingResourcePatternResolver.getResources(PathMatchingResourcePatternResolver.java:269) ~[spring-core-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.support.AbstractApplicationContext.getResources(AbstractApplicationContext.java:1170) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ClassPathScanningCandidateComponentProvider.findCandidateComponents(ClassPathScanningCandidateComponentProvider.java:268) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ClassPathBeanDefinitionScanner.doScan(ClassPathBeanDefinitionScanner.java:242) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ComponentScanAnnotationParser.parse(ComponentScanAnnotationParser.java:134) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ConfigurationClassParser.doProcessConfigurationClass(ConfigurationClassParser.java:236) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ConfigurationClassParser.processConfigurationClass(ConfigurationClassParser.java:205) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ConfigurationClassParser.processImports(ConfigurationClassParser.java:426) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ConfigurationClassParser.doProcessConfigurationClass(ConfigurationClassParser.java:248) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ConfigurationClassParser.processConfigurationClass(ConfigurationClassParser.java:205) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ConfigurationClassParser.parse(ConfigurationClassParser.java:182) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ConfigurationClassParser.parse(ConfigurationClassParser.java:152) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ConfigurationClassPostProcessor.processConfigBeanDefinitions(ConfigurationClassPostProcessor.java:299) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.annotation.ConfigurationClassPostProcessor.postProcessBeanDefinitionRegistry(ConfigurationClassPostProcessor.java:243) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.support.PostProcessorRegistrationDelegate.invokeBeanDefinitionRegistryPostProcessors(PostProcessorRegistrationDelegate.java:254) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.support.PostProcessorRegistrationDelegate.invokeBeanFactoryPostProcessors(PostProcessorRegistrationDelegate.java:94) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.support.AbstractApplicationContext.invokeBeanFactoryPostProcessors(AbstractApplicationContext.java:609) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:464) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.web.context.ContextLoader.configureAndRefreshWebApplicationContext(ContextLoader.java:403) ~[spring-web-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.web.context.ContextLoader.initWebApplicationContext(ContextLoader.java:306) ~[spring-web-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.web.context.ContextLoaderListener.contextInitialized(ContextLoaderListener.java:106) [spring-web-4.0.2.RELEASE.jar:4.0.2.RELEASE]
				... X common frames omitted
        at java.lang.Thread.run(Thread.java:662) [na:1.6.0_26]
Caused by: java.lang.IllegalStateException: Could not detect JBoss VFS infrastructure
        at org.springframework.core.io.VfsUtils.<clinit>(VfsUtils.java:92) ~[spring-core-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        ... 93 common frames omitted
Caused by: java.lang.ClassNotFoundException: org.jboss.vfs.VFS from BaseClassLoader@1269ac3{vfszip:/C:/dev/servers/jboss-eap-5.1/server/default/deploy/myapp-ear-1.0.0-SNAPSHOT.ear/}
        at org.jboss.classloader.spi.base.BaseClassLoader.loadClass(BaseClassLoader.java:477) ~[jboss-classloader.jar:2.0.9.GA]
        at java.lang.ClassLoader.loadClass(ClassLoader.java:247) ~[na:1.6.0_26]
        at org.springframework.core.io.VfsUtils.<clinit>(VfsUtils.java:69) ~[spring-core-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        ... 93 common frames omitted
14:01:55,014 ERROR [StandardContext] Error listenerStart
```

## Diagnosis

The JBoss AS 5 community versions and the JBoss 5 EAP commercial versions both rely on version 2 of the
[Virtual File System](http://java.dzone.com/news/jboss-virtual-file-system).
However, as evidenced by [Juergen Hoeller's commit](https://github.com/spring-projects/spring-framework/commit/ca194261a42a0a4f0c8bdc36f447e1029a7d2e3e)
on GitHub, **VFS 2 support was deliberately removed from Spring 4**.

As I expected, I am not the only developer to regret this decision.
The [Spring forum](http://forum.spring.io/forum/spring-projects/container/744173-spring-4-doesn-t-support-vfs2) gives an idea of this.
What's more, the Spring documentation is not quite up to date on this subject.
I submitted the [pull request](https://github.com/spring-projects/spring-framework/pull/502) concerning the JavaDoc of the `VfsResource` class.

## Re-enabling VFS2

Restoring VFS 2 support in Spring 4 was not very complicated. I simply duplicated the code of the
**[VfsUtils](https://fisheye.springsource.org/browse/~br=3.2.x/spring-framework/spring-core/src/main/java/org/springframework/core/io/VfsUtils.java?hb=true) class from Spring 3.2**
into the
**[Vfs2Utils](https://github.com/arey/spring4-vfs2-support/blob/master/src/main/java/com/javaetmoi/core/spring/vfs/Vfs2Utils.java)** class.
It was then necessary to
[implement the `ResourcePatternResolver` interface](http://docs.spring.io/spring/docs/3.2.8.RELEASE/javadoc-api/org/springframework/core/io/support/ResourcePatternResolver.html)
and to wire this implementation into the classes responsible for loading the Spring application context
(which inherit from the `AbstractApplicationContext` class).

For those who might be interested, I have published these few classes in the
**[spring4-vfs2-support](https://github.com/arey/spring4-vfs2-support/)** project on GitHub. The 2 classes
_[JBoss5XmlWebApplicationContext](https://github.com/arey/spring4-vfs2-support/blob/master/src/main/java/com/javaetmoi/core/spring/JBoss5XmlWebApplicationContext.java)_
and
_[JBoss5AnnotationConfigWebApplicationContext](https://github.com/arey/spring4-vfs2-support/blob/master/src/main/java/com/javaetmoi/core/spring/JBoss5AnnotationConfigWebApplicationContext.java)_
are its entry points.

## Usage

To use Spring 4 with JBoss 5, you can copy/paste the code from the [spring4-vfs2-support](https://github.com/arey/spring4-vfs2-support/) repo
or pull in the following Maven dependency:

```xhtml
<dependency>
  <groupId>com.javaetmoi.core</groupId>
  <artifactId>javaetmoi-spring4-vfs2-support</artifactId>
  <version>1.1.0</version>
</dependency>
```

The javaetmoi-spring4-vfs2-support artifact is published on a Maven repository hosted by CloudBees.
This repo must be referenced in your corporate Maven proxy (e.g. Nexus) or declared in your pom.xml in the `<repositories>` tag:

```xhtml
<repository>
  <id>javaetmoi-maven-release</id>
  <releases>
    <enabled>true</enabled>
  </releases>
  <name>Java et Moi Maven RELEASE Repository</name>
  <url>http://repository-javaetmoi.forge.cloudbees.com/release/</url>
</repository>
```

Once the Maven configuration is complete, all that remains is to tell Spring which class it must use to load its configuration.
Example configuration of the `ContextLoaderListener` listener in the `web.xml`:

```xhtml
<context-param>
  <param-name>contextClass</param-name>
  <param-value>com.javaetmoi.core.spring.JBoss5XmlWebApplicationContext</param-value>
</context-param>
<listener>
    <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
</listener>
```

## Conclusion

With the exception of those based on the Servlet 3.0 specification, you can welcome
all [the new features of Spring 4](https://spring.io/blog/2013/12/12/announcing-spring-framework-4-0-ga-release).

**Postscript (December 2026)**: the CloudBees Maven repository no longer exists.
Version 1.4.1 of `javaetmoi-spring4-vfs2-support` is available on
[Maven Central](https://repo1.maven.org/maven2/com/javaetmoi/core/javaetmoi-spring4-vfs2-support/), with no additional repository to declare.
