---
author: Antoine Rey
categories:
  - experience-report
date: "2015-06-23T19:15:14+00:00"
toc: true
thumbnail: logo/logo-spring-framework.svg
usePageBundles: true
summary: |-
  As a reminder, **Spring Batch Admin** is a **console for monitoring batch jobs implemented with Spring Batch**.
  In addition to a **web front end**, it offers a **JSON API** and exposes metrics through JMX.
  Although it depends on the Spring Batch project, Spring Batch Admin has [its own GitHub repo](https://github.com/spring-projects/spring-batch-admin)
  and its own life cycle.
  This article is based on [version 2.0.0.M1, released in January 2015.](https://spring.io/blog/2015/01/16/spring-batch-and-spring-batch-admin-releases)
  Developed with Spring MVC and made up of 3 JARs, Spring Batch Admin can just as well be integrated into an existing application as deployed in its own WAR.

  Open to extensions, Spring Batch Admin has everything it takes to become a true **batch server**: monitoring,
  hot loading and updating of job configuration, scheduling, running jobs when files are received...
  This is the second time in 3 years that I have had to customize Spring Batch Admin. The reference manual is packed with explanations.
  This post gathers some additional information which, I hope, will be useful to you:

  - Turning Spring Batch Admin into a self-executable application that embeds its own database and its own servlet container
  - Customizing the admin interface
  - Adapting the FreeMarker templates to business needs
  - Running a job when a file is received
  - Routing a message according to the result of a job execution
  - Adding a REST controller

  ![spring-batch-admin-screenshot](/2015/06/personnaliser-spring-batch-admin/spring-batch-admin-screenshot.jpg)
tags:
  - spring-batch
  - spring-integration
title: Customizing Spring Batch Admin
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/06/customizing-spring-batch-admin/

---
[![spring-batch-admin-screenshot:right](spring-batch-admin-screenshot.jpg)](spring-batch-admin-screenshot.jpg)
As a reminder, **Spring Batch Admin** is a **console for monitoring batch jobs implemented with Spring Batch**.
In addition to a **web front end**, it offers a **JSON API** and exposes metrics through JMX.
Although it depends on the Spring Batch project, Spring Batch Admin has [its own GitHub repo](https://github.com/spring-projects/spring-batch-admin)
and its own life cycle.
This article is based on [version 2.0.0.M1, released in January 2015.](https://spring.io/blog/2015/01/16/spring-batch-and-spring-batch-admin-releases)
Developed with Spring MVC and made up of 3 JARs, Spring Batch Admin can just as well be integrated into an existing application as deployed in its own WAR.

Open to extensions, Spring Batch Admin has everything it takes to become a true **batch server**: monitoring,
hot loading and updating of job configuration, scheduling, running jobs when files are received...
This is the second time in 3 years that I have had to customize Spring Batch Admin. The reference manual is packed with explanations.
This post gathers some additional information which, I hope, will be useful to you:

- Turning Spring Batch Admin into a self-executable application that embeds its own database and its own servlet container
- Customizing the admin interface
- Adapting the FreeMarker templates to business needs
- Running a job when a file is received
- Routing a message according to the result of a job execution
- Adding a REST controller

## Prerequisites

Some of the classes used in this post come from [the **spring-batch-toolkit** project hosted on GitHub](https://github.com/arey/spring-batch-toolkit).
It is available on Maven Central, so feel free to use it in your projects.

## Creating your own application

To create a Spring Batch Admin application from scratch, the easiest way is to take inspiration from the sample web application
[spring-batch-admin-sample](https://github.com/spring-projects/spring-batch-admin/tree/master/spring-batch-admin-sample):
the Maven pom.xml, web.xml, index.jsp, XML configuration files and properties files can be reused and then adapted.

To store the job execution history in an HSQLDB database, you need to copy the `batch-hsql.properties` and `business-schema-hsqldb.sql` files.
Replace `hsql` with the name of another supported database.

Note that [the UI should be removed from the final version of Spring Batch Admin 2.0.0](https://jira.spring.io/browse/BATCHADM-214)
and moved to a separate sample project.
You will then need to take over the FreeMarker templates, the static resources and the Java code related to the UI.

## Customizing the application and company names

The various labels displayed in the header and footer of the Spring Batch Admin application can be loaded from a `messages` resource bundle.

To do so, create a `messages.properties` file in the `src/main/resources` directory of your project.
Then add and customize the following properties:

```java
site.name=Java & Moi Blog
company.url=/
company.name=Java & Moi
product.url=/tags/spring-batch
product.name=Batch Server
copyright=2015 Java & Moi
company.contact.url=/about/
company.contact=Contact
```

Next, create the Spring configuration file _src/main/resources/META-INF/spring/batch/servlet/override/ **manager-context.xml**_
and declare the `messageSource` bean:

```xhtml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
           http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
  <!-- Override messageSource bean in order to provide custom text content -->
  <bean id="messageSource" class="org.springframework.context.support.ResourceBundleMessageSource">
    <property name="basename" value="messages" />
  </bean>
</beans>
```

## Customizing the logo

Deploying Spring Batch Admin with the SpringSource logo is good. Deploying it with your company's or your client's logo is better.
To change the logo:

1. Copy the image spring-batch-admin-resources-2.0.0.M1.jar!/META-INF/images/header-right.png to webapp/images/header-right.png
1. Open this file with your favorite editor (Gimp, Paint.NET...) and replace the SpringSource logo with the one of your choice.
   Watch out for the rounded corners.

## Configuring the number of jobs executed in parallel

To run jobs, Spring Batch Admin relies on the `SimpleJobLauncher` class from Spring Batch. Its thread pool is sized to 6 threads.
As a result, a maximum of 6 jobs can run simultaneously.
To increase or decrease the number of threads, you need to redefine the `jobLauncherTaskExecutor` bean.

Add a `META-INF/spring/batch/override/execution-context.xml` file containing the bean definition:

```xhtml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:task="http://www.springframework.org/schema/task"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
      http://www.springframework.org/schema/task http://www.springframework.org/schema/task/spring-task.xsd">
    <!-- Override jobLauncherTaskExecutor bean in order to customize the pool-size -->
    <task:executor id="jobLauncherTaskExecutor" pool-size="${batch.job.threadpool.size}" rejection-policy="ABORT" />
</beans>
```

Then add the `batch.job.threadpool.size` property to the `batch-<xxx>.properties` file:

```java
## Maximum jobs that could be launched in parallel
batch.job.threadpool.size=10
```

Note: another way to control the number of tasks run in parallel is to use the `poolTaskExecutor` declared by Spring Batch Admin
(but not used by it). This is particularly true if your jobs use
[parallelization techniques](/en/2012/12/parallel-processing-with-spring-batch/) such as partitioning or parallel steps.
Sharing the thread pool between several jobs allows for optimal sizing: server resources are then distributed according to the overall load.
When a single job is running, it can take advantage of all the threads available to the batch server (600 by default).

## A self-installing database

Spring Batch Admin needs a database to work. This database is what allows it to track batch executions.
All the jobs to be monitored, whether they run inside Spring Batch Admin or from another server, must use a persistent `JobRepository`.
And this holds even if your jobs do nothing but manipulate files.

If your batches do not need a database to work, you can let Spring Batch Admin create the database when it starts.
Out of the box, Spring Batch Admin cannot automatically detect whether the database exists.
The user has to tell it whether or not to (re)create the database through the `batch.data.source.init` property,
which is used in the `/META-INF/spring/batch/bootstrap/manager/data-source-context.xml` file of `spring-batch-admin-manager-2.0.0.M1.jar`.

By declaring your own `<jdbc:initialize-database>` and disabling the one provided by default, Spring Batch Admin can be configured
to create the schema only if it does not exist.
The execution of the schema drop script is removed, and Spring is told to ignore errors.
That way, if a table already exists, running the CREATE TABLE will not make the script fail.

In practice, create a `META-INF/spring/batch/override/data-source-context.xml` file in your web app, containing the following bean:

```xhtml
<jdbc:initialize-database data-source="dataSource" enabled="true" ignore-failures="ALL">
    <jdbc:script location="${batch.schema.script}"/>
    <jdbc:script location="${batch.business.schema.script}"/>
</jdbc:initialize-database>
```

Then disable the original initialization in the `batch-<xxx>.properties` file, otherwise the database would be recreated at each startup:

```java
batch.data.source.init=false
```

To delete a database, delete the root directory containing its files.

## Packaging Spring Batch Admin

At the beginning of this post, we saw how to distribute Spring Batch Admin in its own WAR or how to include it in an existing web application.
The question of installation comes next. Installing the database was already covered in a previous section.
Let's now focus on the servlet container. Instead of having to install a web container such as Jetty or Tomcat on the server beforehand,
I suggest embedding it directly in the Spring Batch Admin binary. In the manner of Spring Boot, Jetty can be started from a simple main.
To get there, I invite you to follow the tutorial [Embedding Jetty in a web app](/en/2015/06/standalone-web-application-with-jetty/) recently published on this blog.

## Running a job when a file is received

Spring Batch Admin offers advanced integration of Spring Integration with Spring Batch.
Hot loading the XML configuration of a new job relies precisely on a file adapter (`<file:inbound-channel-adapter>`) to detect that a new file is available.
For more details, I invite you to look at the `META-INF/spring/batch/bootstrap/integration/configuration-context.xml` file
of the `spring-batch-admin-manager` module.

The UI and the REST endpoints of Spring Batch Admin let you upload a file, which is dropped into the `publish-subscribe-channel` named `input-files`
and declared in the `META-INF/spring/batch/bootstrap/integration/file-context.xml` file of the `spring-batch-admin-manager` module.
It is up to the developer to subscribe to the channel, for example to trigger a job.

By combining these 2 features, you can trigger the execution of a Spring Batch job when a file is received in a given directory.
This use case is particularly interesting when the job being run takes the received file as input.
As an example, imagine a batch in charge of taking a CSV file and inserting each line into a NoSQL database.
The full path of the file is passed to the batch through the `input.file` parameter. The file path is prefixed with `file://`.
The name of the job to trigger is deduced from the file name, for example using a naming convention.

The **first step** is to create the `META-INF/spring/batch/override/admin-context.xml` file and to declare a whole series of namespaces:

```xhtml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:file="http://www.springframework.org/schema/integration/file"
       xmlns:int="http://www.springframework.org/schema/integration"
       xmlns:int-mail="http://www.springframework.org/schema/integration/mail"
       xmlns:bean="http://www.springframework.org/schema/beans"
       xsi:schemaLocation="http://www.springframework.org/schema/integration http://www.springframework.org/schema/integration/spring-integration.xsd
      http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
      http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
      http://www.springframework.org/schema/integration http://www.springframework.org/schema/integration/spring-integration.xsd
      http://www.springframework.org/schema/integration/file http://www.springframework.org/schema/integration/file/spring-integration-file.xsd
      http://www.springframework.org/schema/integration/mail http://www.springframework.org/schema/integration/mail/spring-integration-mail.xsd">
```

The **second step** is to plug a `<file:inbound-channel-adapter>` into the existing `input-files` channel.
That way, whether it comes from an HTTP file upload or from a file transfer over SFTP, CFT or rsync, the rest of the file processing is identical.

```xhtml
<file:inbound-channel-adapter directory="/data/sas-in" channel="input-files" filename-pattern="*.csv" prevent-duplicates="true">
    <int:poller max-messages-per-poll="10" fixed-rate="1000"/>
</file:inbound-channel-adapter>
```

The body of the message dropped into the `input-files` channel is of type `File`.

A **third step** is to transform this file into a job execution request, namely an object of type `JobLaunchRequest`
(which belongs to the `spring-batch-integration` module).

A chain of 2 endpoints is required:

```xhtml
<context:annotation-config/>
<int:chain input-channel="input-files" output-channel="job-requests">
    <int:service-activator>
        <bean class="com.javaetmoi.core.batch.integration.DynamicFileToJobLaunchRequestAdapter "/>
    </int:service-activator>
    <int:transformer>
        <bean class="org.springframework.batch.admin.integration.LastJobParametersJobLaunchRequestEnhancer">
            <property name="jobService" ref="jobService"/>
        </bean>
    </int:transformer>
</int:chain>
```

Autowiring is enabled to make it easier to inject beans into the
[**DynamicFileToJobLaunchRequestAdapter**](https://github.com/arey/spring-batch-toolkit/blob/blog-spring-batch-admin/src/main/java/com/javaetmoi/core/batch/integration/DynamicFileToJobLaunchRequestAdapter.java)
class. Internally, this adapter calls a bean implementing the
[FileToJobNameConverter](https://github.com/arey/spring-batch-toolkit/blob/blog-spring-batch-admin/src/main/java/com/javaetmoi/core/batch/integration/FileToJobNameConverter.java)
interface, which is able to deduce the name of the job to run from the file name.

Here is a sample implementation:

```java
@Service
public class CsvFileToJobConverter implements FileToJobNameConverter {

    private final static String FILE_NAME_PATTERN = "(\\w*)_(.*)\\.csv";
    private static final String JOB_SUFFIX = "Job";

    @Override
    public String getJobNameFromFile(File file) throws NoSuchJobException {
        String filename = file.getName().trim().toLowerCase(Locale.FRANCE);
        if (!filename.matches(FILE_NAME_PATTERN)) {
            throw new NoSuchJobException("Filename in wrong format: "+filename);

        }
        return filename.replaceAll(FILE_NAME_PATTERN, "$1") + JOB_SUFFIX;
    }
}
```

Once the `DynamicFileToJobLaunchRequestAdapter` has run, a `JobLaunchRequest` instance is created and sent to the channel.
Provided by Spring Batch Admin, the `LastJobParametersJobLaunchRequestEnhancer` transformer completes the job launch parameters
by reusing those of the job's last execution.
The Spring Batch Admin infrastructure then takes over: it retrieves the `JobLaunchRequest` from the `job-requests` channel
and calls a `SimpleJobLauncher` to run the job immediately. A `JobExecution` instance is then dropped into the `job-operator` channel.

## Waiting for a batch to finish

The `SimpleJobLauncher` class delegates job execution to a thread pool. It therefore returns before the job has finished running.
In the 2.0.0.M1 milestone of Spring Batch Admin, the messages dropped into the `job-operator` channel are simply logged.
A TODO suggests that a future version of Spring Batch Admin will offer a way to perform processing depending on the batch execution.
Excerpt from the configuration
_[META-INF/spring/batch/bootstrap/integration/launcher-context.xml](https://github.com/spring-projects/spring-batch-admin/blob/2.0.0.M1/spring-batch-admin-manager/src/main/resources/META-INF/spring/batch/bootstrap/integration/launcher-context.xml)_:

```xhtml
<!-- TODO: filter into success and failure channels -->
<publish-subscribe-channel id="job-operator" />

<logging-channel-adapter channel="job-operator" />
```

In the meantime, the
[**JobExitStatusRouter**](https://github.com/arey/spring-batch-toolkit/blob/blog-spring-batch-admin/src/main/java/com/javaetmoi/core/batch/integration/JobExitStatusRouter.java)
class from `spring-batch-toolkit` lets you route the message to 2 channels depending on the job's exit code (`ExitStatus`):

```xhtml
<int:router input-channel="job-operator">
    <bean class="com.javaetmoi.core.batch.integration.JobExitStatusRouter"/>
</int:router>

<int:publish-subscribe-channel id="job-success"/>
<int:publish-subscribe-channel id="job-error"/>
```

To access the job's exit code, the `JobExitStatusRouter` class waits for the job to finish.
The implementation is very basic, since it uses polling to check the job status at regular intervals.
A notification mechanism would have been preferable. But to my knowledge, Spring Batch does not natively offer such a possibility.

## Sending an email in case of error

When the batch fails, and if it does not already provide an alerting system, you can send an email to the team in charge of monitoring it.
Available in the `spring-batch-toolkit` project, the
[**JobExecutionToMailOutTransformer**](https://github.com/arey/spring-batch-toolkit/blob/blog-spring-batch-admin/src/main/java/com/javaetmoi/core/batch/integration/JobExecutionToMailOutTransformer.java)
class builds the body of the email from the `JobExecution` retrieved from the `job-error` channel.
The endpoints of the `spring-integration-mail` module are then used to complete the email and send it:

```xhtml
<chain input-channel="job-error" xmlns="http://www.springframework.org/schema/integration">
    <filter expression="${batch.mail.error.alert}"/>
    <transformer>
        <bean:bean class="com.javaetmoi.core.batch.integration.JobExecutionToMailOutTransformer"/>
    </transformer>
    <int-mail:header-enricher>
        <int-mail:subject value="${batch.mail.error.subject}"/>
        <int-mail:to value="${batch.mail.error.to}"/>
        <int-mail:cc value="${batch.mail.error.cc}"/>
        <int-mail:from value="${batch.mail.error.from}"/>
    </int-mail:header-enricher>
    <int-mail:outbound-channel-adapter host="${batch.mail.server.host}"
                                       username="${batch.mail.server.username}"
                                       password="${batch.mail.server.password}"/>
</chain>
```

## Customizing a JSON template

Depending on business needs, you sometimes have to modify or complete the response of a Spring Batch Admin REST service.
Whether they are in RSS, XML or JSON, responses are templated with FreeMarker.
While waiting for ticket [BATCHADM-223](https://jira.spring.io/browse/BATCHADM-223) to be addressed,
I had, for example, to transform a map into an array.
The `org/springframework/batch/admin/web/manager/jobs/json/executions.ftl` file, from the `spring-batch-admin-manager-2.0.0.M1.jar` JAR,
was duplicated and then renamed `executions-custom.ftl`. It was placed in an identical package.

Once the template was modified, the **jobs/executions.json** bean was redefined in the `/META-INF/spring/batch/servlet/override/manager-context.xml` file:

```xhtml
<!-- Override provided beans in order to use our custom FreeMarker template -->
<bean name="jobs/executions.json" parent="standard.json">
    <property name="attributes">
        <props merge="true">
            <prop key="body">/manager/jobs/json/executions-custom.ftl</prop>
        </props>
    </property>
</bean>
```

## Preventing the same job from running simultaneously

Earlier, we saw how receiving a file can trigger the execution of a job.
But what happens when 2 files are received and these 2 files trigger the same job?
Well, 2 instances of the job are created and then run in parallel. This behavior can introduce side effects.
It may then be necessary to serialize the processing of these files.

As its name suggests, the
[**AcceptOnceFilePerJobListFilter**](https://github.com/arey/spring-batch-toolkit/blob/blog-spring-batch-admin/src/main/java/com/javaetmoi/core/batch/integration/AcceptOnceFilePerJobListFilter.java)
class from the spring-batch-toolkit project makes it possible to run only one instance of the same job at a time. It relies on the
[FileToJobNameConverter](https://github.com/arey/spring-batch-toolkit/blob/blog-spring-batch-admin/src/main/java/com/javaetmoi/core/batch/integration/FileToJobNameConverter.java)
interface used earlier. The name of the job that the file will trigger is kept in memory.

The **filter** attribute of the `<file:inbound-channel-adapter>` must then be configured as follows:

```xhtml
<file:inbound-channel-adapter directory="/data/sas-in" channel="input-files" filter="receivedFileListFilter">
    <int:poller max-messages-per-poll="10" fixed-rate="1000" task-executor="receivedFileTaskExecutor"/>
</file:inbound-channel-adapter>

<bean id="receivedFileListFilter" class="org.springframework.integration.file.filters.CompositeFileListFilter">
    <constructor-arg>
        <list>
            <bean class="org.springframework.integration.file.filters.SimplePatternFileListFilter">
                <constructor-arg value="*.csv"/>
            </bean>
	    <ref bean="acceptOnceFilePerJobListFilter"/>
        </list>
    </constructor-arg>
</bean>

<bean id="acceptOnceFilePerJobListFilter" class="com.javaetmoi.core.batch.integration.AcceptOnceFilePerJobListFilter">
    <property name="fileToJobNameConverter" ref="csvFileToJobConverter"/>
</bean>

<bean id="rollbackProcessedCatalogServiceActivator" class="com.javaetmoi.core.batch.integration.RollbackProcessedFileServiceActivator">
    <property name="acceptOnceCatalogListFilter" ref="acceptOnceFilePerJobListFilter"/>
</bean>
```

Once the job has finished running, the **acceptOnceFilePerJobListFilter** bean must be notified
so that it can once again let through the files processed by this job.
This is the role of the
[**RollbackProcessedFileServiceActivator**](https://github.com/arey/spring-batch-toolkit/blob/blog-spring-batch-admin/src/main/java/com/javaetmoi/core/batch/integration/RollbackProcessedFileServiceActivator.java)
class.

The bean has to be connected to the `job-success` and `job-error` channels.
Since these carry a `JobExecution`, the file is retrieved from the `input.file` job parameter:

```xhtml
<int:channel id="job-finished"/>
<int:bridge input-channel="job-success" output-channel="job-finished"/>
<int:bridge input-channel="job-error" output-channel="job-finished"/>

<int:chain input-channel="job-finished">
    <int:transformer expression="T(org.springframework.util.ResourceUtils).getFile(payload.jobParameters.getString('input.file'))"/>
    <int:service-activator ref="rollbackProcessedCatalogServiceActivator"/>
</int:chain>
```

## Waiting for the jobs' XML configuration to be loaded

When Spring Batch Admin starts, the files previously dropped into the `/data/sas-in` directory are analyzed by the `inbound-channel-adapter`
even though the XML configuration of the job in charge of processing them is not loaded yet.
The file then ends up in error and is moved to the `/data/sas-error` directory.

To work around this problem, one solution is to manually start the `inbound-channel-adapter` bean
of the _"Root WebApplicationContext"_ initiated by the `ContextLoaderListener`.
To do so, the **auto-startup** property must be set to `false` and an **id** must be specified:

```xhtml
<file:inbound-channel-adapter id="fileInboundChannelAdapter"
directory="/data/sas-in" channel="input-files" filter="receivedFileListFilter" auto-startup="false">
```

For each job, Spring Batch Admin creates a Spring context. What's more, the Spring MVC `DispatcherServlet` declared in the `web.xml`
also creates an application context that is a child of the _"Root WebApplicationContext"_. In total, N+2 Spring contexts are created.

We start the `inbound-channel-adapter` bean once all the contexts are initialized.
The `ServerStartEventHandler` bean subscribes to the `ContextRefreshedEvent` events emitted by the Spring container
each time an application context is initialized or refreshed:

```java
/**
 * Start the adapter that read CSV files once jobs xml configuration files are loaded.
 */
public class ServerStartEventHandler
        implements ApplicationListener<ContextRefreshedEvent> {

    @Override
    public void onApplicationEvent(ContextRefreshedEvent event) {
        ApplicationContext applicationContext = event.getApplicationContext();
        if (applicationContext.getDisplayName().contains("Batch Servlet-servlet")) {
            SourcePollingChannelAdapter adapter = (SourcePollingChannelAdapter) applicationContext.getBean("fileInboundChannelAdapter");
            adapter.start();
        }
    }
}
```

During startup, the `onApplicationEvent` method is called as many times as there are contexts.
The name of the Spring MVC context, which is the last one loaded, contains the servlet name _"Batch Servlet"_.

## Adding a REST controller

Spring Batch Admin provides a REST front end that gives access to resources in HTML, RSS and JSON format.
For example, a GET on the path `/jobs/{jobName}/executions.json` lists the execution history of a job.
Because of the extension, the data exchanged is in JSON format.
Open to extensions, Spring Batch Admin lets you add your own REST resources.

The **first step** is to add a Spring MVC controller with the following properties:

- Extend the `AbstractBatchJobsController` abstract class
- Be declared as a REST controller with the `@RestController` annotation
- Define a root access path with the `@RequestMapping("/<resource name>")` annotation
- Add as many HTTP request handlers as you wish

Although all the REST controllers of Spring Batch Admin use them, using Spring Data and Spring HATEOAS is optional.

For these new APIs to be known to users and to appear on the home page, a **second step** is to declare them in a standardized properties file.
The key contains the HTTP verb and the URI of the resource. The value is the comment displayed on the home page.
Here is an example of a `myresources-json-resources.properties` file:

```java
POST/myresource/{id}.json=Update an existing resource
GET/myresource.json=List all the resources, in order of the most recent to least.
```

The **third and final step** is to declare the controller and the properties file
in the `META-INF/spring/batch/servlet/override/controller-context.xml` file:

```xhtml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:util="http://www.springframework.org/schema/util"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
      http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd">

    <bean class="com.javaetmoi.batch.admin.web.MyResourceController"/>

    <util:properties id="jsonResources" location="classpath:/org/springframework/batch/admin/web/manager/json-resources.properties,
            classpath:com/javaetmoi/batch/admin/web/myresources-json-resources.properties"/>

</beans>
```

The `jsonResources` bean provided by Spring Batch Admin is redefined here to take our custom properties file into account.
The directory name `META-INF/spring/batch/servlet/override` is predefined by Spring Batch Admin.
The latter ensures that the Spring configuration files located there are loaded after its own,
which allows developers to redefine beans and/or add new ones.

## Conclusion

To carry out advanced customization of Spring Batch Admin, you need to get to grips with its source code.
You will indeed often have to identify the beans that need to be redefined.

For version 2.0.0, the Spring Batch Admin team aims to move the web front end to a demo application.
Once this is done, some of the explanations given in this post will be obsolete.
On the other hand, this architecture change should simplify the customization of the user interface and allow, for example,
[the internationalization of the UI](https://jira.spring.io/browse/BATCHADM-215).

Since January 2015 and the release of 2.0.0.M1, the [Spring Batch GitHub repo](https://github.com/spring-projects/spring-batch-admin/commits/master)
has seen little activity. The road to version 2.0.0 therefore still seems long.
During my development work, I submitted [7 pull requests](https://github.com/spring-projects/spring-batch-admin/pulls/arey)
and [8 Jira tickets](https://jira.spring.io/browse/BATCHADM-223?jql=project%20%3D%20BATCHADM%20AND%20reporter%20in%20(elryk)).
Some have already been accepted for version 2.0.0. Others remain to be validated and scheduled.
I can't wait to see them land and to be able to simplify my code.
