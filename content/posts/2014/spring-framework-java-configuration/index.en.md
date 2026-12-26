---
author: Antoine Rey
categories:
  - spring
date: "2014-06-16T05:07:42+00:00"
toc: true
thumbnail: /logo/logo-spring-framework.svg
usePageBundles: true
summary: |-
  In this post, we will see how to **configure in Java** the **Spring context** of an application based on **Spring MVC**,
  **Spring Security**, **Spring Data JPA** and **Hibernate**, all without using a single line of XML.<br>
  Personally, I have nothing against the **XML syntax** I was used to. Especially since the **verbosity** of the configuration
  had dropped considerably thanks to the introduction of **XML namespaces** and **annotations**.
  Before using the Java syntax on an enterprise application, I was even skeptical about the benefits it could bring.
  Today, I have a better understanding of its value, and of why projects in the Spring portfolio such as
  [Spring Integration 4.0](http://spring.io/blog/2014/04/30/spring-integration-4-0-released),
  [Spring Web Services 2.2](http://spring.io/blog/2014/05/22/spring-web-services-2-2-0-released)
  or [Spring Security 3.2](http://spring.io/blog/2013/07/03/spring-security-java-config-preview-web-security)
  offer in their latest version a level of Java configuration with the same features as its XML equivalent.
  Not to mention that supporting Java configuration opens the door to a deeper integration
  with [**Spring Boot**](http://projects.spring.io/spring-boot/), Pivotal's new flagship.<br>
tags:
  - hibernate
  - java
  - jpa
  - spring-framework
  - spring-mvc
  - spring-security
title: Configure Spring in Java
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/06/configure-spring-in-java/

---
![Spring Framework logo:right](/logo/logo-spring-framework.svg) In this post, we will see how to **configure in Java** the **Spring context**
of an application based on **Spring MVC**, **Spring Security**, **Spring Data JPA** and **Hibernate**, all without using a single line of XML.  
Personally, I have nothing against the **XML syntax** I was used to. Especially since the **verbosity** of the configuration
had dropped considerably thanks to the introduction of **XML namespaces** and **annotations**.
Before using the Java syntax on an enterprise application, I was even skeptical about the benefits it could bring.
Today, I have a better understanding of its value, and of why projects in the Spring portfolio such as
[Spring Integration 4.0](http://spring.io/blog/2014/04/30/spring-integration-4-0-released),
[Spring Web Services 2.2](http://spring.io/blog/2014/05/22/spring-web-services-2-2-0-released)
or [Spring Security 3.2](http://spring.io/blog/2013/07/03/spring-security-java-config-preview-web-security)
offer in their latest version a level of Java configuration with the same features as its XML equivalent.
Not to mention that supporting Java configuration opens the door to a deeper integration
with [**Spring Boot**](http://projects.spring.io/spring-boot/), Pivotal's new flagship.  

## Preamble

Before becoming an integral part of the Spring framework, Java configuration was offered to Spring developers in an external project:
[Spring JavaConfig](http://docs.spring.io/spring-javaconfig/docs/1.0.0.M4/reference/html/). Since version 3.0 of the Spring framework, equivalent features have been introduced release after release.
Version 4.0 is the culmination of this work.

All the following code excerpts come from a web application available on GitHub: **[spring-javaconfig-sample](https://github.com/arey/spring-javaconfig-sample)**.  
The required Maven dependencies are declared in the [pom.xml.](https://github.com/arey/spring-javaconfig-sample/blob/blog/pom.xml) The very latest versions of the frameworks were used:

- **Spring Framework 4.0**
- **Spring Data JPA 1.6**
- **Spring Security 3.2**
- **Hibernate 4.3**

So that this application can be deployed in a Servlet 2.5 container, the initialization of the Spring configuration relies entirely
on the XML declarations made in the web.xml. To demonstrate this, when you run the `mvn clean install` command,
a [Jetty 6 server compatible with servlet 2.5](http://wiki.eclipse.org/Jetty/Starting/Jetty_Version_Comparison_Table) starts and then stops the application.  
In a Servlet 3.x container, the `DispatcherServlet` could be declared in Java through the
[`AbstractAnnotationConfigDispatcherServletInitializer`](https://github.com/spring-projects/spring-framework/blob/master/spring-webmvc/src/main/java/org/springframework/web/servlet/support/AbstractAnnotationConfigDispatcherServletInitializer.java) class introduced in Spring 3.2.

This post is not meant to replace the [Spring framework reference manual](http://docs.spring.io/spring/docs/4.0.5.RELEASE/spring-framework-reference/htmlsingle/).
Nor will it show you the XML equivalent of the Java configuration.
Its goal is to give you a sample configuration so that you can quickly set up an application using the Java syntax.

## Spring application contexts

The sample web application follows the typical architecture of a Spring MVC application, in which a parent (or root)
_[WebApplicationContext](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-web/src/main/java/org/springframework/web/context/WebApplicationContext.java)_ is loaded with the _[ContextLoaderListener](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-web/src/main/java/org/springframework/web/context/ContextLoaderListener.java)_ listener
and a child `WebApplicationContext` is loaded through the _[DispatcherServlet](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/DispatcherServlet.html)_.

The **parent context** provides the Spring beans of the **business service layer** and of the **persistence layer** (**infrastructure included**).
**Security** is also defined at the parent context level, because business services can be secured (_[@Secured](https://github.com/spring-projects/spring-security/blob/3.2.4.RELEASE/core/src/main/java/org/springframework/security/access/annotation/Secured.java)_).
As each of these layers is configured in its own dedicated class, the role of the **_[MainConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/MainConfig.java)_** class is to reference them all:

```java
@Configuration
@Import(value = {
        DataSourceConfig.class,
        InfrastructureConfig.class,
        RepositoryConfig.class,
        ServiceConfig.class,
        SecurityConfig.class
} )
public class MainConfig {

```

The **[`@Configuration`](https://github.com/spring-projects/spring-framework/blob/f29d6eb5f68bb3acc4100172e5d6bc8b985fd9fa/spring-context/src/main/java/org/springframework/context/annotation/Configuration.java) annotation plays a central role**. The classes that carry it replace the traditional XML configuration files.
In them we find the **declaration of Spring beans**, the **import** of configuration files or classes,
the **automatic detection of annotated beans** by classpath scanning, and also the **activation of advanced features**
and of the associated annotations (`@Transactional`, `@Cacheable`, `@Scheduled`, `@Async` ...)

Note: Spring beans can be declared outside a `@Configuration` class. This is called **lite Beans mode**.
It is not recommended, and the Spring reference manual explains its limitations and dangers.

The **_[MainConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/MainConfig.java)_** class is also annotated with the [`@Import`](https://github.com/spring-projects/spring-framework/blob/f29d6eb5f68bb3acc4100172e5d6bc8b985fd9fa/spring-context/src/main/java/org/springframework/context/annotation/Import.java) annotation, which imports other configuration classes.
Through the [`@ImportResource`](https://github.com/spring-projects/spring-framework/blob/f29d6eb5f68bb3acc4100172e5d6bc8b985fd9fa/spring-context/src/main/java/org/springframework/context/annotation/ImportResource.java) annotation, Spring offers the possibility of importing XML configuration files.
Very handy when you depend on third-party libraries that only offer an XML configuration.

For Spring, **classes annotated with `@Configuration`** are **Spring beans**:

```sh
08:02:13.246 [main] DEBUG o.s.b.f.s.DefaultListableBeanFactory - Creating shared instance of singleton bean 'mainConfig'
08:02:13.246 [main] DEBUG o.s.b.f.s.DefaultListableBeanFactory - Creating instance of bean 'mainConfig'
```

This characteristic gives configuration beans the ability to use **dependency injection** through the `@Autowired` and `@Inject` annotations.
Their life cycle also makes it possible to use the `@PostConstruct` and `@PreDestroy` annotations.  
The **_[MainConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/MainConfig.java)_** class takes advantage of this to inject the [`Environment`](https://github.com/spring-projects/spring-framework/blob/1204d2aef4afdefb4ba73c86565aab3f5b2a6931/spring-core/src/main/java/org/springframework/core/env/Environment.java), which models the application's runtime environment.
Among other things, this interface gives access to the **active Spring profiles**.
When the configuration specified by **_[MainConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/MainConfig.java)_** is initialized, the `initApp()` method annotated with `@PostConstruct`
logs a message listing the active profiles.

```java
    @Autowired
    private Environment         env;

    @PostConstruct
    public void initApp() {
        LOG.debug("Looking for Spring profiles...");
        if (env.getActiveProfiles().length == 0) {
            LOG.info("No Spring profile configured, running with default configuration.");
        } else {
            for (String profile : env.getActiveProfiles()) {
                LOG.info("Detected Spring profile: {}", profile);
            }
        }
    }

```

As for the **child context**, it is defined through a single class, **_[WebMvcConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/WebMvcConfig.java)_**, which we will look at in detail later.
This context hierarchy allows the `@Service` beans declared in the parent context to be visible to the `@Controller` beans,
while the reverse is not true.

## Testing the Spring configuration

Because it is **checked at compile time**, configuration written in Java inherently avoids the errors commonly found in XML:
typos, moved classes, JARs missing from the classpath ...  
This first safeguard does not prevent other errors. For example, the [`@EnableCaching`](https://github.com/spring-projects/spring-framework/blob/05e96ee44817d40c7a60734bd4b8ec577d6e5194/spring-context/src/main/java/org/springframework/cache/annotation/EnableCaching.java) annotation throws an exception
when no bean of type [`CacheManager`](https://github.com/spring-projects/spring-framework/blob/658f7f58dfd5299757a16aa16133b576555d2a75/spring-context/src/main/java/org/springframework/cache/CacheManager.java) has been declared:

```java
Caused by: java.lang.IllegalStateException: No bean of type CacheManager could be found. Register a CacheManager bean or remove the @EnableCaching annotation from your configuration.
```

To guard against this kind of exception discovered when your application starts, the **Spring Test module** offers a whole set of annotations:
`@WebAppConfiguration`, [`@ContextConfiguration`](https://github.com/spring-projects/spring-framework/blob/b308659cda79f39f117f59f2d083abdd83f654d5/spring-test/src/main/java/org/springframework/test/context/ContextConfiguration.java), [`@ActiveProfiles`](https://github.com/spring-projects/spring-framework/blob/b308659cda79f39f117f59f2d083abdd83f654d5/spring-test/src/main/java/org/springframework/test/context/ActiveProfiles.java)
or [`@ContextHierarchy`](https://github.com/spring-projects/spring-framework/blob/b308659cda79f39f117f59f2d083abdd83f654d5/spring-test/src/main/java/org/springframework/test/context/ContextHierarchy.java). Introduced with version 3.2.2 of Spring, the latter lets you reproduce
a hierarchy of Spring contexts and thus test the loading of contexts under real conditions.  
The **_[SpringConfigTest](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/test/java/com/javaetmoi/sample/config/SpringConfigTest.java)_** class gives an example of a Spring configuration integration test:

```java
@RunWith(SpringJUnit4ClassRunner.class)
@WebAppConfiguration
@ContextHierarchy({
        @ContextConfiguration(classes = MainConfig.class),
        @ContextConfiguration(classes = WebMvcConfig.class) })
@ActiveProfiles("test")
public class SpringConfigTest {

    @Autowired
    private WebApplicationContext wac;

    @Test
    public void springConfiguration() {
        assertNotNull(wac);
    }
}

```

## DataSource

As the persistence layer relies on JPA, a **connection to a relational database** is needed.
Depending on the context in which the application runs, this `DataSource` can be obtained in 2 ways:

1. Through a **JNDI lookup** when the application is deployed in a JavaEE application server or a web container managing its own resources.
1. **Initialized at application startup** by creating an in-memory database.
   Useful for integration tests or to make the application easier to deploy.

Declared in the **_[DataSourceConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/DataSourceConfig.java)_** configuration bean, the **dataSource bean** will later be injected
into the `InfrastructureConfig` configuration bean.

**A Spring bean is instantiated, configured and initialized** in a **method annotated with** [`@Bean`](https://github.com/spring-projects/spring-framework/blob/master/spring-context/src/main/java/org/springframework/context/annotation/Bean.java).
By default, the name of the Spring bean is derived from the name of its method. Here is an example of bean declarations:

```java
@Configuration
@PropertySource({ "classpath:com/javaetmoi/sample/config/datasource.properties" })
public class DataSourceConfig {

    @Autowired
    private Environment env;

    @Bean
    @Profile("javaee")
    public JndiObjectFactoryBean dataSource() throws IllegalArgumentException {
        JndiObjectFactoryBean dataSource = new JndiObjectFactoryBean();
        dataSource.setExpectedType(DataSource.class);
        dataSource.setJndiName(env.getProperty("jdbc.jndiDataSource"));
        return dataSource;
    }

    @Bean
    @Profile("test")
    public DataSource testDataSource() {
        return new EmbeddedDatabaseBuilder().setType(EmbeddedDatabaseType.H2).build();
    }
}

```

There is one `DataSource` declaration method for each of the 2 contexts presented above.
Each method is annotated with a different Spring [`@Profile`](https://github.com/spring-projects/spring-framework/blob/master/spring-context/src/main/java/org/springframework/context/annotation/Profile.java): **javaee** and **test**.  
The **javaee** profile is activated in the **[web.xml](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/webapp/WEB-INF/web.xml)**:

```xhtml
<context-param>
  <param-name>spring.profiles.active</param-name>
  <param-value>javaee</param-value>
</context-param>
```

As for the **test** profile, it is activated by the **@ActiveProfiles("test")** annotation placed on the _[SpringConfigTest](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/test/java/com/javaetmoi/sample/config/SpringConfigTest.java)_ test class.  
The **`dataSource()` method** uses the _[JndiObjectFactoryBean](https://github.com/spring-projects/spring-framework/blob/e9a24da2253ea23a90f65d52f8dcf2ed3b15afc3/spring-context/src/main/java/org/springframework/jndi/JndiObjectFactoryBean.java)_ bean factory to retrieve the `DataSource` from its JNDI name.  
The `Environment` bean is used once again. This time, to retrieve the value of the `"jdbc.jndiDataSource"` property defined in the
`datasource.properties` file, loaded with the [`@PropertySource`](https://github.com/spring-projects/spring-framework/blob/master/spring-context/src/main/java/org/springframework/context/annotation/PropertySource.java) annotation.

Note that the return type of this method is a `JndiObjectFactoryBean`. To return a `DataSource` directly,
we would have had to stand in for the Spring container by calling the `afterPropertiesSet()` method of the bean factory:

```java
dataSource.afterPropertiesSet();
return (DataSource) dataSource.getObject();
```

Indeed, `afterPropertiesSet()`, which is called during the bean's initialization phase, performs the JNDI lookup.
Without this call, the dataSource would be _null_:

```java
Caused by: org.springframework.beans.factory.BeanDefinitionStoreException: Factory method [public javax.persistence.EntityManagerFactory com.javaetmoi.sample.config.InfrastructureConfig.entityManagerFactoryBean()] threw exception; nested exception is java.lang.IllegalArgumentException: DataSource must not be null
```

## Persistence layer

Already started with the declaration of the data source, the implementation of the persistence layer is completed by 2 other configuration beans:

1. **_[InfrastructureConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/InfrastructureConfig.java)_**: JPA infrastructure made up of a **JPA entity manager factory** and the associated **transaction manager**
1. **_[RepositoryConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/RepositoryConfig.java)_**: **activation of Spring Data JPA** and **detection of beans** of type [`Repository`](https://github.com/spring-projects/spring-data-commons/blob/cc576a73981d94f51511c80830aacd2afd744900/src/main/java/org/springframework/data/repository/Repository.java) (DAOs)

The [`@EnableTransactionManagement`](https://github.com/spring-projects/spring-framework/blob/1204d2aef4afdefb4ba73c86565aab3f5b2a6931/spring-tx/src/main/java/org/springframework/transaction/annotation/EnableTransactionManagement.java) annotation carried by the **_[InfrastructureConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/InfrastructureConfig.java)_ bean**
enables the use of the _[@Transactional](https://github.com/spring-projects/spring-framework/blob/1204d2aef4afdefb4ba73c86565aab3f5b2a6931/spring-tx/src/main/java/org/springframework/transaction/annotation/Transactional.java)_ annotations, which are in charge of demarcating database transactions:

```java
@Configuration
@EnableTransactionManagement
@PropertySource({ "classpath:com/javaetmoi/sample/config/infrastructure.properties" })
public class InfrastructureConfig {

    @Autowired
    Environment        env;

    @Autowired
    private DataSource dataSource;

```

Whether retrieved through JNDI or instantiated in memory, the `DataSource` is injected in the same way as any other Spring bean.  
Next comes the declaration of the `transactionManager` and `transactionTemplate` beans:

```java
    @Bean
    public JpaTransactionManager transactionManager() {
        JpaTransactionManager jpaTransactionManager = new JpaTransactionManager();
        jpaTransactionManager.setEntityManagerFactory(entityManagerFactory());
        return jpaTransactionManager;
    }

    @Bean
    public TransactionTemplate transactionTemplate() {
        TransactionTemplate transactionTemplate = new TransactionTemplate();
        transactionTemplate.setTransactionManager(transactionManager());
        return transactionTemplate;
    }

```

Let's set aside the `entityManagerFactory()` method, which we will come back to later.
This configuration shows **how to connect 2 Spring beans**: the `transactionTemplate` bean uses the `transactionManager` bean.
In XML, this connection is usually made with the `ref` tag and the bean identifier.
In Java, the **injection of one bean into another** is done by using the declaration method of the bean to inject, in this case `transactionManager()`.
**What looks like a method call is misleading**. **Spring actually interprets this kind of call in order to manage the life cycle of the Beans**.
For example, when a bean has singleton scope, the method that creates the bean is called once and only once, even if the bean is injected into several beans.
Technically, Spring instruments the classes annotated with `@Configuration` when the application context starts.

The `entityManagerFactory` bean is declared as follows:

```java
    @Bean
    public EntityManagerFactory entityManagerFactory() {
        LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
        em.setDataSource(dataSource);
        em.setPersistenceUnitName("javaconfigSamplePersistenceUnit");
        em.setPackagesToScan("com.javaetmoi.sample.domain");
        em.setJpaVendorAdapter(jpaVendorAdaper());
        em.setJpaPropertyMap(additionalProperties());
        em.afterPropertiesSet();
        return em.getObject();
    }

```

It uses the `dataSource` bean injected earlier in the configuration class. Another bean hides behind the `jpaVendorAdaper()` method.
As for `additionalProperties()`, it is a real method call.
Just as for the `DataSource`, the calls to the `afterPropertiesSet()` and `getObject()` methods are required to return a bean of type _EntityManagerFactory._

**Another possibility** would have been to return a `LocalContainerEntityManagerFactoryBean` and then to use the `@Autowired` annotation
on the `transactionManager` method. It is then up to Spring to ask the bean factory to return an `EntityManagerFactory`:

```java
@Bean
public LocalContainerEntityManagerFactoryBean entityManagerFactoryBean() {
        LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
    // …
    return em;
}

@Bean
@Autowired
public JpaTransactionManager transactionManager(EntityManagerFactory entityManagerFactory) {
    JpaTransactionManager jpaTransactionManager = new JpaTransactionManager();
    jpaTransactionManager.setEntityManagerFactory(entityManagerFactory);
    return jpaTransactionManager;
}
```

The `dataSource` bean could have been injected into the `LocalContainerEntityManagerFactoryBean` in another way.
Since they are Spring beans, configuration beans can be injected into other configuration beans.
The `DataSourceConfig` bean could therefore have been injected into `InfrastructureConfig`.
It then becomes possible to call `dataSourceConfig.dataSource()` to retrieve the `dataSource`:

```java
@Autowired
private DataSourceConfig dataSourceConfig;
…
@Bean
public EntityManagerFactory entityManagerFactory() {
    LocalContainerEntityManagerFactoryBean em = new LocalContainerEntityManagerFactoryBean();
    em.setDataSource((DataSource) dataSourceConfig.dataSource().getObject());
    …
}
```

Although it makes navigating the Spring configuration easier, this technique introduces **tight coupling** between the 2 configuration beans.  
Once the Hibernate / JPA infrastructure is in place, the **_[RepositoryConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/RepositoryConfig.java)_** configuration bean initiates the data access layer.
For convenience, it is implemented with the **[Spring Data JPA](http://projects.spring.io/spring-data-jpa/)** project.
The **_[@EnableJpaRepositories](https://github.com/spring-projects/spring-data-jpa/blob/b99508fbf9e5f02aa35a1ff3c92b0c34d6bdedf4/src/main/java/org/springframework/data/jpa/repository/config/EnableJpaRepositories.java)_** annotation activates the latter: **all the interfaces contained in a given package
and extending Spring Data's _[Repository](https://github.com/spring-projects/spring-data-commons/blob/cc576a73981d94f51511c80830aacd2afd744900/src/main/java/org/springframework/data/repository/Repository.java)_ interface are detected and then interpreted**.
By default, JPA queries are generated from the names of the methods exposed in these interfaces.
Custom implementations of the `Repository` interfaces are looked up using the `Impl` suffix.

```java
@Configuration
@EnableJpaRepositories("com.javaetmoi.sample.repository")
public class RepositoryConfig { }

```

The persistence layer is probably the one that requires the most configuration. By comparison, the business service layer is particularly simple.

## Service layer

The primary goal of **_[ServiceConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/ServiceConfig.java)_** is to **detect all the Spring beans annotated with the** **_[@Service](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/stereotype/Service.java)_** **annotation**.
The **_[@ComponentScan](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/context/annotation/ComponentScan.java)_** annotation plays this role by **recursively scanning** the Java package dedicated to business services,
in our example the _com.javaetmoi.sample.service_ package:

```java
@Configuration
@EnableAsync
@EnableScheduling
@EnableAspectJAutoProxy
@EnableCaching
@ComponentScan(basePackages = { "com.javaetmoi.sample.service" })
public class ServiceConfig implements AsyncConfigurer {

```

This is the layer in which I suggest enabling some **advanced features** of Spring:

- **_[@EnableAsync](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/scheduling/annotation/EnableAsync.java)_**: asynchronous method calls through the _[@Async](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/scheduling/annotation/Async.java)_ annotation
- **_[@EnableScheduling](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/scheduling/annotation/EnableScheduling.java)_**: scheduling of method calls through the _[@Scheduled](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/scheduling/annotation/Scheduled.java)_ annotation
- **_[@EnableAspectJAutoProxy](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/context/annotation/EnableAspectJAutoProxy.java)_**: proxying of the Spring beans targeted by aspects annotated with `@Aspect`.
- **_[@EnableCaching](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/cache/annotation/EnableCaching.java)_**: the result of the method call is cached with _[@Cacheable](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/cache/annotation/Cacheable.java)_, evicted with _[@CacheEvict](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/cache/annotation/CacheEvict.java)_
  or refreshed with _[@CachePut](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/cache/annotation/CachePut.java)_. As these annotations are not [repeatable, even with Java 8](http://docs.oracle.com/javase/tutorial/java/annotations/repeating.html), the _[@Caching](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/cache/annotation/Caching.java)_ annotation
  lets you use one of the 3 previous annotations several times on the same method.

As mentioned above, the `@EnableCaching` annotation requires a _[CacheManager](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/cache/CacheManager.java)_.
The definition of a _cacheManager_ bean and of a _defaultCache_ is given here as an example:

```java
@Bean
    public CacheManager cacheManager() {
        SimpleCacheManager cacheManager = new SimpleCacheManager();
        List<Cache> caches = new ArrayList<Cache>();
        // to customize
        caches.add(defaultCache());
        cacheManager.setCaches(caches);
        return cacheManager;
    }

    @Bean
    public Cache defaultCache() {
        ConcurrentMapCacheFactoryBean cacheFactoryBean = new ConcurrentMapCacheFactoryBean();
        cacheFactoryBean.setName("default");
        cacheFactoryBean.afterPropertiesSet();
        return cacheFactoryBean.getObject();

    }

```

To let you customize the thread pool used for asynchronous processing, the `@EnableAsync` annotation encourages you to define your own pool
by implementing the **_[AsyncConfigurer](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/scheduling/annotation/AsyncConfigurer.java)_** interface and its `public Executor getAsyncExecutor()` method:

```java
    @Override
    public Executor getAsyncExecutor() {
        log.debug("Creating Async Task Executor");
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        // to customize with your requirements
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(40);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("MyExecutor-");
        executor.initialize();
        return executor;
    }

```

Before moving on to the configuration of the presentation layer, let's finish initializing the root context by setting up security.

## Security

Based on the **[Spring Security](http://projects.spring.io/spring-security/)** project, the application security configuration is centralized
in the **_[SecurityConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/SecurityConfig.java)_** file. The **_[@EnableWebMvcSecurity](https://github.com/spring-projects/spring-security/blob/3.2.4.RELEASE/config/src/main/java/org/springframework/security/config/annotation/web/servlet/configuration/EnableWebMvcSecurity.java)_** annotation is used together with
the **_[WebSecurityConfigurerAdapter](https://github.com/spring-projects/spring-security/blob/3.2.4.RELEASE/config/src/main/java/org/springframework/security/config/annotation/web/configuration/WebSecurityConfigurerAdapter.java)_** abstract class. The latter activates the default Spring Security configuration.
Overriding some of its methods lets you customize the configuration through the `AuthenticationManagerBuilder`, `HttpSecurity` and `WebSecurity` classes.

```java
@Configuration
@EnableWebMvcSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {

```

Published on the Spring blog, the post [Spring Security Java Config Preview: Web Security](http://spring.io/blog/2013/07/03/spring-security-java-config-preview-web-security/)
explains how to use the Java syntax.  
In our example, declaring the `springSecurityFilterChain` filter in the `web.xml` keeps the application compatible with Servlet 2.5 containers.

One of the benefits of the **_[SecurityConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/SecurityConfig.java)_** file is that it provides the **authenticatedUserDetails bean**.
Implementing Spring Security's _[UserDetails](https://github.com/spring-projects/spring-security/blob/3.2.4.RELEASE/core/src/main/java/org/springframework/security/core/userdetails/UserDetails.java)_ interface, this bean gives access to the user data (e.g. login, name, authorities)
of the authenticated user. Being session-scoped (as specified with the **_[@Scope](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-context/src/main/java/org/springframework/context/annotation/Scope.java)_** annotation), this bean can be injected into beans
of different scopes, for example into singleton-scoped controllers or business services. Very handy for logs and/or traceability data.

```java
    @Bean
    @Scope(value = "session", proxyMode = ScopedProxyMode.TARGET_CLASS)
    public UserDetails authenticatedUserDetails() {
        SecurityContextHolder.getContext().getAuthentication();
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (authentication != null) {
            if (authentication instanceof UsernamePasswordAuthenticationToken) {
                return (UserDetails) authentication.getPrincipal();
            }
            if (authentication instanceof RememberMeAuthenticationToken) {
                return (UserDetails) authentication.getPrincipal();
            }
        }
       return null;
    }
```

Note: the authentication system your application is connected to may return additional data.
It is then common to have to specialize the _[User](https://github.com/spring-projects/spring-security/blob/3.2.4.RELEASE/core/src/main/java/org/springframework/security/core/userdetails/User.java)_ class, which implements _[UserDetails](https://github.com/spring-projects/spring-security/blob/3.2.4.RELEASE/core/src/main/java/org/springframework/security/core/userdetails/UserDetails.java)_.
If you do not define an interface on your `MyUser` class, Spring requires the use of **`ScopedProxyMode.TARGET_CLASS`** to proxy your class.

## Presentation layer

The Java configuration of **[Spring MVC](http://docs.spring.io/spring/docs/4.0.5.RELEASE/spring-framework-reference/htmlsingle/#mvc)** is similar to that of Spring Security.
The _[@EnableWebMvc](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-webmvc/src/main/java/org/springframework/web/servlet/config/annotation/EnableWebMvc.java)_ annotation is used together with the _[WebMvcConfigurerAdapter](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-webmvc/src/main/java/org/springframework/web/servlet/config/annotation/WebMvcConfigurerAdapter.java)_ abstract class.
The application gets a default configuration that can be customized by overriding methods.
The **_[WebMvcConfig](https://github.com/arey/spring-javaconfig-sample/blob/blog/src/main/java/com/javaetmoi/sample/config/WebMvcConfig.java)_** class plays this role:

```java
@Configuration
@EnableWebMvc
@ComponentScan(basePackages = { "com.javaetmoi.sample.web" })
public class WebMvcConfig extends WebMvcConfigurerAdapter {

    private static final int CACHE_PERIOD = 31556926; // one year

    @Autowired
    private RequestMappingHandlerAdapter requestMappingHandlerAdapter;

    @PostConstruct
    public void init() {
        requestMappingHandlerAdapter.setIgnoreDefaultModelOnRedirect(true);
    }

    @Bean
    public ViewResolver viewResolver() {
        // Example: the 'info' view logical name is mapped to the file '/WEB-INF/jsp/info.jsp'
        InternalResourceViewResolver bean = new InternalResourceViewResolver();
        bean.setViewClass(JstlView.class);
        bean.setPrefix("/WEB-INF/jsp/");
        bean.setSuffix(".jsp");
        return bean;
    }

    @Bean(name = "messageSource")
    public ReloadableResourceBundleMessageSource reloadableResourceBundleMessageSource() {
        ReloadableResourceBundleMessageSource messageSource = new ReloadableResourceBundleMessageSource();
        messageSource.setBasenames("classpath:com/javaetmoi/sample/web/messages");
        messageSource.setDefaultEncoding("UTF-8");
        return messageSource;
    }

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        // Static ressources from both WEB-INF and webjars
        registry
            .addResourceHandler("/resources/**")
                .addResourceLocations("/resources/")
                .setCachePeriod(CACHE_PERIOD);
        registry
            .addResourceHandler("/webjars/**")
                .addResourceLocations("classpath:/META-INF/resources/webjars/")
                .setCachePeriod(CACHE_PERIOD);
    }

    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        registry.addViewController("/about"); // the about page did not required any controller
    }

    @Override
    public void configureDefaultServletHandling(DefaultServletHandlerConfigurer configurer) {
        // Serving static files using the Servlet container's default Servlet.
        configurer.enable();
    }

    @Override
    public void addFormatters(FormatterRegistry formatterRegistry) {
        // add your custom formatters
    }
}

```

In addition to overriding methods, you can configure Spring MVC by setting up the beans created automatically by the `@EnableWebMvc` annotation
and the _[DelegatingWebMvcConfiguration](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-webmvc/src/main/java/org/springframework/web/servlet/config/annotation/DelegatingWebMvcConfiguration.java)_ class it references.  
This is precisely the case for the `RequestMappingHandlerAdapter` bean, which is set up in `init()`, called when the Spring application context is loaded.  
For new Spring MVC applications, Spring recommends forcing the `ignoreDefaultModelOnRedirect` flag to _true_.
On a redirect, using the _[RedirectAttributes](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-webmvc/src/main/java/org/springframework/web/servlet/mvc/support/RedirectAttributes.java)_ interface then becomes necessary to specify which data must be passed
to the _[RedirectView](https://github.com/spring-projects/spring-framework/blob/v4.0.5.RELEASE/spring-webmvc/src/main/java/org/springframework/web/servlet/view/RedirectView.java)_.

The sample configuration gives only a glimpse of the range of configuration options offered by Spring MVC:
choice of the rendering technology (JSP here), access to static resources, cache definition, internationalization, declaration of global formatters ...

## Conclusion

By way of conclusion, here is a table summarizing the pros and cons for a Java developer of switching to a full Java syntax:

| Pros | Cons |
|---|---|
| Type safe: syntax checked at compile time | New syntax to learn |
| Completion in the IDE without a plugin | Subtleties to master: `afterPropertiesSet()`, calls to methods annotated with `@Bean` that are not calls |
| Java imports highlighting missing dependencies | |
| Easier refactoring of the configuration | |
| Code can be added when declaring beans (e.g. logs) | |
| Speeds up the loading of the application context | |
| Treats configuration as code | |
| Easier navigation in the configuration | |
| Can be mixed with XML configuration | |
| No need to know the XML namespaces anymore | |

References:

1. [Spring Framework 4 reference manual](http://docs.spring.io/spring/docs/4.0.5.RELEASE/spring-framework-reference/pdf/spring-framework-reference.pdf) (Pivotal)
1. [Spring Java Based Configuration](http://www.tutorialspoint.com/spring/spring_java_based_configuration.htm) (Tutorials Point)
1. [Spring Data, une autre façon d'accéder aux données](http://blog.soat.fr/2014/02/spring-data-une-autre-facon-dacceder-aux-donnees)
   (Spring Data, another way to access data) (So@t)
1. [Spring Security Java Config Preview: Web Security](http://spring.io/blog/2013/07/03/spring-security-java-config-preview-web-security/) (Pivotal)
1. [Spring Java Config 101](http://java.dzone.com/articles/spring-java-config-101-0) (DZone)
1. [Spring Cache](http://blog.zenika.com/index.php?post/2014/06/03/spring-cache) (Zenika)
