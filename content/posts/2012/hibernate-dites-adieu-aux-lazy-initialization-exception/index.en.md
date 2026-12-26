---
author: Antoine Rey
categories:
  - orm
date: "2012-03-30T20:39:43+00:00"
thumbnail: logo_hibernate.png
usePageBundles: true
summary: |-
  In this second post, I would like to tell you about the [**Hibernate Hydrate**](https://github.com/arey/hibernate-hydrate) \[1\] project,
  which I recently published on GitHub.
  At the heart of this project: a single Java class offering **one single feature**.
  This is the second time in a few years that I have needed to code this kind of feature.
  So I thought it would be handy to have it up my sleeve for next time and, along the way, to let you benefit from it.
tags:
  - cloudbees
  - github
  - hibernate
  - hql
  - jenkins
  - jpa
  - open-source
  - pattern
title: Say goodbye to LazyInitializationException
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2012/03/say-goodbye-to-lazyinitializationexception/

---
![logo_hibernate](logo_hibernate.png)

In this second post, I would like to tell you about the [**Hibernate Hydrate**](https://github.com/arey/hibernate-hydrate) \[1\] project,
which I recently published on GitHub. At the heart of this project: a single Java class offering **one single feature**.
This is the second time in a few years that I have needed to code this kind of feature.
So I thought it would be handy to have it up my sleeve for next time and, along the way, to let you benefit from it.

**Where lazy exceptions come from**

What are this project and this famous feature all about? Well, under certain conditions,
solving a **recurring problem** when using Hibernate. Indeed, when you try to access an **object detached from the Hibernate session**,
that object is not necessarily fully loaded in memory: its proxy or its properties may not be initialized,
which is for example the case for a relationship declared as **lazy**.
And it is at that very moment that Hibernate throws the much-dreaded `LazyInitializationException`.  
By detached object, I mean an object evicted from the session (removed from the first-level cache by a `session.clear()` or an `evict()`)
or whose session is closed (`session.close()`).  
In an application, this phenomenon is likely to occur at several levels:

- **Presentation layer**: controller (e.g. Struts action) or view rendering (e.g. JSP)
- Exposing a **web service**: XML marshalling, dozer mapping ...

The Hibernate documentation offers several solutions to this problem. Better still, it explains what you should avoid doing,
such as opening another unit of work (transaction) to load the missing data.

**Recommended solutions**

Open Session In View pattern

A first solution is to use the [**Open Session In View**](https://community.jboss.org/wiki/OpenSessionInView) \[2\] pattern.
In a web application, this pattern can for example be implemented using a servlet filter.
The arrival of an HTTP request initiates the opening of a transaction and of the corresponding Hibernate session.
Once the view is rendered and ready to be sent back to the client, the session is closed and the transaction is committed.  
The Open Session In View pattern cannot be applied in a 3-tier technical architecture where the presentation layer and the business layer
are physically deployed on 2 different servers, and therefore 2 JVMs.
Nor is this pattern valid for a rich web application using Ajax and JavaScript to retrieve and then navigate the business model.

Tailor-made prefetching

Personally, I generally recommend managing transactions at the level of **the business layer**.
Indeed, at this level, the business service knows how the objects it is going to load from the database will be used.
It is able to use the DAO with the [prefetching strategy](https://community.jboss.org/wiki/AShortPrimerOnFetchingStrategies) \[3\]
(or **fetching** strategy) suited to the business processing.

As a reminder, the prefetching of relationships can be configured in 2 ways:

1. **statically** at the level of the Hibernate **mapping** (in XML or with annotations)
1. **dynamically** when querying in **HQL** (`JOIN FETCH`) or through the **Criteria** API (`setFetchMode()` method)

By default, in Hibernate 3.x, associations to another entity or to a collection of entities are loaded lazily;
that is, on demand, when you try to access the entity or the collection (and the session is open).
Be careful: with annotations, `@ManyToOne` and `@OneToOne` associations are, on the contrary, loaded eagerly by default.
What's more, strategies defined statically are not necessarily used when querying with HQL.

A **best practice** from the
[Hibernate reference guide](http://docs.jboss.org/hibernate/orm/3.5/reference/en/html/performance.html#performance-fetching) \[4\]
is to **keep the default behavior** of Hibernate and to redefine the prefetching strategy for each use.
This lets you optimize your code and bring back only the data you strictly need.

As illustrated in the [Hibernate Survival Guide](http://wiki.objetdirect.com/wiki/index.php?title=Hibernate_Survival_Guide_Partie_3) \[5\] article,
and thanks to Hibernate's **first-level cache**, it is sometimes more efficient to split your query into several queries,
especially when the object graph is complex and the cardinality of the associations is high.

**Hibernate Hydrate to the rescue**

The solution I am about to present can be used together with the tailor-made prefetching solution.

The static `deepHydrate` method of the `LazyLoadingUtil` class loads, in its entirety, the object graph passed to it as a parameter.
The only constraint: this method must be called before the Hibernate session and the associated transaction are closed.

Here is a usage example:

```java
Employee employee = (Employee) session.get(Employee.class, 1);
LazyLoadingUtil.deepHydrate(session, employee);
```

Technically, the `deepHydrate()` method uses the Hibernate metamodel (`ClassMetadata` interface) to **traverse the whole graph of persisted objects**
and determine the type of the model's properties and relationships. It can thus navigate the graph **recursively**.
The **proxies** encountered are initialized and then resolved. The **persistent collections** are initialized and then iterated over.

In the case of a **cyclic graph**, a guard mechanism prevents any infinite loop.

The `TestLazyLoadingUtil` class offers usage examples.

A variant is available for applications using JPA with Hibernate as the provider: `JpaLazyLoadingUtil`.

To try it out, you have the choice between a copy / paste, a git clone, or adding a maven dependency:

```xml
<dependency>
    <groupId>com.javaetmoi.core</groupId>
    <artifactId>javaetmoi-hibernate4-hydrate</artifactId>
    <version>2.0</version>
</dependency>
```

The artifacts of the Hibernate Hydrate project are
[available on Maven Central](http://repo1.maven.org/maven2/com/javaetmoi/core/javaetmoi-hibernate4-hydrate/).
This dependency targets Hibernate 4. For Hibernate 3, use `javaetmoi-hibernate3-hydrate`. Variants also exist for Hibernate 5, 6 and 7.

**Conclusion**

To wrap up this presentation, here is a summary table that should help you decide whether or not to use this small library:

| Scenarios in which to rule out this solution | Scenarios in favor of its use |
| --- | --- |
| 1. Use of the Open Session in View pattern | 1. Object graph made up of many classes |
| 2. Strong performance concerns | 2. Rapid development of an application, with optimization work focused on the critical queries |
| 3. Object graphs that may pull back the whole database | 3. Use of Hibernate's second-level cache for data at the "end of the graph" (e.g. reference data). |
| | 4. Tool that needs to load a whole object graph into memory |

For my part, this modest effort to capitalize on past work allowed me to get back into open source; as a contributor, I mean.
My last code pushed to Source Forge actually dated back to the year 2000 ...  
It also allowed me to become more familiar with GitHub: MarkDown syntax, wiki pages managed by git, or releases with maven.
That last point will in fact be the subject of an upcoming article.  
I was also able to join the CloudBees Free and OpenSource (FOSS) program, which gives you free access
to the [Hibernate Hydrate Jenkins](https://javaetmoi.ci.cloudbees.com/job/Hibernate-Hydrate/) \[6\].

Finally, if you ever happen to use this code, I would be interested to know about it.
And if you want to contribute (e.g. support for other ORMs, annotation + Spring post-processor ...), the doors are wide open.

References:

1. [Hibernate Hydrate project](https://github.com/arey/hibernate-hydrate) hosted on Github
1. [Open Session In View](https://community.jboss.org/wiki/OpenSessionInView) from the JBoss Hibernate wiki
1. [A Short Primer On Fetching Strategies](https://community.jboss.org/wiki/AShortPrimerOnFetchingStrategies) from the JBoss Hibernate wiki
1. [Performance fetching](http://docs.jboss.org/hibernate/orm/3.5/reference/en/html/performance.html#performance-fetching)
   from the Hibernate reference guide
1. [Hibernate Survival Guide](http://wiki.objetdirect.com/wiki/index.php?title=Hibernate_Survival_Guide_Partie_3) from the Object Direct wiki
1. [Hibernate Hydrate Jenkins](https://javaetmoi.ci.cloudbees.com/job/Hibernate-Hydrate/) hosted on the CloudBees DEV@Cloud platform
