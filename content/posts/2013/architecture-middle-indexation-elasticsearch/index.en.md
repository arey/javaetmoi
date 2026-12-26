---
author: Antoine Rey
categories:
  - spring
date: "2013-02-26T10:35:42+00:00"
toc: true
thumbnail: /logo/logo-elastic.svg
usePageBundles: true
summary: |-
  In [a previous post](http://javaetmoi.com/2012/12/parallelisation-de-traitements-batchs-spring-batch/ "Parallelizing batch processing"),
  I presented the solutions implemented on a project to parallelize an indexing batch feeding an enterprise search engine.
  Used to initialize the search index and then resynchronize it daily, the batch integration technique does not, however, make it possible
  to index data on the fly.
  This post tackles precisely that aspect. Indeed, on-the-fly or near real-time indexing was a strong business requirement right from the start.
  Instant search and auto-completion are revolutionizing the traditional search form that takes several seconds to return results.
  But at the cost of searching data that may date from the day before? That was not acceptable! An indexing middleware was the answer.

  ![Architecture of the indexing middleware](/2013/02/architecture-middle-indexation-elasticsearch/architecture-middle-indexation.png)
tags:
  - architecture
  - elasticsearch
  - jms
  - soa
  - spring-framework
  - spring-integration
title: Architecture of an indexing middleware
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/02/architecture-of-an-elasticsearch-indexing-middleware/

---
![Elasticsearch logo:right](/logo/logo-elastic.svg)In
[a previous post](/2012/12/parallelisation-de-traitements-batchs-spring-batch/ "Parallelizing batch processing"),
I presented the solutions implemented on a project to parallelize an indexing batch feeding an enterprise search engine.
Used to initialize the search index and then resynchronize it daily, the batch integration technique does not, however, make it possible
to index data on the fly.
This post tackles precisely that aspect. Indeed, on-the-fly or near real-time indexing was a strong business requirement right from the start.
Instant search and auto-completion are revolutionizing the traditional search form that takes several seconds to return results.
But at the cost of searching data that may date from the day before? That was not acceptable! An indexing middleware was the answer.

## Technical architecture

Integrating a search engine into an information system must blend into the existing technical architecture.
Here are some architecture patterns applied in many companies:

- **High availability**: applications deployed in active / active clusters, spread over N nodes, resilient to failures and downtime
- **Secured data**: non-public data, visibility rules subject to user permissions, DMZ
- **SOA architecture**: many layers (Front Office / Middle Office / Back Office / Master data repositories), loose coupling,
  services exposed through SOAP or REST, asynchronous communication going through an EAI

Based on these rules, here are the additional requirements we were given:

- Search engine installed as a cross-cutting infrastructure of the information system
- Search engine APIs not accessible to source and consumer applications
- Minimal overhead on the business transactions that trigger indexing

To meet them, an indexing engine was developed, acting as a middleware in front of the Elasticsearch search engine.
It was implemented as a Java web application; using a River or a plugin could have been an alternative.
A few advantages of the solution we implemented:

- Industrialized releases on a JEE application server
- Standardized application monitoring
- Releases without interrupting the search services

Communicating with both the business applications and Elasticsearch, this middleware embeds the indexing logic
and handles the search engine's version upgrades along with their API changes.

So that the various systems can notify the indexing middleware that a piece of data has been created / modified / deleted,
a notification component was made available to JEE applications.
This component includes a mechanism that intercepts updates to business objects.

The diagram below shows the orchestration of the on-the-fly indexing process.

![Each update of a business entity involves an atomic indexing operation.](architecture-middle-indexation.png)

The indexing process takes place in 4 steps:

1. **Update action**: aims to create, update or delete one (or more) objects of the business domain;
   this action can be performed by a user (submission of a Struts form, Ajax request) as well as by a web service call (SOAP or REST).
1. **Notifications**: update information whose role is to notify the indexing middleware that it is probably necessary
   to (re)index a document or to delete it from the index. This notification can be of 2 types:

   1. Self-contained: contains the data required for indexing
   1. Minimal: contains the type of the data, its identifier and the nature of the action. In the rest of this post, this is the type of notification
      we will be talking about.
1. **Reading the data**: when a business object is created or modified, the information carried by the self-contained notification makes it possible
   to determine which data is needed to build the Lucene document.
   Depending on the Back Office or master data repository being queried, this data can be retrieved in different ways:
   SOAP, REST, JDBC (database view), JCA / CICS... Several calls may sometimes be necessary to aggregate all the data to index.
1. **Indexing**: building the Lucene document to index, managing versioning and using the Elasticsearch Java API.

## Notification component

Used during the 1st step of the indexing process, a notification component is made available to applications developed in Java
whose technical foundation relies on the Spring framework.
Designed for unobtrusive integration, it provides a handful of Java annotations and is configured in a few lines of XML or Java.

This component is itself broken down into 3 phases:

1. **Intercepting the modifications**
1. **Building the notification**
1. **Publishing to the middleware**

Technically, it relies on various modules of the Spring Framework:

- **AOP**: interception and interpretation of the annotations
- **SpEL**: expressions accepted by the annotations
- **Task**: parallelization of the building and publishing phases with `@Async`
- **OXM**: XML marshalling of the notifications
- **JMS**: publication of the notification to the EAI by means of the `JmsTemplate`

Interception generally takes place at the level of the transactional business services that perform single or bulk updates of business objects.
This way, a piece of data is only indexed once its modifications have taken effect in the source application.
In the event of a crash, any lost notification is made up for by the nightly batch;
using a two-phase commit or a replay mechanism is therefore not necessary.

Here is an example of how the annotations provided by the interception building block are applied to the CustomerService business service:

```java
@Transactional
@DataOperation
public void addPostalAddress(@DataRef(type="Person", id="#{id}") Customer customer, Address address)

@Transactional
@DataOperation(action = DataAction.DELETE)
public void deleteCustomer(@DataId(type="Customer") int id)
```

The _@DataRef_ annotation lets you specify the type of business object and offers the possibility of using the Spring Expression Language
to dynamically retrieve the identifier of the object.

## Interception technique

The interception mechanism could be the subject of a second post all on its own.
Briefly, it relies on a **Spring bean post-processor** that analyzes each Spring bean created by the lightweight container.
Its implementation is inspired by that of Spring Framework post-processors such as `AsyncAnnotationBeanPostProcessor`
and `InfrastructureAdvisorAutoProxyCreator`,
which are responsible for processing the `@Async` and `@Transactional` annotations respectively.

Once the Spring bean has been initialized, the bean post-processor inserts an **AOP proxy** inheriting from the `AdvisedSupport` class.
This step is optional if a proxy has already been put in place by a previous post-processor.
An aspect inheriting from the `AbstractPointcutAdvisor` class is then inserted at the beginning of the proxy's aspect chain.

This `DataOperationAnnotationAdvisor` aspect has 2 components:

1. A **pointcut** targeting the methods annotated with `@DataOperation`
1. An **advice** implementing the `MethodInterceptor` interface and in charge of going through the method signatures
   looking for any `@DataId` and `@DataRef` annotations, handling reentrant calls and nesting, synchronizing with the transaction manager if need be and,
   of course, tracking any change made to the business objects.

The diagram below illustrates how the `DataOperationInterceptor` advice is placed in front of the `customerService` bean:

![Interceptor set up by a Spring bean post-processor](intercepteur-spring-notification.png)

All the business object modifications identified during a transaction are then assembled into a notification that is sent via JMS to the indexing middleware.

Although it introduces an additional coupling, using Spring's AspectJ support would probably have offered a lighter implementation.
Be careful, however, to preserve the order of the interceptors: the `DataOperationInterceptor` must be placed before the `TransactionInterceptor`.

## Indexing middleware

The indexing middleware is nothing more and nothing less than a message engine in charge of reading the notifications,
processing them and handling error cases.

It can be implemented using MDBs, Spring JMS, Apache Camel or even Spring Integration.
The last 2 are of particular interest for this type of message-oriented architecture that calls on many integration techniques:
JMS, SOAP, JDBC, REST, JCA, Elasticsearch...

Whatever the technology, the middleware is broken down into 3 parts, each with its own responsibility:

**1\. Receiving the notifications**

The indexing middleware processes notifications in parallel. Using JMS queues makes it possible to smooth out load peaks.
The horizontal scalability of the middleware is ensured by simply adding a node (an Nth JVM of the application server).
To size the system according to, for example, the volume of a type of business object, different thread pools can be configured.

A notification containing several pieces of update information can be split up; this makes it possible to segment the processing of a composite notification.
Some will use the Message Splitter EIP.
The pieces of update information relating to the same type of business object are then routed to the service dedicated to building the document.
The Message Router EIP can be used here.

```xhtml
<!-- Reading the notifications received on the JMS queue using the Channel Adapter EIP -->
<int-jms:message-driven-channel-adapter destination="inNotificationQueue" channel="notificationChannel" />
```

**2\. Building the document**

The step of building the document to index first requires retrieving the appropriate data. One or more calls to third-party systems are necessary.
In our context, the use of SOAP web services was recommended.
Building the Lucene document is tied to the index mapping previously defined in Elasticsearch,
a mapping that is itself created according to the business needs in terms of search.
Functional knowledge and search engine expertise are both essential and inseparable here.
The skills of [Lucian Precup](https://twitter.com/lucianprecup) in this field are well established.

Part of the Java code can be shared with the batch.

**3\. Indexing the document in Elasticsearch**

The Lucene document is indexed using the Elasticsearch Java API.
So as not to lose notifications in the event of transient errors, the write is performed synchronously.
Elasticsearch versioning allows the daily batch and on-the-fly indexing to coexist.

On the code side, the Elasticsearch client
[`org.elasticsearch.client.Client`](https://github.com/elastic/elasticsearch/blob/v0.20.5/src/main/java/org/elasticsearch/client/Client.java)
is injected into the service in charge of indexing the documents using either a Spring bean factory created for the occasion
or the one provided by [Dadoonet](https://github.com/dadoonet)
in the [spring-elasticsearch project](https://github.com/dadoonet/spring-elasticsearch) hosted on GitHub.
A Spring Integration extension for Elasticsearch could also be worthwhile.

## Conclusion

If I have not lost you along the way during these long explanations, you are probably thinking that the work accomplished is relatively substantial,
whereas it seems simpler and more efficient to index the data directly from the application that owns it.
That would be forgetting that in large companies, separation of concerns, decoupling and security are the rule.
To guarantee performance, the indexing middleware is deployed in the same network zone as the nodes of the Elasticsearch cluster.
On the security side, the firewall guarantees that only the indexing middleware has the right to index data in Elasticsearch.
Finally, implementing the notification component is easier on properly architected applications.
