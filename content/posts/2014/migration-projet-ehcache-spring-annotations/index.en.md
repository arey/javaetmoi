---
author: Antoine Rey
categories:
  - spring
date: "2014-12-01T05:53:51+00:00"
toc: true
thumbnail: /logo/logo-spring-framework.svg
usePageBundles: true
summary: |-
  EhCache is without a doubt the most popular open source application caching framework among Java developers.
  Versatile, **EhCache** can be used in the different layers of a web application:

  - Persistence: used as a JPA / Hibernate second-level cache to store entities and the results of database queries.
  - Business service: caching the result of a business service or of a web service call
  - Presentation: caching HTML pages or page fragments

  For Spring developers used to managing security and transactions declaratively with annotations, the open source project
  [ehcache-spring-annotations](https://code.google.com/p/ehcache-spring-annotations/) was a real treat in 2010,
  when it introduced the **@Cacheable annotation**.
  Hosted on Google Code, this project is no longer maintained today. It does not support Spring 4.x.
  Catching up, version 3.1 of the Spring Framework gained its own @Cacheable annotation.
  As usual, Spring lets you abstract away the underlying caching solution (e.g. ConcurrentMap, EhCache, Guava...) by offering a generic API.
  This API had a difficult start (see SPR-10237, to which I contributed).
  Now that it is mature and implements JSR-107 JCache, there is no reason not to migrate to it.
  Relatively short, **this post explains step by step how to migrate from ehcache-spring-annotations to the Spring Framework's cache support**.
tags:
  - ehcache
  - spring-framework
title: Getting rid of the ehcache-spring-annotations technical debt
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/12/migrating-from-ehcache-spring-annotations-to-spring-cache/

---
![Spring Framework logo:right](/logo/logo-spring-framework.svg) EhCache is without a doubt the most popular open source application caching framework among Java developers.
Versatile, **EhCache** can be used in the different layers of a web application:

- Persistence: used as a JPA / Hibernate second-level cache to store entities and the results of database queries.
- Business service: caching the result of a business service or of a web service call
- Presentation: caching HTML pages or page fragments

For Spring developers used to managing security and transactions declaratively with annotations, the open source project
[ehcache-spring-annotations](https://code.google.com/p/ehcache-spring-annotations/) was a real treat in 2010,
when it introduced the **@Cacheable annotation**.
Hosted on Google Code, this project is no longer maintained today. It does not support Spring 4.x.
Catching up, version 3.1 of the Spring Framework gained its own @Cacheable annotation.
As usual, Spring lets you abstract away the underlying caching solution (e.g. ConcurrentMap, EhCache, Guava...) by offering a generic API.
This API had a difficult start (see SPR-10237, to which I contributed).
Now that it is mature and implements JSR-107 JCache, there is no reason not to migrate to it.
Relatively short, **this post explains step by step how to migrate from ehcache-spring-annotations to the Spring Framework's cache support**.

## The error

Using the `<ehcache:annotation-driven />` directive with Spring 4.1 makes the Spring context fail to load:

```java
2014-11-27 20:01:04,948  ERROR org.springframework.web.context.ContextLoader [319] - Context initialization failed org.springframework.beans.factory.BeanDefinitionStoreException: Unexpected exception parsing XML document from class path resource [com/javaetmoi/demo/services/applicationContext-cache.xml]; nested exception is java.lang.IllegalArgumentException: 'beanName' must not be empty
```

## Migration

This section lists the steps to follow to pay off the technical debt of the
[`ehcache-spring-annotations`](http://code.google.com/p/ehcache-spring-annotations/) project
and use the support provided by versions 3.1 and later of the Spring Framework.

### Dependencies

In the `pom.xml`, remove the dependency on ehcache-spring-annotations:

```xhtml
<dependency>
      <groupId>com.googlecode.ehcache-spring-annotations</groupId>
      <artifactId>ehcache-spring-annotations</artifactId>
      <version>1.2.0</version>
</dependency>
```

If you are not using it yet, add the following dependency. It contains the `EhCacheManagerFactoryBean` factory that we will use later on.

```xhtml
<dependency>
      <groupId>org.springframework</groupId>
      <artifactId> spring-context-support </artifactId>
   <version>4.1.2.RELEASE </version>
</dependency>
```

If necessary, also upgrade your version of EhCache. Spring 4.1 requires EhCache 2.5 or higher.

### Spring configuration

Several changes have to be made in the XML configuration file where the application cache is declared.

1\. Start by replacing the **ehcache** **XML namespace**:

Source:

```xhtml
xmlns:ehcache="http://ehcache-spring-annotations.googlecode.com/svn/schema/ehcache-spring"
```

Target:

```xhtml
xmlns:cache="http://www.springframework.org/schema/cache"
```

2\. Then change the **xsi:schemaLocation** of the namespace

Source:

```xhtml
http://ehcache-spring-annotations.googlecode.com/svn/schema/ehcache-spring http://ehcache-spring-annotations.googlecode.com/svn/schema/ehcache-spring/ehcache-spring-1.0.xsd
```

Target:

```xhtml
http://www.springframework.org/schema/cache http://www.springframework.org/schema/cache/spring-cache-4.1.xsd
```

3\. Change how the annotations are enabled

Source:

```xhtml
<ehcache:annotation-driven />
```

Target:

```xhtml
<cache:annotation-driven/>
```

If you use Java configuration, you can use the `@EnableCaching` annotation instead.
In XML configuration, `cacheManager` is by default the name of the cache manager bean associated with the annotations.

4\. Add the `cacheManager` bean, which references the cache manager factory:

```xhtml
<bean id="cacheManager"
    class="org.springframework.cache.ehcache.EhCacheCacheManager">
    <property name="cacheManager" ref="ehcacheManagerFactory"/>
</bean>
```

The declaration of the `ehcacheManagerFactory` factory does not change:

```xhtml
<bean id="ehcacheManagerFactory" class="org.springframework.cache.ehcache.EhCacheManagerFactoryBean">
    <property name="configLocation" value="classpath:com/javaetmoi/demo/services/ehcache.xml"/>
    <property name="shared" value="true"/>
</bean>
```

### Java refactoring

The last step consists of refactoring the Java classes that use the annotations of the ehcache-spring-annotations project:

1. Change the package of the `@Cacheable` annotation from `com.googlecode.ehcache.annotations` to `org.springframework.cache.annotation`.
   The `cacheName` attribute of the previous annotation becomes `value`.
   The standardized `javax.cache.annotation.CacheResult` annotation can also be used.
1. Replace the `@com.googlecode.ehcache.annotations.TriggersRemove` annotation with `@org.springframework.cache.annotation.CacheEvict`.
   The `cacheName` attribute becomes `value`. And the `removeAll` attribute becomes `allEntries`.
   The standardized `javax.cache.annotation.CacheRemove` annotation can also be used.

Beware of three differences in behavior:

- `@TriggersRemove` clears the cache **before** the method is called, `@CacheEvict` **after**.
  Add `beforeInvocation = true` to keep the old behavior.
- The **default key** no longer includes the method name, only its parameters.
  Two methods that share a cache and receive the same parameters collide: specify the `key` attribute or use separate caches.
- The standard equivalent of `removeAll` is `@CacheRemoveAll`, and not `@CacheRemove`, which removes only one entry.

## Conclusion

The migration poses no technical difficulty. Finding the equivalent annotations requires consulting the documentation of both projects.
Once everything is configured, you will be able to switch caching solutions without touching the Java code.
GemFire's distributed, elastic cache is all yours!

References:

- [Cache Abstraction chapter of the Spring Framework reference manual](http://docs.spring.io/spring/docs/current/spring-framework-reference/htmlsingle/#cache)
- [Comparison of Spring Cache vs ehcache-spring-annotations](http://labs.excilys.com/2011/03/04/cache-de-methode-spring-cache-vs-ehcache-spring-annotations/)
- [Spring Cache tutorial](http://spring.io/blog/2011/02/23/spring-3-1-m1-cache-abstraction)
