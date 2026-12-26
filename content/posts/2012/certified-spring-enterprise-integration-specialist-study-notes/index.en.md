---
author: Antoine Rey
categories:
  - spring
date: "2012-09-29T11:18:22+00:00"
toc: true
thumbnail: /logo/logo-spring-framework.svg
usePageBundles: true
summary: |-
  In the space of 8 months, I have earned my second Spring certification. After the Spring Core certification, which I told you about
  in my very [first post](http://javaetmoi.com/en/2012/02/core-spring-3-0-mock-exam-and-feedback/ "Core Spring 3.0 Certification Mock Exam"),
  I had the opportunity to prepare for the Spring Integration Specialist certification.

  As usual with Spring certifications, the
  [official Spring Enterprise Integration training course](http://www.zenika.com/formation_enterprise_integration_avec_spring.html "Enterprise Integration with Spring training course")
  is a prerequisite. Designed by SpringSource and delivered by Zenika, this course covers many topics
  based on Spring Framework 3 and various projects from the Spring portfolio:

tags:
  - certification
  - jms
  - jta
  - rest
  - rmi
  - spring-batch
  - spring-framework
  - spring-integration
  - springsource
  - transaction
  - web-services
  - xml
title: Certified Spring Enterprise Integration Specialist Study Notes
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2012/09/spring-enterprise-integration-specialist-certification-study-notes/

---
In the space of 8 months, I have earned my second Spring certification. After the Spring Core certification, which I told you about
in my very [first post](/en/2012/02/core-spring-3-0-mock-exam-and-feedback/ "Core Spring 3.0 Certification Mock Exam"),
I had the opportunity to prepare for the Spring Integration Specialist certification.

[![Spring Enterprise Integration Specialist certification badge](CertifiedSpring_EnterpriseIntegrationSpecialist.png)](CertifiedSpring_EnterpriseIntegrationSpecialist.png)
As usual with Spring certifications, the
[official Spring Enterprise Integration training course](http://www.zenika.com/formation_enterprise_integration_avec_spring.html "Enterprise Integration with Spring training course")
is a prerequisite. Designed by SpringSource and delivered by Zenika, this course covers many topics
based on Spring Framework 3 and various projects from the Spring portfolio:

- Multi-threading and scheduling
- Spring Remoting
- Spring Web Service 2.0 (security in the appendix)
- REST with Spring MVC
- Spring JMS
- Local and distributed transactions (JTA and XA)
- Spring Batch 2.1
- Spring Integration 2.0

At the end of these 4 days, I left with the
[Spring Batch in Action book](http://www.amazon.fr/gp/product/1935182951?ie=UTF8&tag=zenika-21&linkCode=as2&camp=1642&creative=6746&creativeASIN=1935182951 "Overview and purchase of the Spring Batch in Action book")
(generously given to us by our trainer Arnaud, co-author of the book) and some homework.

To prepare, following the example of
[Jeanne Boyarsky's Spring 3.X Certification Study Notes](http://www.javaranch.com/jeanne/Spring_3_Certification_Study_Notes.pdf),
I wrote some study notes, much more convenient to carry around than the booklet received during the course.
Today, I would like to share them with you.

## About the study notes

These notes go one by one through all the questions covered in
the _Enterprise Integration with Spring 1.x Certification Study Guide_ made available by SpringSource.
I tried to answer them using the course material, the various reference manuals and the source code.

With regard to the course, when it seemed to me that some important points had not been covered,
I added questions/answers, which you can spot by their italic font.
You will find these notes in 2 forms:

- a **PDF file**: [spring-integration-specialist-certification-study-notes-antoine.pdf](spring-integration-specialist-certification-study-notes-antoine.pdf)
  (in French)
- an **online HTML version**, published below in this post:

## Remoting

### Overview

**The concepts offered by Spring Remoting, on both the server and the client side**

Remoting => synchronous call of remote methods

Server side: the concept of Exporter, which exposes a Spring bean (POJO) remotely.

Client side: a ProxyFactoryBean in charge of dynamically creating a proxy that hides the remote calls
and handles the technical plumbing (connection, exceptions...)

**The benefits of Spring Remoting compared with traditional remote method invocation techniques**

1. Loose coupling with the remote access technology: checked exceptions are wrapped by Spring,
1. There is no longer any need to extend technical interfaces (e.g. Remote),
1. Business services can be exposed directly without changing the code,
1. Spring takes care of the registration in the registry (RMI) or of exposing the service as an endpoint (http).
1. No coupling with the remoting technology used.
1. The protocol can be changed with a simple configuration change

**The remoting protocols supported by Spring**

- RMI(-IIOP)
- HTTPInvoker: Spring's proprietary exchange protocol for serializing Java objects over HTTP
- Hessian: HTTP-based binary protocol designed by Caucho
- Burlap: XML alternative to Hessian
- JAX-RPC: replaced by JAX-WS since Java EE 5 / Java 6
- Stateless EJBs

### RMI-based Spring Remoting

**In what way is RMI remoting with Spring less invasive than native RMI?**

Server side:

- Exposure of POJO services (RmiServiceExporter)
- The interfaces of the exposed services no longer have to extend java.rmi.Remote
- The binding in the RMI registry is done automatically by Spring

Client side:

- Spring converts the checked java.rmi.RemoteException exceptions into unchecked (runtime) exceptions of type RemoteAccessException
- No more need for an RMI stub: Spring dynamically generates the proxy (RmiProxyFactoryBean).

Warning: the classes exchanged must still implement the Serializable interface

### Spring HTTP Invoker

**How do the client and the server interact with each other?**

Proprietary protocol using Java serialization for the input and output parameters.

The method invocation is done with an HTTP POST.

Choice between the JDK API and Apache Commons HttpClient.

**_How do you expose a service over HTTP?_**

1. Declare the Spring bean of the service to expose
1. Export the bean using the HttpInvokerServiceExporter

   ```xhtml
   <bean name="/monservice" class="o.s.r.h.HttpInvokerServiceExporter" …/>
   ```

1. Use the Spring MVC DispatcherServlet or declare one servlet per exported service in the web.xml

## Spring Web Service

### Overview

**Differences between Web Services and Remoting or Messaging**

Loose technological coupling. A document-oriented service contract is defined between the consumers and the service provider.

Being based on XML, web services are interoperable with platforms other than Java: .NET, C++, Ruby, PHP...

### Spring Web Services

**The approach supported by Spring-WS for building web services**

Spring WS only allows the contract-first approach.

You have to start by writing the XSD or the WSDL (rather than annotating methods).
The schema describes the messages exchanged in the body of the SOAP request.

Tools can be used to generate an XSD from sample XML messages; this XSD often needs some touching up,
here again with the help of tools (Trang, XML Spy)

Spring WS is able to dynamically generate the WSDL from the XSD.

**The Object-to-XML frameworks supported by Spring OXM**

To manipulate SOAP requests, Spring WS offers several techniques:

- Low level, by parsing the XML with XML APIs: JDOM, XOM, Dom4J, TrAX, W3C DOM
- Using Object / XML marshalling (OXM)
- With XPath binding

Spring OXM supports: JAXB 2 (Java standard), Castor XML, XMLBeans, XStream, JiBX.

The marshaller can be declared manually:

```xhtml
<oxm:jaxb2-marshaller id="marshaller" contextPath="com.myapp.ws.dto"/>
```

Spring WS lets you declare all the infrastructure beans (including the JAXB2 marshaller) with the tag:

```xhtml
<ws:annotation-driven />
```

**The various strategies supported to map a request to an Endpoint**

In Spring WS jargon, an Endpoint is the business code that processes the SOAP messages.

On the server side, the entry point of a SOAP request is the MessageDispatcher.
It calls the EndpointMapping to determine which Endpoint must be invoked.
The call to the Endpoint is indirect: it goes through an Endpoint Adapter which handles, for example, the XML unmarshalling.

To determine which method of which Endpoint to invoke, Spring WS can use several strategies:

- Name of the root tag of the SOAP message body (Payload)
- SOAPAction transport header
- WS-Addressing (based on the SOAP headers Action, ReplyTo and To)
- XPath

**Among these strategies, how exactly does @PayloadRoot work?**

The @PayloadRoot annotation maps the root tag of the SOAP request body (the Payload) to a method of a bean annotated with @Endpoint.
The name of the root tag and its namespace must be specified.

Combined with the @ResponsePayload and @RequestPayload annotations,
it handles the unmarshalling of the input parameters and the XML marshalling of the output parameter.

Requires the PayloadRootAnnotationMethodEndpointMapping bean to be registered.

```xhtml
@PayloadRoot(localPart="helloRequest", namespace="http://myapp.com/schemas/hello")
public @ResponsePayload Hello sayHello(@RequestPayload Personne personne)
```

**The features offered by the WebServiceTemplate**

Simplifies calling web services

Makes it easier to send requests and receive responses

Works directly with the payload of the SOAP messages

Supports marshalling / unmarshalling

Callback method mechanism for low-level calls (e.g. access to the SOAP headers).

Extensible by adding interceptors, which make it possible, for example, to validate the SOAP response against the XSD

Exception handling is provided by the SoapFaultMessageResolver, which wraps the errors in a SoapFaultClientException.
You can provide your own resolver.

Several protocols can be used: HTTP, Mail, JMS, XMPP

Usage example:

```xhtml
Hello hello = (Hello) webServiceTemplate.marshalSendAndReceive(personne);
```

### Web Services Security

**The implementations underlying WS-Security supported by Spring-WS**

Securing web services in terms of signature, authentication and encryption is implemented with interceptors.

- XwsSecurityInterceptor, based on Sun's XML and Web Services Security (XWSS) package.
  Prerequisites: the Sun/Oracle JDK and Sun's SAAJ reference implementation. Requires a security policy file to operate.
- Wss4jSecurityInterceptor for the integration of Apache WSS4J, which implements the standards:
  - SOAP Message Security 1.0 (OASIS)
  - Username Token profile 1.0
  - X.509 Token Profile 1.0

**How does Spring WS support key stores so that WS-Security can use them?**

Most cryptographic operations require a standard java.security.KeyStore. The keystore stores 3 types of items:

1. Private keys: used by WS-Security to sign and decrypt
1. Symmetric keys (or secret keys): client and server store the same key. It is used both to encrypt and to decrypt.
1. Trusted certificates (X509). WS-Security uses them to validate certificates, verify the signature and the encryption.

The various XWSS classes of Spring WS reference a keystore bean that can be created with the KeyStoreFactoryBean factory.
This factory has 2 properties: the path to the keystore (e.g. classpath:truststore.jks or keystore.jks) and the keystore password.

Xwss relies on a KeyStoreCallbackHandler referencing the bean of one of the keystores (the keystore depends on the type of operation).

To manage certificates, WSS4J uses a keystore whose file is referenced by the CryptoFactoryBean class.

## RESTful services with Spring-MVC

### Overview

**The principles of REST**

Architectural style based on http

HTTP is used as an application protocol and not as a mere transport layer as with SOAP.

5 main concepts:

1. Resources identifiable by their URI (everything is a resource, e.g. a business entity)
1. A uniform interface for accessing resources: only a few verbs (operations):
   - GET: gives read-only access to the representation of a resource. No side effects.
     Client-side caching is possible (ETag or Last-Modified headers => code 304 Not Modified)
   - HEAD: similar to a GET, with no body. Caching is possible.
   - POST: creates a new resource. Non-idempotent operation.
   - PUT: updates a resource or creates a resource identified by its URI (e.g. PUT /person/123). Idempotent.
   - DELETE: deletes a resource. Idempotent.
1. A resource can have several representations (text/html, image/png).
   The Accept and Content-Type headers are used to tell the server which representation the client can interpret.
1. A conversation is stateless: the server does not maintain any state. The client can keep a state using http links. Scalable architecture.
1. Hypermedia: a resource contains links

Idempotence: an operation that keeps the same state after one or more invocations

Security is possible with HTTP Basic or Digest + SSL. XML-DSIG and XML-Encryption can be used

REST must be ruled out for long transactions.

### REST support in Spring-MVC

**Spring-MVC is an alternative to JAX-RS, not an implementation**

JAX-RS is a standard: Java API for RESTful Web Services (JSR-311).

Jersey and CXF are implementations of it. These frameworks support Spring.

JAX-RS annotations: @Path, @GET, @POST, @Produces, @PathParam

JAX-RS 1.0 is confined to the server side.

Spring MVC provides REST support that differs from JAX-RS:

- Uses the Spring MVC annotations: @RequestMapping, @PathVariable
- Lets you define URI templates: "/client/{id}" like JAX-RS
- Lets you declare the HTTP response code with an annotation. Example of a 204 code: @ResponseStatus(HttpStatus.NO\_CONTENT)
- Handles content negotiation
- Lets you query REST services from the client side with the RestTemplate

**The @RequestMapping annotation, including support for URI templates**

The @RequestMapping annotation maps an HTTP request to a class and a method.

Some properties:

- value: path supporting the ant style (e.g. "/myPath/\*.do"), which can be templated with {}.
  The extracted value is converted and passed as a method parameter (using @PathVariable).
  The default regex of the template \[^\\.\]\* can be redefined (e.g. /hotels/{hotel:\\d+})
- method: HTTP verb to map
- params: HTTP request parameters to map. Examples: myParam=myValue, myParam!=myValue, myParam or !myParam
- headers: HTTP headers to map to this class / method.

**The @RequestBody and @ResponseBody annotations**

Used with POST or PUT requests, @RequestBody annotates a method parameter.
Spring MVC converts the request body to the type of the parameter. It relies on the Content-Type header.

Placed on a method, @ResponseBody tells Spring MVC to convert the output parameter
according to the Accept header of the request (HTML, XML, JSON)

**The features offered by the RestTemplate**

The RestTemplate is used to call RESTful services.

- Supports URI templates
- Automatic detection of the frameworks available in the classpath, ROME (Atom, RSS), Jackson, JAXB2, in order to register the converters
- Direct access to the body of requests and responses
- Lets you use an HttpEntity modeling an http request / response with its body and headers

Some methods:

- `getForObject(String url, Class<T> responseType, Object... urlVariables)`
- `delete(String url, Object... urlVariables)`
- `postForLocation(String url, Object request, Object... urlVariables)`
- `put(String url, Object request, Object... urlVariables)`

The RestTemplate can be configured to rely on Apache Commons HTTP.

To use it, just instantiate it: new RestTemplate(), or declare it as a Spring bean.

## JMS with Spring

### Overview

**How can Spring JMS-based applications obtain their JMS resources?**

2 scenarios: the application server provides the JMS resources (ConnectionFactory and Queue)
or the application interfaces directly with the JMS provider.

Spring can therefore access JMS resources in 2 ways:

1. By obtaining them from the Java EE container via a JNDI lookup

   ```xhtml
   <jee:jndi-lookup id="connectionFactory" jndi-name="jms/QueueCF"/>
   ```

1. By declaring a standalone JMS provider:

   ```xhtml
     <bean id="connectionFactory" class="o.a.a.ActiveMQConnectionFactory">
         <property name="brokerURL" value="tcp://localhost:4444"/>
    </bean>
   ```

**The features offered by Spring's JMS listener container, including the use of the MessageListenerAdapter
through the 'method' attribute of the `<jms:listener/>` element**

An alternative to MDBs, which require an EJB container, Spring's JMS listener containers let you receive messages asynchronously.

2 containers are offered:

1. SimpleMessageListenerContainer: low-level approach since the JMS API has to be used. Fixed number of JMS sessions
1. DefaultMessageListenerContainer: support for transactions, dynamic scaling, support for work managers

The jms namespace simplifies the declaration of a container holding a list of JMS listeners:

```xhtml
<jms:listener-container connection-factory="jmsCF">
       <jms:listener destination="queue.order" ref="orderListener"/>
</jms:listener-container>
```

In this example, the orderListener bean must implement MessageListener or SessionAwareMessageListener.
Messages can be filtered using a JMS selector.
The `<jms:listener-container>` element is highly configurable:
task-executor, message-converter, concurrency, transaction-manager, acknowledge, cache...

Transparent when using the jms namespace, the MessageListenerAdapter class lets you declare any class as a Message Driven POJO (MDP):

```xhtml
<jms:listener destination="queue.order" ref="orderService" method="placeOrder"/>
```

A MessageConverter is in charge of converting the JMS message into the input parameter of the placeOrder method.

When the MDP method returns a parameter, the listener can be configured with the response-destination attribute
to convert it into a JMS message and put it in a response queue.

**The features offered by the JmsTemplate**

The JmsTemplate simplifies the use of the JMS 1 API:

- Less redundant technical code
- Robust error handling
- Wrapping of the explicit JMSExceptions in unchecked (runtime) exceptions
- Transparent management of JMS resources
- Reuse of JMS sessions and connections thanks to the CachingConnectionFactory acting as a pool (to be configured)
- Implicit conversion of objects into messages (e.g. String into TextMessage) and the possibility of defining your own MessageConverter,
  for example to handle XML marshalling
- Dynamic selection of the destination to which the message is sent.
  The DynamicDestinationResolver is used by default, and JndiDestinationResolver can be implemented
- Synchronous message reception (receiveXXX() methods). Blocking call, with the possibility of specifying a timeout.
- Simplified message sending (convertAndSend(destination, message) methods).
  Callbacks are used for advanced usage that requires manipulating the JMS API:
  MessagePostProcessor, MessageCreator, ProducerCallback, SessionCallback.

  ```xhtml
  jmsTemplate.execute(new SessionCallback() {
        public Object doInJms(Session session) throws JMSException { ...  } });
  ```

## Transactions

### Local JMS transactions with Spring

**How do you enable local JMS transactions when using Spring's JMS listener container?**

Spring's JMS listener container lets you use one of the 3 JMS acknowledgment modes or a local transaction.

```xhtml
<jms:listener-container acknowledge="transacted">
```

- transacted: transaction that applies only to the JMS resource. The transaction starts when the message is received.
- auto: as soon as the JMS message is received, it is acknowledged (removed) from the queue.
  If processing fails, the JMS broker is therefore unable to redeliver the message. One-by-one operation that can be slower than other modes.
- client: the client application is responsible for acknowledging the JMS message.
  The Message.acknowledge() method can be called after several messages have been processed in the same JMS Session.
  In case of an error, the broker is asked to redeliver the messages by calling Session.recover().
  The client may therefore have to process duplicates.
  In Spring's listener container, this acknowledgment is automatic after the listener has executed successfully.
- dups-ok: the JMS driver acknowledges the messages in lazy mode, which allows it to perform optimizations.
  The system must be able to handle duplicate JMS messages.

**How is a local JMS transaction made available to the JmsTemplate?**

Used in a listener in "transacted" mode, the JmsTemplate uses the same JMS session
and therefore participates in the transaction initiated by the listener.

When declaring a JmsTemplate, you can specify the default transactional mode through the sessionTransacted and sessionAcknowledgeMode properties.
These parameters are ignored when an active JMS Session is already in progress.
Internally, JmsTemplate calls the ConnectionFactoryUtils.doGetTransactionalSession(...) method to reuse the current session.

**How does Spring try to synchronize a local JMS transaction and a local database transaction?**

Spring applies the so-called "best effort" strategy:

1. Database commits come before JMS commits
   - Ensures that no message is lost
   - Causes duplicate messages when the JMS commit fails
1. Synchronization system that brings the database and JMS commits as close together as possible

Only XA distributed transactions provide a 100% guaranteed synchronization.

**The feature offered by the JmsTransactionManager**

The JmsTransactionManager binds to the current thread a JMS Connection/Session pair obtained from the ConnectionFactory.

The JmsTemplate auto-detects a Session bound to the thread and automatically participates in it.

The JmsTransactionManager lets you use a CachingConnectionFactory, which uses a single JMS Connection for all its accesses (performance gains).
All the Sessions belong to the same Connection.

### Using JTA and two-phase commits with Spring

**What does JTA guarantee, unlike local transactions?**

More than JTA, it is the use of XA that:

- Guarantees the ACIDity of distributed / global transactions over several resources
- Coordinates commits over several resources
- Rules out any processing of duplicate messages: messages are delivered once and only once.

**How do you switch from a local transaction to a global JTA transaction?**

The switch is done by reconfiguration. The code does not change.

The JmsTransactionManager has to be replaced with the JtaTransactionManager (or one of its subclasses specific to application servers).
Both implement PlatformTransactionManager.

JtaTransactionManager does not implement JTA but lets you integrate a third-party JTA transaction manager.

Using the `<tx:jta-transaction-manager />` tag further simplifies the declaration of the JTA transaction manager.

The JMS listener container must be configured with a JTA transaction manager:

```xhtml
<jms:listener-container transaction-manager="jtaTransactionManager"/>
```

Third-party frameworks such as Hibernate must be configured specifically for JTA.

**Where can you get a JTA transaction manager from?**

When the application is deployed in a Java EE server, Spring obtains the server's JTA transaction manager through a JNDI lookup.

The `<tx:jta-transaction-manager />` declaration tells Spring to detect the application server
and to create the transactionManager Spring bean with the best transaction manager (the one most specific to the application server).

Each XA transactional resource (dataSource, JMS connectionFactory) can be obtained with a `<jee:jndi-lookup ... />`

For standalone applications, you need to manually define a transactionManager bean
and to specify its 2 properties, transactionManager and userTransaction, using a JTA implementation such as Atomikos.

## Batch processing with Spring Batch

### Overview

**The main concepts: Job, Step, Job Instance, Job Execution, Step Execution...**

- Job: entity encapsulating all the processing of a batch
- Step: a batch is made up of successive steps
- Job Instance = Job + Job Parameters: logical execution of a Job. Can be restarted after an error
- Job Execution: physical attempt to execute a Job Instance
- Step Execution: physical attempt to execute a step
- JobLauncher: interface used to launch a Job with a set of Job Parameters.

**The interfaces typically used to implement chunk-oriented Steps**

Generally, chunk processing relies on an ItemReader, an ItemProcessor (optional) and an ItemWriter.

Spring Batch provides several implementations that are ready to use with simple XML configuration:

- JDBC (cursor and paging), JPA, iBatis, Hibernate, stored procedure
- Flat files (CSV or fixed length)
- XML files (based on StAX)
- JMS

**How and where can states be persisted?**

The JobRepository interface provides a persistence mechanism offering CRUD operations for the JobLauncher, the Jobs and the Steps.
Persists the execution status of the jobs.

Spring Batch offers 2 implementations: in-memory (Map) or relational database.

The batch namespace lets you declare a repository:

```xhtml
<batch:job-repository id="jobRepository" />
```

The application code and the stateful readers / writers can persist data using the ExecutionContext.
Useful for monitoring, restarting after an error and passing states from one step to another.

The Job ExecutionContext is committed at the end of each Step.

The Step ExecutionContext is committed at the end of each chunk.

The StepExecutionListener listener and the @BeforeStep annotation give access to the execution context and let you read / write data:

```xhtml
int position = executionContext.getInt("position", 0) ;
executionContext.put("position", position) ;
```

Intended for ItemReaders and ItemWriters, the ItemStream interface defines a contract for saving / restoring states in case of an error.

The open() and update() methods take an ExecutionContext as a parameter

**What is a job parameter and how is it used?**

Parameters passed to execute a job (e.g. a file name, today's date).
Unique for each Job Instance (JobInstanceAlreadyCompleteException exception)

To make each Job Instance unique, you can use the JobParametersIncrementer.

When running a batch with the CommandLineJobRunner, you can pass the parameters using the key(type)=value syntax
with type = string, date or long (e.g. schedule.date(date)=2012/07/26)

Within step-scoped beans, a SpEL expression can be used to access the value of a parameter (e.g. #{jobParameters\['input.file.name'\]})

**What is a FieldSetMapper and what is it for?**

The FieldSetMapper is used by the FlatFileItemReader: it maps a line of a flat file to a domain object.

The reader starts by breaking a line down into tokens,
then it calls the `T mapFieldSet(FieldSet fieldSet) throws BindException;` method of `FieldSetMapper<T>` to parse the data.

A FieldSet is the equivalent of the JDBC ResultSet.
It gives access to the fields of a flat file line by their names or their indexes, in a strongly typed way (e.g. int readInt(String name))

Spring Batch provides 3 implementations of FieldSetMapper:

1. PassThroughFieldSetMapper: returns the FieldSet as is
1. BeanWrapperFieldSetMapper: uses introspection, based on the names of the bean properties and the names of the FieldSet fields.
1. ArrayFieldSetMapper: returns the values of the FieldSet as an array of Strings.

## Spring Integration (SI)

### Overview

**The main concepts (Messages, Channels, Endpoint types)**

**Pay particular attention to the different types of Endpoints and how they are used.**

Makes it possible to implement an event-driven architecture (Message API)

Encourages loose coupling and separation of concerns (e.g. parsing vs business processing)

Main characteristics of a Message:

- has a body (payload) and optional headers (MessageHeaders)
- is immutable
- has a unique identifier

Endpoints connect the application code to Spring Integration's messaging system, in a non-invasive way.

Channels connect Endpoints. They contribute to loose coupling.
By default, a Channel is in memory (a simple bean), but Channels can be persisted via JMS or JDBC.

Different types of Endpoints:

1. **Filter**: decides whether or not to let a message through to the output channel.
   By default, a filtered message is dropped.
   Other possible configuration: throwing an exception (throw-exception-on-rejection attribute) or routing the message to a discard-channel.
   Usage example: when several consumers are subscribed to a pub-sub channel,
   this endpoint makes it possible to filter the messages to process according to very specific criteria.

   ```xhtml
   <filter input-channel="input" output-channel="output"
                                  ref="filterBean" method="filter" />
   ```

1. **Router**: dynamically decides to which channel(s) a message must be sent.
   The decision is generally based on the headers or the content. A SpEL expression can also be used.
   Some implementations are available: RecipientListRouter, HeaderValueRouter

   ```xhtml
   <router input-channel="input" ref="routerBean" method="route" />
   ```

1. **Splitter**: splits a message into several messages. Typically, this makes it possible to segment the processing of a "composite" payload.
   So that the messages can be grouped back together, the splitter specifies in the headers:
   CORRELATION\_ID (by default from the MESSAGE\_ID), SEQUENCE\_SIZE and SEQUENCE\_NUMBER

   ```xhtml
   <splitter input-channel="input" output-channel="output"
             ref="splitterBean" method="split" />
   ```

1. **Aggregator**: recombines several messages into a single one.
   An aggregator must be able to identify the messages of the same batch (Correlation strategy)
   and to know whether it has received all the messages of that batch (Release strategy). This stateful endpoint relies on a MessageStore.
   By default, Aggregator and Splitter work together.

   ```xhtml
   <aggregator input-channel="input" output-channel="output"
              ref="agregatorBean" correlation-strategy="correlationBean"
              release-strategy-expression="#this.size() gt 10"/>
   ```

1. **Service Activator**: generic endpoint for connecting a (business) service to SI's messaging system.
   A service operation is invoked to process the message received on the input-channel.
   The service response is wrapped in a message sent to the output-channel or the replyChannel.
   No message is returned in response to methods returning void or null.
   Equivalent to using an `<outbound-channel-adapter>`. The requires-reply="true" flag makes it throw an exception.
   When declaring a Service Activator, there is no need to specify the method to call
   if the service contains only one public method or if a method is annotated with @ServiceActivator.

   ```xhtml
   <service-activator input-channel="input"
                      ref="someService" method="someMethod"/>
   ```

1. **Transformer**: variant of the Service Activator dedicated to converting the payload and/or enriching the payload or the header.
   Usage examples: Object -> JSON, XML -> Object, Map -> Object

   ```xhtml
   <transformer input-channel="input" output-channel="output"
                ref="transformerBean" method="transform" />
   ```

1. **Channel Adapter**: connects a Message Channel with external systems or transport services. There are 2 types of Channel Adapter:
   inbound for messages entering the application (mails, soap, file => messages)
   and outbound for outgoing messages (messages => mail, jms, rest). A Channel Adapter is unidirectional (one-way).

   ```xhtml
   <int-file:inbound-channel-adapter id="filesIn"
             channel="incomingFiles" directory="file:C:/inputFiles" />
   <int-jdbc:outbound-channel-adapter query="insert into event (id, name)
             values (:headers[id], :payload[name])"
             data-source="dataSource"
             channel="input" />
   ```

**_What are Gateways used for?_**

The main purpose of a Gateway is to hide the messaging API provided by SI.
The application code then works only with interfaces. The Gateway acts as a proxy.

An inbound Gateway brings messages into the application and waits for the response.
An outbound Gateway calls an external system and returns the response to the application (as a Message).

```xhtml
<int:gateway id="cafeService"
            service-interface="org.cafetaria.ICafeService"
            default-request-channel="request"
            default-reply-channel="reply" />
```

The default-reply-channel attribute is optional. In that case, SI creates a temporary, single-use Channel.

**How do you create new Messages programmatically?**

The MessageBuilder class can be used to create messages programmatically:

```xhtml
Message<String> msg = MessageBuilder.withPayload("test")
                   .setHeader("foo", "bar").build();
```

You can also call the message constructor with a new GenericMessage(payload, headers);

Once instantiated, a message is immutable.

Each message has a unique identifier (UUID.randomUUID())

The header is a simple `Map<String, Object>`

**Using Chains and Bridges**

Chains make it possible to lighten the configuration of endpoints that work one after the other
(output message of one = input message of the next).

The Chain specifies an input-channel and an output-channel (optional),
and all the endpoints declared inside it no longer have to worry about which Channel to work on.

```xhtml
<chain input-channel="input" output-channel="output">
    <filter ref="someSelector"/>
    <header-enricher>
         <header name="foo" value="bar"/>
    </header-enricher>
    <service-activator ref="someService" method="someMethod"/>
</chain>
```

All the chained Endpoints are linked with DirectChannels.
When the last Endpoint returns a value, an output-channel or a replyChannel must be specified.

Bridges connect 2 Message Channels or 2 Channel Adapters.
For example, they can connect a PollableChannel to a SubscribableChannel. Using a poller sets the pace of the messages.

```xhtml
<bridge input-channel="input" output-channel="output">
    <poller max-messages-per-poll="5" fixed-rate="200"/>
</bridge>
```

**_Channel interceptors, with the Wire Tap pattern as a usage example_**

Interceptors can be placed individually on each Channel or globally
(a pattern can be used to select the channels to which they apply).

Implemented with an interceptor, the Wire Tap EIP pattern copies the messages put in the intercepted Channel to another Channel.
Particularly useful for debugging and monitoring, it is often used together with the logging channel adapter.

SI lets you configure a Wire Tap in a cross-cutting (global) way.

### Synchronous vs asynchronous message processing

**The different types of Channel and how each one should be used**

Two main families of Channel:

1. Point-to-Point: a single consumer
   - DirectChannel: blocking send, synchronous, received in the same thread.
     Several subscribers are possible in failover or load-balancer mode (configuration of a dispatcher).
   - ExecutorChannel: non-blocking send, asynchronous, messages are consumed by a single thread
   - QueueChannel: non-blocking send, asynchronous, FIFO queue, received in one (or more) separate thread(s)
     based on a polling mechanism (implements PollableChannel). Specialized queues: PriorityChannel (priority header),
     Rendezvous Channel (exception: the sender is blocked until the message is received)
1. Publish-Subscribe: several consumers (similar to JMS topics)
   - Sequential calls in the same thread (synchronous)
   - Or a TaskExecutor can be used to parallelize the notifications (asynchronous)

**The possible side effects, for example on transactions and security**

Adding an Executor to a DirectChannel or a PublishSubscribeChannel introduces asynchrony.
Synchronous => comparable to method calls:

- Transactional and security contexts available (ThreadLocal)
- Exceptions are naturally returned to the caller (but wrapped)
- Low overhead
- Not scalable

Asynchronous:

- The receivers get the message in another thread
- The security and transaction contexts are lost
- Exceptions are not always propagated to the caller
- Unknown message processing time. It is nevertheless possible to wait for the response message

One line of configuration is enough to switch from synchronous to asynchronous mode:

1. `<queue capacity="5"/>` on the channels
1. Reference to a task-executor on the publish-subscribe-channel elements

**The need for active polling and how to configure it**

Polling is necessary to trigger the consumption of messages put in a PollableChannel (Channels are passive)

By default, a single thread does the polling, but a TaskExecutor can be used.

You can define a poller that will be used by default to read the messages put in the PollableChannels:

```xhtml
<poller default="true" task-executor="pool" fixed-delay="200" />
```

Each Endpoint can redefine a poller:

```xhtml
<service-activator …>
    <poller task-executor="otherpool" fixed-rate="500" />
</service-activator>
```

Pollers can be declared as transactional so that the processing of a message is atomic. 2 preconditions:

1. The processing must be handled by a single thread
1. The transaction encompasses the call to the receive() method of the PollableChannel

```xhtml
<service-activator …>
    <poller fixed-rate="500">
         <transactional />
    </poller>
</service-activator>
```

### Advanced mechanisms

**Dispatching point-to-point messages**

Point-to-point Channels (e.g. DirectChannel) can have several subscribers.
By default, SI uses the round-robin algorithm to distribute the messages in turn among the subscribers.
When an exception is thrown, it calls the next subscriber. This behavior is configurable:

```xhtml
<channel id="input">
    <dispatcher failover="true" load-balancer="none"/>
</channel>
```

When load balancing is disabled, the subscribers are always called in the same order,
which makes it possible to have a first subscriber for the nominal case and a second one for the degraded mode.

Dispatching can also be asynchronous. The sender is then not blocked.
However, the subscribers are called in another thread, the same one for all of them.

**XML support?**

XPath (splitting, transforming, routing, header enricher, filtering), XSLT (transformation),
OXM (JAXB 2, JiBX, XMLBeans, XStream, Castor), validation filters
