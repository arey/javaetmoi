---
author: Antoine Rey
categories:
  - experience-report
thumbnail: logback-logo-v2.png
usePageBundles: true
date: "2018-03-30T17:01:59+00:00"
toc: true
summary: |-
  To **standardize** the **Logback configuration** of the web applications I work on, I recently needed to program Logback
  through its **Java API** rather than with the Joran XML syntax.
  Less common than the traditional **`logback.xml`**, configuring Logback in code opens up more possibilities, if only because it is dynamic.

  In the past, I had already used the Logback API in unit tests to change the log level of loggers dynamically.
  This time, I used it to declare the various appenders and configure the entire **application logging infrastructure**:

  - Enable the Console appender on developer workstations only (so that in production, logs are not duplicated in the JBoss server.log file)
  - Factor out the logging policy of the various file appenders (troubleshooting, overview, soap...)
  - Collect various pieces of application information (e.g. JVM name, application, environment name, login of the authenticated user)
    for the log collector (Logstash or Splunk)
  - Expose access to the loggers through a REST API

  The logging configuration can still be customized through an external properties file.
  Settings may differ from one deployment environment to another (e.g. the path of the log directory).
  The Logback configuration also remains extensible by including an XML file in Joran format.

  In this article, I will show you a few simplified code snippets that use the Logback Java API.

  ![logback-logo](/2018/03/configurez-logback-en-java/logback-logo.jpg)
tags:
  - logback
title: Configure Logback in Java
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2018/03/configure-logback-in-java/

---
[![Logback logo:left](logback-logo.jpg)](logback-logo.jpg)

To **standardize** the **Logback configuration** of the web applications I work on, I recently needed to program Logback
through its **Java API** rather than with the Joran XML syntax.
Less common than the traditional `logback.xml`, configuring Logback in code opens up more possibilities, if only because it is dynamic.

In the past, I had already used the Logback API in unit tests to change the log level of loggers dynamically.
This time, I used it to declare the various appenders and configure the entire **application logging infrastructure**:

- Enable the Console appender on developer workstations only (so that in production, logs are not duplicated in the JBoss `server.log` file)
- Factor out the logging policy of the various file appenders (troubleshooting, overview, soap...)
- Collect various pieces of application information (e.g. JVM name, application, environment name, login of the authenticated user)
  for the log collector (Logstash or Splunk)
- Expose access to the loggers through a REST API

The logging configuration can still be customized through an external properties file.
Settings may differ from one deployment environment to another (e.g. the path of the log directory).
The Logback configuration also remains extensible by including an XML file in Joran format.

In this article, I will show you a few simplified code snippets that use the Logback Java API.

## Where to plug in the initialization?

Our case study is a web application started in a servlet container (e.g. Tomcat) or an application server (e.g. JBoss).
For logging, developers use the SLF4J API. Logback was chosen as the SLF4J implementation.

The most common way to plug in the Java configuration is to use a dedicated `ServletContextListener`.
To be started first, this listener is declared at the very top of the web.xml, ahead of the other listeners (before the Spring listener).

Besides the Logback configuration, this listener also contains the SLF4J configuration.
For example, to initialize the **JUL bridge `SLF4JBridgeHandler`**.

Example listener:

```java
@WebListener
public class LogbackListener extends ContextAwareBase implements ServletContextListener {

    @Override
    public void contextInitialized(ServletContextEvent servletContextEvent) {
        setContext(getLogbackContext());
        // TODO : Logback initialization
    }
```

Note the use of the `ContextAwareBase` helper class, whose purpose we will see later.

## Accessing the LoggerContext

