---
author: Antoine Rey
categories:
  - orm
date: "2014-04-10T18:50:07+00:00"
toc: true
thumbnail: logo-hibernate.png
usePageBundles: true
summary: |-
  In my [previous post](http://javaetmoi.com/en/2014/04/jboss-5-vfs-2-support-in-spring-4/ "JBoss 5 VFS 2 support in Spring 4"),
  I explained how to reintroduce the VFS 2 support dropped in **Spring Framework 4.0**.
  The aim was to be able to deploy my application on the **JBoss 5.1 EAP** application server.<br>Besides this problem,
  which occurs during the detection of Spring beans in the classpath, upgrading from Spring 3.2 to Spring 4 revealed another problem
  related to the JBoss VFS format. This time, it is the **Hibernate 4.3** framework that fails to detect the JPA entities in the classpath.

  Certified Java EE 5 compliant, JBoss 5.1 EAP uses Hibernate 3.3 as its JPA 1 implementation.
  In my case, Hibernate 4.3 is used in standalone mode and is therefore embedded directly in the libraries of my EAR.
  The **JPA 2.1** configuration is handled by the JPA support offered by Spring, and more specifically by the
  _[LocalContainerEntityManagerFactoryBean](https://github.com/spring-projects/spring-framework/blob/v4.0.3.RELEASE/spring-orm/src/main/java/org/springframework/orm/jpa/LocalContainerEntityManagerFactoryBean.java)_ class.<br>
tags:
  - bug
  - hibernate
  - jpa
  - spring-framework
title: Using Hibernate 4.3 on JBoss 5 with Spring 4
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/04/using-hibernate-4-3-on-jboss-5-with-spring-4/

---
![logo-hibernate:right](logo-hibernate.png)
In my [previous post](/en/2014/04/jboss-5-vfs-2-support-in-spring-4/ "JBoss 5 VFS 2 support in Spring 4"),
I explained how to reintroduce the VFS 2 support dropped in **Spring Framework 4.0**.
The aim was to be able to deploy my application on the **JBoss 5.1 EAP** application server.  
Besides this problem, which occurs during the detection of Spring beans in the classpath, upgrading from Spring 3.2 to Spring 4 revealed another problem
related to the JBoss VFS format. This time, it is the **Hibernate 4.3** framework that fails to detect the JPA entities in the classpath.

Certified Java EE 5 compliant, JBoss 5.1 EAP uses Hibernate 3.3 as its JPA 1 implementation.
In my case, Hibernate 4.3 is used in standalone mode and is therefore embedded directly in the libraries of my EAR.
The **JPA 2.1** configuration is handled by the JPA support offered by Spring, and more specifically by the
[`LocalContainerEntityManagerFactoryBean`](https://github.com/spring-projects/spring-framework/blob/v4.0.3.RELEASE/spring-orm/src/main/java/org/springframework/orm/jpa/LocalContainerEntityManagerFactoryBean.java)
class.

## The problem

When the application starts, Hibernate relies on the
[`Scanner`](https://github.com/hibernate/hibernate-orm/blob/4.3.5.Final/hibernate-entitymanager/src/main/java/org/hibernate/jpa/boot/scan/spi/Scanner.java)
interface to detect the classes, packages and resources of a JPA Persistence Unit. The
[`StandardScanner`](https://github.com/hibernate/hibernate-orm/blob/4.3.5.Final/hibernate-entitymanager/src/main/java/org/hibernate/jpa/boot/scan/internal/StandardScanner.java)
implementation delegates the traversal of the WAR to the
[`StandardArchiveDescriptorFactory`](https://github.com/hibernate/hibernate-orm/blob/4.3.5.Final/hibernate-entitymanager/src/main/java/org/hibernate/jpa/boot/archive/internal/StandardArchiveDescriptorFactory.java)
class. On line 72 of the latter, the call to the `file.exists()` method fails on the path
"vfszip:/C:/jboss-eap-5.1/server/default/deploy/myapp-ear-1.0.0-SNAPSHOT.ear/myapp-war-1.0.0-SNAPSHOT.war/WEB-INF/classes/".
An `IllegalArgumentException` is thrown:

```java
21:51:24,472 INFO  [STDOUT] 21:51:24.472 |  INFO |  | Building JPA container EntityManagerFactory for persistence unit 'persistenceUnit'| org.springframework.orm.jpa.LocalContainerEntityManagerFactoryB ean.createNativeEntityManagerFactory(LocalContainerEntityManagerFactoryBean.java:332)
21:51:24,550 INFO  [STDOUT] 21:51:24.550 |  INFO |  | HHH000204: Processing PersistenceUnitInfo [ name: persistenceUnit ...]            | org.hibernate.jpa.internal.util.LogHelper.logPersistenceUnitInformation(LogHelper.java:46)
21:51:24,754 INFO  [STDOUT] 21:51:24.754 |  INFO |  | HHH000412: Hibernate Core {4.3.4.Final}                                           | org.hibernate.Version.logVersion(Version.java:54)
21:51:24,754 INFO  [STDOUT] 21:51:24.754 |  INFO |  | HHH000206: hibernate.properties not found                                         | org.hibernate.cfg.Environment.<clinit>(Environment.java:239)
21:51:24,769 INFO  [STDOUT] 21:51:24.754 |  INFO |  | HHH000021: Bytecode provider name : javassist                                     | org.hibernate.cfg.Environment.buildBytecodeProvider(Environment.java:346)
21:51:33,848 INFO  [STDOUT] 21:51:33.848 | ERROR |  | Context initialization failed                                                     | org.springframework.web.context.ContextLoader.initWebApplicationContext(ContextLoader.java:331)
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'entityManagerFactoryBean' defined in class com.javaetmoi.sample.config.InfrastructureConfig: Invocation of init method failed; nested exception is java.lang.IllegalArgumentException: File [/C:/jboss-eap-5.1/server/default/deploy/myapp-ear-1.0.0-SNAPSHOT.ear/myapp-war-1.0.0-SNAPSHOT.war/WEB-INF/classes/] referenced by given URL [vfszip:/C:/jboss-eap-5.1/server/default/deploy/myapp-ear-1.0.0-SNAPSHOT.ear/myapp-war-1.0.0-SNAPSHOT.war/WEB-INF/classes/] does not exist
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1553) ~[spring-beans-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.doCreateBean(AbstractAutowireCapableBeanFactory.java:539) ~[spring-beans-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.createBean(AbstractAutowireCapableBeanFactory.java:475) ~[spring-beans-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.beans.factory.support.AbstractBeanFactory$1.getObject(AbstractBeanFactory.java:304) ~[spring-beans-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.beans.factory.support.DefaultSingletonBeanRegistry.getSingleton(DefaultSingletonBeanRegistry.java:228) ~[spring-beans-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.beans.factory.support.AbstractBeanFactory.doGetBean(AbstractBeanFactory.java:300) ~[spring-beans-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.beans.factory.support.AbstractBeanFactory.getBean(AbstractBeanFactory.java:195) ~[spring-beans-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.support.AbstractApplicationContext.getBean(AbstractApplicationContext.java:973) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.support.AbstractApplicationContext.finishBeanFactoryInitialization(AbstractApplicationContext.java:750) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.context.support.AbstractApplicationContext.refresh(AbstractApplicationContext.java:482) ~[spring-context-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.web.context.ContextLoader.configureAndRefreshWebApplicationContext(ContextLoader.java:403) ~[spring-web-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.web.context.ContextLoader.initWebApplicationContext(ContextLoader.java:306) ~[spring-web-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.web.context.ContextLoaderListener.contextInitialized(ContextLoaderListener.java:106) [spring-web-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.apache.catalina.core.StandardContext.listenerStart(StandardContext.java:3910) [jbossweb.jar!/:na]
        at org.apache.catalina.core.StandardContext.start(StandardContext.java:4389) [jbossweb.jar!/:na]
        at org.jboss.web.tomcat.service.deployers.TomcatDeployment.performDeployInternal(TomcatDeployment.java:321) [jboss-web-service.jar!/:5.1.1 (build: SVNTag=JBPAPP_5_1_1 date=201105171607)]
        ...
        at org.jboss.Main$1.run(Main.java:556) [run.jar:5.1.1 (build: SVNTag=JBPAPP_5_1_1 date=201105171607)]
        at java.lang.Thread.run(Thread.java:662) [na:1.6.0_26]
Caused by: java.lang.IllegalArgumentException: File [/C:/jboss-eap-5.1/server/default/deploy/myapp-ear-1.0.0-SNAPSHOT.ear/myapp-war-1.0.0-SNAPSHOT.war/WEB-INF/classes/] referenced by given URL [vfszip:/C:/jboss-eap-5.1/server/default/deploy/myapp-ear-1.0.0-SNAPSHOT.ear/myapp-war-1.0.0-SNAPSHOT.war/WEB-INF/classes/] does not exist
        at org.hibernate.jpa.boot.archive.internal.StandardArchiveDescriptorFactory.buildArchiveDescriptor(StandardArchiveDescriptorFactory.java:73) ~[hibernate-entitymanager-4.3.4.Final.jar:4.3.4.Final]
        at org.hibernate.jpa.boot.archive.internal.StandardArchiveDescriptorFactory.buildArchiveDescriptor(StandardArchiveDescriptorFactory.java:48) ~[hibernate-entitymanager-4.3.4.Final.jar:4.3.4.Final]
        at org.hibernate.jpa.boot.scan.spi.AbstractScannerImpl.buildArchiveDescriptor(AbstractScannerImpl.java:95) ~[hibernate-entitymanager-4.3.4.Final.jar:4.3.4.Final]
        at org.hibernate.jpa.boot.scan.spi.AbstractScannerImpl.scan(AbstractScannerImpl.java:70) ~[hibernate-entitymanager-4.3.4.Final.jar:4.3.4.Final]
        at org.hibernate.jpa.boot.internal.EntityManagerFactoryBuilderImpl.scan(EntityManagerFactoryBuilderImpl.java:723) ~[hibernate-entitymanager-4.3.4.Final.jar:4.3.4.Final]
        at org.hibernate.jpa.boot.internal.EntityManagerFactoryBuilderImpl.<init>(EntityManagerFactoryBuilderImpl.java:219) ~[hibernate-entitymanager-4.3.4.Finl.jar:4.3.4.Final]
        at org.hibernate.jpa.boot.internal.EntityManagerFactoryBuilderImpl.<init>(EntityManagerFactoryBuilderImpl.java:186) ~[hibernate-entitymanager-4.3.4.Final.jar:4.3.4.Final]
        at org.hibernate.jpa.boot.spi.Bootstrap.getEntityManagerFactoryBuilder(Bootstrap.java:45) ~[hibernate-entitymanager-4.3.4.Final.jar:4.3.4.Final]
        at org.hibernate.jpa.boot.spi.Bootstrap.getEntityManagerFactoryBuilder(Bootstrap.java:57) ~[hibernate-entitymanager-4.3.4.Final.jar:4.3.4.Final]
        at org.hibernate.jpa.HibernatePersistenceProvider.createContainerEntityManagerFactory(HibernatePersistenceProvider.java:150) ~[hibernate-entitymanager-4.3.4.Final.jar:4.3.4.Final]
        at org.springframework.orm.jpa.LocalContainerEntityManagerFactoryBean.createNativeEntityManagerFactory(LocalContainerEntityManagerFactoryBean.java:336)~[spring-orm-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.orm.jpa.AbstractEntityManagerFactoryBean.afterPropertiesSet(AbstractEntityManagerFactoryBean.java:318) ~[spring-orm-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.invokeInitMethods(AbstractAutowireCapableBeanFactory.java:1612) ~[spring-beans-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        at org.springframework.beans.factory.support.AbstractAutowireCapableBeanFactory.initializeBean(AbstractAutowireCapableBeanFactory.java:1549) ~[spring-beans-4.0.2.RELEASE.jar:4.0.2.RELEASE]
        ... 82 common frames omitted
```

## Solution

As mentioned in the introduction, our application uses the
[`LocalContainerEntityManagerFactoryBean`](https://github.com/spring-projects/spring-framework/blob/v4.0.3.RELEASE/spring-orm/src/main/java/org/springframework/orm/jpa/LocalContainerEntityManagerFactoryBean.java)
factory bean to create the JPA [`EntityManagerFactory`](http://docs.oracle.com/javaee/6/api/javax/persistence/EntityManagerFactory.html).
When configuring this bean, the `setPackagesToScan` method tells Spring which Java package it must scan at application startup to detect the JPA entities.
Spring then uses the same auto-detection mechanism as for Spring beans and scans all the JARs in the classpath.  
In the example below, the `com.javaetmoi.persistencedemo.model` package and all its subpackages are scanned:

```java
@Bean
public LocalContainerEntityManagerFactoryBean entityManagerFactoryBean() {
    LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
    em.setDataSource(dataSource());
    em.setPackagesToScan("com.javaetmoi.persistencedemo.model");

    em.setJpaVendorAdapter(new HibernateJpaVendorAdapter());
    em.setJpaProperties(additionalProperties());

    return em;
}
```

With the JPA support provided by Spring, the `persistence.xml` file no longer has any reason to exist.
And as you will have gathered, the Hibernate scan is redundant with Spring's. It can therefore be disabled.

The **[`NopScanner`](https://gist.github.com/arey/10308277)** class, available as a Gist, bypasses the Hibernate scan:

```java
/**
 * No-operation Hibernate Scanner.
 * 
 * <p>
 * Do not scan for any classes, packages or resources inside a persistence unit. Return an empty
 * ScanResult. To use in conjunction with the Spring LocalContainerEntityManagerFactoryBean and its
 * setPackagesToScan method.<br>
 * A specific Hibernate properties has to be set: <code>
 * hibernate.ejb.resource_scanner=com.javaetmoi.core.persistence.hibernate.NopScanner
 * </code>
 * 
 */
public class NopScanner extends AbstractScannerImpl {

    public NopScanner() {
        super(StandardArchiveDescriptorFactory.INSTANCE);
    }

    @Override
    public ScanResult scan(PersistenceUnitDescriptor persistenceUnit, ScanOptions scanOptions) {
        final ResultCollector resultCollector = new ResultCollector(scanOptions);
        // Don't scan any archive
        return ScanResultImpl.from(resultCollector);
    }

    private static class ScanResultImpl implements ScanResult {

        private final Set<PackageDescriptor>     packageDescriptorSet;
        private final Set<ClassDescriptor>       classDescriptorSet;
        private final Set<MappingFileDescriptor> mappingFileSet;

        private ScanResultImpl(Set<PackageDescriptor> packageDescriptorSet,
                Set<ClassDescriptor> classDescriptorSet, Set<MappingFileDescriptor> mappingFileSet) {
            this.packageDescriptorSet = packageDescriptorSet;
            this.classDescriptorSet = classDescriptorSet;
            this.mappingFileSet = mappingFileSet;
        }

        static ScanResult from(ResultCollector resultCollector) {
            return new ScanResultImpl(
                    Collections.unmodifiableSet(resultCollector.getPackageDescriptorSet()),
                    Collections.unmodifiableSet(resultCollector.getClassDescriptorSet()),
                    Collections.unmodifiableSet(resultCollector.getMappingFileSet()));
        }

        @Override
        public Set<PackageDescriptor> getLocatedPackages() {
            return packageDescriptorSet;
        }

        @Override
        public Set<ClassDescriptor> getLocatedClasses() {
            return classDescriptorSet;
        }

        @Override
        public Set<MappingFileDescriptor> getLocatedMappingFiles() {
            return mappingFileSet;
        }
    }
}
```

Telling Hibernate to use the [`NopScanner`](https://gist.github.com/arey/10308277) class comes down to declaring the following Hibernate property:
`hibernate.ejb.resource_scanner=com.javaetmoi.core.persistence.hibernate.NopScanner`

Using Java syntax, this property can be added to the `additionalProperties()` method used when declaring
the `LocalContainerEntityManagerFactoryBean` bean in the previous example:

```java
 private Properties additionalProperties() {
    return new Properties() {
        {
            setProperty("hibernate.ejb.resource_scanner", "com.javaetmoi.core.persistence.hibernate.NopScanner");
            setProperty("hibernate.dialect",env.getProperty("hibernate.dialect"));
        }
    };
}
```

## Conclusion

Because JPA can be used outside a Java EE container, and thanks to the flexibility of the JPA support provided by the Spring framework,
it is possible to use JPA 2.1 (introduced in JEE 7) in a JEE 5 server.

Having used this approach in this post, I will soon give you a complete example of the Spring configuration in Java
of an application based on Spring MVC and JPA. Stay tuned!!
