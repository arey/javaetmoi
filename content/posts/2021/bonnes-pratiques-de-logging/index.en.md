---
author: Antoine Rey
categories:
  - experience-report
date: "2021-01-03T11:44:26+00:00"
toc: true
thumbnail: logo-log-file.png
usePageBundles: true
featured: true
summary: |-
  Publishing an article about logs in 2021 is hardly groundbreaking, I'll grant you that.
  **Logging** is a practice as old as computing itself, or almost.
  It is a **universal practice**, found **whatever the programming language** and whatever the type of application.
  And yet it is barely touched on at university and in engineering schools.
  Devs very often learn to log on the job, depending on their needs and on what is already in place in their application.
  Companies that provide standards and best practices for application logs are also few and far between.

  In this article, I will not explain how to use [SLF4J](http://www.slf4j.org/), [Logback](http://logback.qos.ch/),
  [Log4j 2](https://logging.apache.org/log4j/2.x/) or the controversial
  [Logging API](https://docs.oracle.com/javase/8/docs/technotes/guides/logging/index.html) of the Java language.
  That is a prerequisite many of you already know. Plenty of resources exist on the subject, starting with their official documentation.

  No, **instead I will present the best practices I recommend**, both at the level of an application and of an organization.
  I will also answer the most common questions: **when should you use a given log level?** **what should you put in log messages?**<br>
  True to the name of my blog ("Java & Me"), I will use examples from the Java world. But you can easily transpose these best practices to other technologies.
  And of course, they should be adapted to your context and your needs.

  ![Logging best practices](/2021/01/bonnes-pratiques-de-logging/logo-splunk.jpg)
tags:
  - elasticsearch
  - logback
  - logstash
  - slf4j
  - splunk
title: Logging best practices
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2021/01/logging-best-practices/

---
![Log file icon:left](logo-log-file.png)

Publishing an article about logs in 2021 is hardly groundbreaking, I'll grant you that.
**Logging** is a practice as old as computing itself, or almost.
It is a **universal practice**, found **whatever the programming language** and whatever the type of application.
And yet it is barely touched on at university and in engineering schools.
Devs very often learn to log on the job, depending on their needs and on what is already in place in their application.
Companies that provide standards and best practices for application logs are also few and far between.

In this article, I will not explain how to use [SLF4J](http://www.slf4j.org/), [Logback](http://logback.qos.ch/),
[Log4j 2](https://logging.apache.org/log4j/2.x/) or the controversial
[Logging API](https://docs.oracle.com/javase/8/docs/technotes/guides/logging/index.html) of the Java language.
That is a prerequisite many of you already know. Plenty of resources exist on the subject, starting with their official documentation.

No, **instead I will present the best practices I recommend**, both at the level of an application and of an organization.
I will also answer the most common questions: **when should you use a given log level?** **what should you put in log messages?**  
True to the name of my blog ("Java & Me"), I will use examples from the Java world. But you can easily transpose these best practices to other technologies.
And of course, they should be adapted to your context and your needs.

## Purpose of logs

**Logs** make it possible to **keep a history of the normal and abnormal events** that occur while software, network equipment
or applications are running. In the rest of this article, I will focus on **application logs**,
which are the logs produced by the **business applications** you develop.

Application logs are useful at various points in the life cycle of an application:

1. During **development**, logs complement the **debugger** and help you **understand how an application works**
   by following the thread of execution of various critical functions step by step.
1. During **integration** and **acceptance testing**, they **make it easier to analyze the bugs reported by QA.**
1. Finally, in **operation**, logs can help **diagnose production problems** reported by the user support department or the maintenance team.
   Proactively, you can also configure alerts on error patterns detected in the logs.

## Centralize logs

On a dev workstation, logging to the console or to a file is common. The developer can refer to it at a glance.  
In the other environments, it is advisable to use a centralized log collection system, which indexes the logs and offers a UI and a REST API to search them.
When an incident occurs, this saves you from connecting over SSH to the 15 nodes of your cluster to find the file you are interested in.

![Splunk logo:left](logo-splunk.jpg)  
Over the last ten years or so, many collection systems known as **SIEM** (Security Information and Event Management) have emerged.
**Splunk** is a proprietary system. The Elasticsearch / Logstash - Beats / Kibana (**ELK**) stack is open source.

The logs generated by applications are either sent directly to these systems over the network (with a risk of losing logs if the SIEM is unavailable),
or written temporarily to the file system and then ingested by a collector previously installed on the host.
![Elastic logo:right](logo-elastic.png)  
Log collection is not the preserve of back-end applications.
A **front-end application** based on Angular, for example, can send its logs to the SIEM or to its Backend for Frontend
through a framework such as [NGX Logger](https://www.npmjs.com/package/ngx-logger).

## Standardize log data

At company scale, using a SIEM is recommended. Collecting application logs in a SIEM is made easier by **standardizing** the log **data** and its **format**.

Among the **usual data**, you commonly find the **date and time** of the event, the log **level**, the log **message**,
the **name** of the logger and the **stack trace** in case of an error.  
Other data can enrich these logs and make later searches easier: **login** of the authenticated user, name of the **application**,
name of the **server**, **correlation ID**, name of the **thread**...

From one application to another, it is worth using the **same log pattern** in order to simplify the ingestion of log lines
by a Splunk collector or a Logstash.

To go one step further, I recommend that you **standardize the output format**.
Using **JSON** and **standardized field names** (e.g. _"level"_ for the log level) lets you index your logs directly into Splunk or Elasticsearch indexes,
without any preprocessing and, if you wish, into the same index. Enriching the logs remains possible.  
Java, Python, Node or .NET applications can all adopt the same conventions.

Standardize the field names in a document that both developers and Ops can access (e.g. a wiki or a SharePoint).

In Java, if you use Logback, I recommend the **[Logstash Logback Encoder](https://github.com/logstash/logstash-logback-encoder) project**
to format logs as JSON. Although it was originally designed for Logstash, its JSON encoder is compatible with Splunk.
This project comes with a number of [Standard Fields](https://github.com/logstash/logstash-logback-encoder#standard-fields)
(e.g. _@timestamp, @version, message_); you can rename them and add others.

Here is an example of a log in JSON format:

```json
{
  "@timestamp": "2021-01-10T12:47:41.234+01:00",
  "@version": 1,
  "message": "Contract created id=3d2b6902-d25d-4d98-b260-3733b880c2ea",
  "loggerName": "com.mycompagny.myapp.web.ContractController",
  "threadName": "ajp-/127.0.0.14:8009-1",
  "level": "INFO",
  "levelValue": 20000,
  "httpSessionID": "yYOvS0RKBM5y7NOrJQYAmGwA",
  "req": {
    "method": "POST",
    "remoteHost": "10.152.34.13",
    "requestURI": "/api/v1/contract",
  },
  "user": "jdoe",
  "transactionID": " a94fb8af-6587-4283-a8bf-69ba98d0da72",
  "app": {
    "code": "MYAPP",
    "env": "Production"
  }
}

```

## Why the log level matters

Generating logs has an **impact** on application **performance**, on **network traffic** if a SIEM is used, and on the **disk space** needed to retain them.  
There is a trade-off to be found between log verbosity and disk space: too many logs drown out the important ones and saturate the system
(their retention period is then shorter), while too few logs make the application harder to operate.  
Log levels address this problem. The load does differ from one environment to another: in the dev environment the developer is alone,
whereas in production there may be thousands or millions of users.
**A best practice is to configure log levels differently from one environment to the next.**

In the Java world, the **SLF4J** logging facade offers **5** log **levels**: **TRACE**, **DEBUG**, **INFO, WARN** and **ERROR**.  
The logger outputs all the logs whose level is higher than or equal to the selected level.
For example, if the logger is configured at DEBUG level in the integration environment, DEBUG/INFO/WARN/ERROR logs will be displayed; TRACE logs are ignored.  
Note that the log level can be configured for each logger. A **default level** is set on the **root logger.**  
The **application log level** is the log level of the root Java package of your application (e.g. com.mycompany.myapp).

### Application log level by environment

In production and pre-production, it is advisable to set the **application log level** to INFO.
Logging only WARN and ERROR would hide the preceding logs, which can be useful for interpreting the error.
INFO logs that are too verbose should be lowered to DEBUG. The log level of frameworks such as Spring and Hibernate can also be set to INFO.
The log level of very verbose frameworks is raised to WARN or ERROR (e.g. Atomikos).  
In integration and acceptance testing, the DEBUG level is often relevant.
It saves you from having to restart the application server (e.g. a JBoss) to lower the log level,
or from calling the _/actuator/loggers_ actuator of a Spring Boot application at runtime.  
On a dev workstation, you can alternate between INFO, DEBUG or TRACE depending on what you are working on.

### Types of logs by level

The table below specifies the severity level to use depending on the nature of the event you want to log:

| **Level** | **Usage** | **Examples** |
|---|---|---|
| **TRACE** | Used for fine-grained debugging of the application in verbose mode. In my experience, developers use this level very little, but it could be used more. | - New value of a variable<br>- Result of a conditional evaluation<br>- Execution trace of a loop<br>- Entry / exit of a method |
| **DEBUG** | Used for everyday debugging of the application. The information logged at this level is mostly of interest to the developer. | - Input / output flows (e.g. SQL queries / HTTP requests)<br>- Invalid input data |
| **INFO** | Logs providing contextualized information about how the application generally behaves and how it is used. These logs are intended for the business and the maintenance team. Audit logs are also logged at INFO level. | - Write operations that have a business meaning (e.g. confirming an order, issuing a contract, generating a letter)<br>- Read operations, on a case-by-case basis<br>- Start and end of the main steps of a batch or of a long-running process<br>- Saving and closing files<br>- User login / logout |
| **WARN** | Logs of anomalies that do not destabilize the application and do not require immediate intervention (a business error, for example). Non-blocking problem that does not make the business transaction fail. Avoids spamming the logs with ERROR logs. | - An application setting is missing, but the system provides for this case (a default value is applied, for example) and its operation is not compromised<br>- Login error |
| **ERROR** | Log of an anomaly reporting a significant error that does not, however, compromise the overall operation of the application. This log level means that the current request/service is aborted, and it generally follows a RuntimeException propagating to the top of the call stack. Since the FATAL level does not exist in SLF4J, critical errors that prevent the application from working any further are also logged at ERROR level. | - Dependency temporarily unavailable (e.g. a 503 error returned when calling a REST API)<br>- JDBC error related to an integrity constraint<br>- Unexpected termination of a batch (e.g. file system full) |

## Content of log messages

A log message must be readable, explicit and contain enough information to be usable.
It **must provide contextual information** that a stack trace, for example, cannot give (e.g. a contract number).

Useless log:

```text
Processing failed
```

Usable log:

```text
Processing failed number=123: invalid checksum=23
```

When you cannot structure your logs (by using JSON), it is worth using **key=value pairs**.
A platform like Splunk can automatically detect this pattern and extract the key and its value.

### Data that must not be logged

In accordance with the GDPR and the CNIL (the French data protection authority), the sensitive data listed in the OWASP category
[A3:2017 Sensitive Data Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure) must not appear in logs.

- Passwords
- Personally identifiable information: last name, first name, birth name, social security number
- Bank details: IBAN, bank account details, credit card number
- Location information: postal address, IP address, email
- Health, genetic and biometric data

You can choose between not concatenating them to log messages and masking them with, for example, `****` wildcards.
This second option has a performance cost because it often relies on regexes.  
The Logstash Logback Encoder project offers a mechanism based on the
[MaskingJsonGeneratorDecorator](https://github.com/logstash/logstash-logback-encoder#masking) decorator.
With Logback, you will easily find various examples, such as
[the one proposed by Dhaval Kolapkar](https://medium.com/@kolapkar.dhaval/mask-sensitive-data-in-logs-7e06496e56c1).

Systematically recording REST and SOAP payloads in production is a problem,
because you have to identify the ones that may carry some of this information and mask it.

### Tag your logs

To make log messages easier to search and to give them a business meaning, you can tag them with **hashtags**, as on Twitter.

For example, the **audit trails** requested by the POs in your User Stories can be tagged with the `#audit` hashtag:

```java
LOG.info("Sending order number=" + order.getNumber() + " #audit");
```

Another example is to tag the logs that report performance problems (long calls or queries) with the `#perf` hashtag.

## Other best practices

To finish this post, here are a few other best practices I recommend you adopt:

- **Do not log the same error twice**: as a general rule, do not log the error when the caught exception is propagated (`throw` in a `catch`).
  The exception should be logged at the top of the call stack, generally in a generic exception handler.
- **Relevance of log messages**: an info-level log without contextual information is unusable in production (e.g. "Contract issued").
  The message must be contextualized (e.g. "Contract issued id=123").
- **Relevance of error messages**: when you wrap an exception, the message must provide additional information about the call context
  (e.g. customer number, processing step...)
- **Enabling the logging of SOAP envelopes / REST bodies up to acceptance testing** is handy for replaying the requests that cause trouble.
  Remember to exclude calls containing binary streams (e.g. file downloads).
- **User login**: the login of the user authenticated with a security framework (e.g. Spring Security)
  must systematically be added to the log header / metadata.
  This generally requires specific development (e.g. using a servlet filter, the SLF4J [MDC](http://logback.qos.ch/manual/mdc.html)
  and a Logback _[PatternLayoutEncoder](http://logback.qos.ch/manual/layouts.html)_).
  In the JSON log example above, the login is in the `user` property.
- **Use a correlation ID**: being able to link log lines together is a very valuable feature.
  To implement it, create a correlation ID of type UUID at the start of a business transaction
  and systematically add this UUID to the log metadata (like the login).
  To go further, you can pass this ID from system to system through an HTTP or JMS header
  (e.g. [X-Request-ID](https://doc.scalingo.com/platform/app/x-request-id)).
  In the JSON log example above, this ID is in the `transactionID` property.
- **Changing the log level on the fly**: during a production incident, it is sometimes necessary to lower the log level temporarily
  in order to assess the problem. Changing this log level on the fly, without restarting the application, is often necessary.
  Some technical stacks such as [Spring Boot and its **levels actuator**](https://www.baeldung.com/spring-boot-changing-log-level-at-runtime) make this easy.
  [Spring Boot Admin](https://github.com/codecentric/spring-boot-admin) makes it easier to use. Remember to secure these endpoints.
- **Protect yourself against log forging**: the [log injection](https://owasp.org/www-community/attacks/Log_Injection) vulnerability,
  which consists in adding CRLF characters (\\r\\n) to logged HTTP parameters, is in the 2017 OWASP Top 10 of security vulnerabilities.
  The configuration of your logging framework lets you replace these characters and thus protect yourself against this vulnerability:
  with a Pattern Layout in Log4j 2 or a conversionRule in Logback.
- **Keep log volume under control**: when logs are written to log files, the file system must be sized for the maximum log volume,
  otherwise you could lose logs (no disk space, no more logs).
  To reduce their size, logs can be archived and compressed (an archive of a 10 MB file generally takes up less than 500 KB).
  When logs are indexed in a SIEM, the files then act as buffers. Sizing them properly makes up for any unavailability of the SIEM.
  It is the size of the Elasticsearch or Splunk index that determines how long logs are retained.
- **Configure your IDE** to declare the logger of a class quickly, for example in IntelliJ with a
  [Live Template](https://medium.com/@motlin/intellij-live-templates-ca8082bedc3f).

## Conclusion

In this article, I have presented logging best practices to apply or adapt to your application and your organization.

Having relevant and useful logs takes sustained work. You can rarely get it right the first time. Logs are reworked and refined over several iterations.
Analyzing acceptance testing and production logs lets you improve the existing logs by completing them or adding context.
Production incidents are also a way to check whether your logs are usable and to adjust your aim if need be.

Resources:

- [Le logging](https://www.jmdoudoux.fr/java/dej/chap-logging.htm) (Jean-Michel Doudoux, in French)
- [Comparatif de solutions SIEM : Splunk et ELK](https://maximepiazzola.wordpress.com/2018/01/19/introduction-aux-solutions-siem/)
  (a comparison of SIEM solutions: Splunk and ELK, Maxime Piazzola, in French)
- [Log tagging creates smarter application logs #awesomelogs](https://stackify.com/get-smarter-log-management-with-log-tags/) (Alexandra Altaver)
- [Logging best practices in an app or add-on for Splunk Enterprise](https://dev.splunk.com/enterprise/docs/developapps/addsupport/logging/loggingbestpractices/)
- [Changing the Logging Level at the Runtime for a Spring Boot Application](https://www.baeldung.com/spring-boot-changing-log-level-at-runtime) (Baeldung)
- [Log Forging by CRLF Injection](https://www.srccodes.com/log-forging-by-crlf-log-injection-owasp-security-vulnerability-attacks-crlf) (Abhijit Ghosh)
- [Mask sensitive data in logs](https://medium.com/@kolapkar.dhaval/mask-sensitive-data-in-logs-7e06496e56c1) (Dhaval Kolapkar)