To program Logback, you need to get hold of the `LoggerContext` instance. As the central class of Logback,
[LoggerContext](https://github.com/qos-ch/logback/blob/master/logback-classic/src/main/java/ch/qos/logback/classic/LoggerContext.java)
implements the SLF4J ILoggerFactory interface.
To retrieve it, we ask SLF4J to return the interface through the static getILoggerFactory method of the SLF4J `LoggerFactory` utility class.

A snippet of code speaks louder than words. To tell SLF4J and Logback apart, fully qualified class names are used:

```java
private LoggerContext getLogbackContext() {
    return (ch.qos.logback.classic.LoggerContext) org.slf4j.LoggerFactory.getILoggerFactory();
}
```

## Using ContextAwareBase

The `ContextAwareBase` class extended by our `LogbackListener` is a utility class provided by Logback.
It implements the `ContextAware` interface. It brings 2 features:

- Keeping the Logback context in memory (accessible through the `getContext` method) for faster access later on.
- Providing internal logging methods: `addInfo`, `addWarn` and `addError`. This may seem strange at first, but you will soon find out why.

In the code of the Logback framework, as in the application code in charge of initializing Logback, we cannot yet use the SLF4J/Logback
logging system to trace errors or simply useful information. At this stage, SLF4J/Logback is not ready yet.

To work around this problem, Logback offers a status mechanism embodied by the `ch.qos.logback.core.status.Status` interface.
The `addInfo`, `addWarn` and `addError` methods add a status to a list of statuses internal to Logback and managed by the
[StatusManager](https://github.com/qos-ch/logback/blob/master/logback-core/src/main/java/ch/qos/logback/core/status/StatusManager.java).
We will see later how to make use of these statuses.

In our listener, we can therefore trace important information:

```java
addInfo("Removing JUL handler: "+ handler.getClass().getName());
```

## Installing the SLF4J bridge

To redirect Java Util Logging (JUL) logs to Logback, you need to add the `jul-to-slf4j.jar` JAR to the classpath, then install the
[`SLF4JBridgeHandler`](https://github.com/qos-ch/slf4j/blob/master/jul-to-slf4j/src/main/java/org/slf4j/bridge/SLF4JBridgeHandler.java) bridge.
This bridge routes all JUL logs to the SLF4J API, which in turn redirects them to Logback.

Here is an example of how to install the SLF4JBridgeHandler. Note that it puts the `addInfo` and `addError` methods into practice.

```java
private void configureJdkLoggingBridgeHandler() {
    try {
        if (isBridgeHandlerAvailable()) {
            java.util.logging.Logger rootLogger = LogManager.getLogManager().getLogger("");
            Handler[] handlers = rootLogger.getHandlers();
            for (Handler handler : handlers) {
                if (handler instanceof ConsoleHandler) {
                    addInfo("Removing JUL handler: " + handler.getClass().getName());
                    rootLogger.removeHandler(handler);
                }
            }
            SLF4JBridgeHandler.install();
        }
    } catch (RuntimeException ex) {
        addError("The SLF4J bridge for JUL was not installed", ex);
    }
}
```

Much safer than calling the `SLF4JBridgeHandler::removeHandlersForRootLogger` method, the code above removes the ConsoleHandler
but leaves any handlers added by the application server.

The `isBridgeHandlerAvailable()` method checks whether the bridge is on the classpath:

```java
private boolean isBridgeHandlerAvailable() {
    return ClassUtils.isPresent("org.slf4j.bridge.SLF4JBridgeHandler", ClassUtils.getDefaultClassLoader());
}
```

## Synchronization

When Logback is configured from an XML file, it guards against concurrent configuration requests by using the `LogbackLock` lock (see the
[`GenericConfigurator::doConfigure(List<SaxEvent>)`](https://github.com/qos-ch/logback/blob/v_1.2.3/logback-core/src/main/java/ch/qos/logback/core/joran/GenericConfigurator.java)
method).

As a precaution, the whole configuration of the LoggerContext is done in a **block synchronized** on this lock:

```java
synchronized (getLogbackContext().getConfigurationLock()) {
    stopAndReset();
    enableDebugMode();
    // ...
}
```

## Resetting the context

Before you can programmatically configure the appenders and the logger levels, you need to **reset Logback**.
On the face of it, this does not seem necessary since the application has only just started.
But this overlooks the fact that, by the time the listener code is reached, the JVM will already have instantiated many classes.
And **the very first instantiation of a logger automatically triggers the initialization of SLF4J**
(`LoggerFactory::performInitialization` method), which in turn calls the initialization of Logback
(instantiation of the `LoggerContext` by the `StaticLoggerBinder` class).
Logback then looks for its configuration on the classpath by checking for the `logback-test.xml`, `logback.groovy` and `logback.xml` files.

You get the picture: by the time we reach the listener, Logback has already initialized itself.
It is therefore better to clean up by resetting its default configuration.
To do so, we call the `stop()` and `reset()` methods of the `LoggerContext` in turn.
And if the `SLF4JBridgeHandler` is installed, we propagate the logger level resets to JUL:

```java
private void stopAndReset() {
    LoggerContext loggerContext = (LoggerContext) getContext();
    loggerContext.stop();
    loggerContext.reset();
    if (isBridgeHandlerAvailable()) {
        LevelChangePropagator levelChangePropagator = new LevelChangePropagator();
        levelChangePropagator.setResetJUL(true);
        levelChangePropagator.setContext(loggerContext);
        loggerContext.addListener(levelChangePropagator);
    }
}
```

## Enabling debug mode

We have seen that Logback keeps a list of Status objects in memory to record the history of certain events.
When Logback's **debug mode** is enabled, **the statuses are displayed on the standard console output**
(which, in an application server like JBoss, is redirected to the server.log file).

In XML, debug mode is enabled on the root `<configuration>` tag: `<configuration debug="true">`

In Java, we register the
[`OnConsoleStatusListener`](https://github.com/qos-ch/logback/blob/master/logback-core/src/main/java/ch/qos/logback/core/status/OnConsoleStatusListener.java)
listener with the StatusManager of the Logback context:

```java
StatusListenerConfigHelper.addOnConsoleListenerInstance(loggerContext, new OnConsoleStatusListener());
```

## Declaring the appenders

Logback delegates the task of writing logs to components called "**appenders**". Implementing the
[Appender](https://github.com/qos-ch/logback/blob/master/logback-core/src/main/java/ch/qos/logback/core/Appender.java) interface,
appenders can display logs on the console, archive them in files or even store them in a database.

Appenders common to all non-exclusive loggers are declared by configuring the **root logger**.
The `root` utility method lets you specify its level and the list of appenders:

```java
private void root(Level level, List<Appender<ILoggingEvent>> rootAppenders) {
    ch.qos.logback.classic.Logger logger = this.getLogbackContext().getLogger(org.slf4j.Logger.ROOT_LOGGER_NAME);
    if (level != null) {
        logger.setLevel(level);
    }
    rootAppenders.forEach(logger::addAppender);

}
```

Declaring the **Console appender**, which displays logs on the console output, is relatively simple:

```java
private ConsoleAppender<ILoggingEvent> consoleAppender() {
    ConsoleAppender<ILoggingEvent> appender = new ConsoleAppender<ILoggingEvent>();
    PatternLayoutEncoder encoder = new PatternLayoutEncoder();
    encoder.setPattern(CONSOLE_LOG_PATTERN);
    start(encoder);
    appender.setEncoder(encoder);
    appender("console", appender);
    return appender;
}
```

As its name suggests, the `PatternLayoutEncoder` class tells Logback which format to use to display logs. Here is an example pattern:

```java
private static final String CONSOLE_LOG_PATTERN =    "%d{HH:mm:ss.SSS} | %highlight(%-5level) | %cyan(%-50.50logger{49}) | %-200m %C.%M\\(%F:%L\\)%n";
```

Note the use of the [color sub-patterns](https://logback.qos.ch/manual/layouts.html) %highlight and %cyan

Calling the encoder's `start` method is required:

```java
private void start(LifeCycle lifeCycle) {
    if (lifeCycle instanceof ContextAware) {
        ((ContextAware) lifeCycle).setContext(this.context);
    }
    lifeCycle.start();
}
```

Likewise, the appender must be started. This is done by calling the `appender` method:

```java
private void appender(String name, Appender<?> appender) {
    appender.setName(name);
    start(appender);
}
```

Declaring a **file appender** is much more verbose:

```java
private RollingFileAppender<ILoggingEvent> troubleshootingAppender() {
    RollingFileAppender<ILoggingEvent> appender = new RollingFileAppender<>();
    PatternLayoutEncoder encoder = new PatternLayoutEncoder();
    // Do not rely on the OS default charset
    encoder.setCharset(APPENDER_CHARSET);
    encoder.setPattern(FILE_LOG_PATTERN);
    appender.setEncoder(encoder);
    start(encoder);
    appender.setFile("/log/MyApp-troubleshooting.log");

    SizeBasedTriggeringPolicy<ILoggingEvent> triggeringPolicy = new SizeBasedTriggeringPolicy<ILoggingEvent>();
    triggeringPolicy.setMaxFileSize(FileSize.valueOf("10MB"));
    triggeringPolicy.start();
    appender.setTriggeringPolicy(triggeringPolicy);

    FixedWindowRollingPolicy rollingPolicy = new FixedWindowRollingPolicy();
    rollingPolicy.setMinIndex(1);
    rollingPolicy.setMaxIndex(10);
    String rollingName = "/log/backup/MyApp-troubleshooting_%i.log.zip";
    rollingPolicy.setFileNamePattern(rollingName);
    appender.setRollingPolicy(rollingPolicy);
    rollingPolicy.setParent(appender);
    start(rollingPolicy);

    appender("troubleshooting-file", appender);
    return appender;
}
```

In addition to the display pattern, the rolling policy must be specified.
In our example, when the log file reaches 10 MB, it is compressed into a zip archive that is moved to the backup subdirectory.
A total of 10 archives is kept. Compressing a log file is generally very efficient, and the result will be well under 10% of the initial size.
This guarantees that, on the filesystem, the total size of the logs will not exceed 20 MB.

The pattern used by this appender differs slightly from that of the console appender: it adds the day and the thread name,
and does not use the color sub-patterns:

```java
private static final String FILE_LOG_PATTERN =    "%d{yyyy/MM/dd HH:mm:ss.SSS} | %-5level | %-50.50logger{49} | %-200m |  %-5thread |%C.%M\\(%F:%L\\) %n";

```

Once the root appenders are declared, we call the `root` method shown above:

```java
root(Level.INFO, appenders);
```

## Logger levels

The log level of the main frameworks is easy to configure:

```java
private void base() {
    logger("com.atomikos", Level.WARN);
    logger("org.apache.cxf", Level.INFO);
    logger("org.hibernate", Level.INFO);
    logger("org.springframework", Level.INFO);
}

private void logger(String name, Level level) {
    Logger logger = this.getLogbackContext().getLogger(name);
    logger.setLevel(level);
}
```

## Enabling JMX

To be able, for example, to change log levels on the fly, it can be useful to expose the Logback MBeans through JMX.

```java
private void enableJMX(ServletContext servletContext) {
    LoggerContext loggerContext = this.getLogbackContext();
    String servletContextName = servletContext.getServletContextName();
    if (servletContextName != null) {
        loggerContext.setName(servletContextName);
    }
    JMXConfiguratorAction jmxConfiguratorAction = new JMXConfiguratorAction();
    jmxConfiguratorAction.setContext(loggerContext);
    try {
        jmxConfiguratorAction.begin(null, null, new AttributesImpl());
    } catch (ActionException e) {
        addError("The Logback JMX configuration failed", e);
    }
}
```

When several WARs are deployed in one JVM, it is better to name the `LoggerContext` of each web app after the name declared in the web.xml.

The MBeans can be exposed over HTTP with third-party libraries such as [Jolokia](https://jolokia.org/).

## Going further

The Logback configuration presented in this article could be completed with:

- The configuration of an appender using the `LogstashEncoder` encoder to generate logs in JSON format and index them in Elasticsearch
- The conditional declaration of the Console appender on developer workstations (using a properties file or a JVM parameter)
- The use of the **MDC context** to systematically display the authenticated user's login and the session ID in the logs
- A mechanism to extend the Logback configuration by including an XML file or an external Java class.

## Conclusion

In this article, we have seen how to configure Logback through its Java API.
The classes involved are the same as those used by the [Groovy syntax](https://logback.qos.ch/manual/groovy.html).
The **complete code of the snippets** is available in this [Gist](https://gist.github.com/arey/bc09e0d77520dc97f12707c6064c8c4e).

The **Spring Boot** team also chose to favor Java configuration. I recommend taking a look at the
[`DefaultLogbackConfiguration`](https://github.com/spring-projects/spring-boot/blob/v2.0.0.RELEASE/spring-boot-project/spring-boot/src/main/java/org/springframework/boot/logging/logback/DefaultLogbackConfiguration.java)
and
[`LogbackConfigurator`](https://github.com/spring-projects/spring-boot/blob/v2.0.0.RELEASE/spring-boot-project/spring-boot/src/main/java/org/springframework/boot/logging/logback/LogbackConfigurator.java)
classes.
Since there is no longer an XML file to parse, application startup time is noticeably improved
(100 ms according to the [Logback documentation](https://logback.qos.ch/manual/configuration.html)).

Resources:

- [Logback user manual](https://logback.qos.ch/manual/)
- [Spring Boot - LoggingSystem abstraction and logging configuration properties](https://www.logicbig.com/tutorials/spring-framework/spring-boot/logging-system.html)
- [LogbackListener.java source code](https://gist.github.com/arey/bc09e0d77520dc97f12707c6064c8c4e)
