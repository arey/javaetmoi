---
author: Antoine Rey
categories:
  - experience-report
date: "2015-06-03T05:19:45+00:00"
toc: true
thumbnail: jetty-logo.png
usePageBundles: true
summary: |-
  Once the development of a **web application** is finished, the (painful or not) time comes to **install it on a server**.
  In general, several prerequisites are needed: JRE, **application server**, database...
  Today, Docker and/or tools like Ansible and Puppet make it easier to provision the middleware.
  Nevertheless, this installation phase can be simplified even further. Applications such as Sonar and Jenkins have been doing it for years:
  **packaging the application with its own servlet container** and its own database.
  Because they aim to deploy the most lightweight applications possible, microservices architectures push in this direction.
  And this is precisely what frameworks like Play Framework and Spring Boot offer.
  The latter lets you create an executable JAR that starts either a Tomcat or a Jetty.

  **This post explains step by step how to embed a Jetty container in your own application**. No need to use Spring or Scala.

  To distribute your web app, you will have the choice between:

  1. a **ZIP archive** containing JARs, shell scripts and configuration files.
  2. or a single **self-executable JAR**

  The packaging is handled by various Maven plugins.

  Having a JVM is the only prerequisite. Given that OpenJDK is installed on most Linux distributions, this is not necessarily a constraint.
  Only the Java version will have to be checked carefully.
tags:
  - devops
  - jetty
  - maven
title: Embedding Jetty in a web app
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/06/standalone-web-application-with-jetty/

---
[![jetty-logo:right](jetty-logo.png)](jetty-logo.png)
Once the development of a **web application** is finished, the (painful or not) time comes to **install it on a server**.
In general, several prerequisites are needed: JRE, **application server**, database...
Today, Docker and/or tools like Ansible and Puppet make it easier to provision the middleware.
Nevertheless, this installation phase can be simplified even further. Applications such as Sonar and Jenkins have been doing it for years:
**packaging the application with its own servlet container** and its own database.
Because they aim to deploy the most lightweight applications possible, microservices architectures push in this direction.
And this is precisely what frameworks like Play Framework and Spring Boot offer.
The latter lets you create an executable JAR that starts either a Tomcat or a Jetty.

**This post explains step by step how to embed a Jetty container in your own application**. No need to use Spring or Scala.

To distribute your web app, you will have the choice between:

1. a **ZIP archive** containing JARs, shell scripts and configuration files.
1. or a single **self-executable JAR**

The packaging is handled by various Maven plugins.

Having a JVM is the only prerequisite. Given that OpenJDK is installed on most Linux distributions, this is not necessarily a constraint.
Only the Java version will have to be checked carefully.

## Source code

The source code used to illustrate this post comes from the [**embedded-jetty-webapp**](https://github.com/arey/embedded-jetty-webapp) project hosted on GitHub.
For readability, some parts have been simplified.
If you want to make your own application standalone, I advise you to take inspiration directly from the code available on GitHub
(the Maven [pom.xml](https://github.com/arey/embedded-jetty-webapp/blob/master/pom.xml)
and the [Java classes](https://github.com/arey/embedded-jetty-webapp/tree/master/src/main/java/com/javaetmoi/jetty)).

## Maven dependencies

Before you can use the Jetty API to start / stop a server, you first have to pull in all the dependencies a web app needs to work.
Here is the Maven configuration:

```xhtml
<properties>
    <version.javax-servlet>3.1.0</version.javax-servlet>
    <version.jetty>9.2.7.v20150116</version.jetty>
</properties>
```

```xhtml
<!-- Jetty -->
<dependency>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-server</artifactId>
    <version>${version.jetty}</version>
</dependency>
<dependency>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-webapp</artifactId>
    <version>${version.jetty}</version>
</dependency>
<dependency>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-servlet</artifactId>
    <version>${version.jetty}</version>
</dependency>
<dependency>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-util</artifactId>
    <version>${version.jetty}</version>
</dependency>
<dependency>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-servlets</artifactId>
    <version>${version.jetty}</version>
</dependency>
<dependency>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-jsp</artifactId>
    <version>${version.jetty}</version>
</dependency>
<dependency>
    <groupId>org.eclipse.jetty</groupId>
    <artifactId>jetty-http</artifactId>
    <version>${version.jetty}</version>
</dependency>

<!--  Servlet API -->
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>javax.servlet-api</artifactId>
    <version>${version.javax-servlet}</version>
</dependency>
```

As you can see, Jetty is particularly modular. If you use JSP as your rendering technology, you will have to add the `jetty-jsp` artifact,
or you will get the error message _"JSP support not configured"._

## Starting a Jetty

Using the Jetty API to start a servlet container from a `Main` class is not difficult:

```java
public static void main(String[] args) throws Exception {

    Server server = new Server(8080);

    WebAppContext root = new WebAppContext();
    root.setContextPath("/");
    root.setDescriptor("webapp/WEB-INF/web.xml");
    URL webAppDir = Thread.currentThread().getContextClassLoader().getResource("webapp");
    if (webAppDir == null) {
        throw new RuntimeException("No webapp directory was found into the JAR file");
    }
    root.setResourceBase(webAppDir.toURI().toString());
    root.setParentLoaderPriority(true);

    server.setHandler(root);
    server.start();
}
```

[![2015-05 - WAR-less Java web application with Jetty](2015-05-WAR-less-Java-web-application-with-Jetty.png)](2015-05-WAR-less-Java-web-application-with-Jetty.png)
A first subtlety lies in the use of the current thread's `ClassLoader`. Without it, the webapp directory will not be found outside an IDE.

The second subtlety comes from the fact that the artifact being built is a JAR and not a WAR.
Although it looks like one, the project tree is therefore not that of a WAR.
The webapp directory is not located in the src/main/webapp directory but in src/main/resources/webapp.
That way, when the JAR is built, the webapp directory is copied to the root of the JAR without any particular Maven configuration.

In our example, the web app uses a web.xml deployment descriptor. Since this descriptor has been optional since Servlet 3.0,
calling the `setDescriptor` method is not mandatory.

Finally, the HTTP port used in our example is 8080. It could have been passed as a parameter to `main()` or loaded from a configuration file.

When the `start()` method is called, the Jetty container starts. The web application is then started right away.
There is no real deployment phase.

## Stopping Jetty cleanly

To stop the server, one solution, which is not really recommended, is to use a `kill -9` on the PID of the Java process.
Processing in progress stops abruptly and resources are not properly released.
A more elegant solution is to ask the Jetty server to stop cleanly. The servlet context is then closed by Jetty.
The JEE listeners implementing the `ServletContextListener` interface are notified.

To communicate with Jetty, one possible solution is to use a TCP socket.
I drew heavily on the Java code used by the [Jetty plugin for Maven](https://github.com/eclipse/jetty.project).

The principle is simple: a [**Monitor**](https://github.com/arey/embedded-jetty-webapp/blob/master/src/main/java/com/javaetmoi/jetty/Monitor.java)
thread is started right after the Jetty server, in the same JVM:

```java
server.start();

Monitor monitor = new Monitor(8090, new Server[] {server});
monitor.start();
server.join();
```

This thread starts a `SocketServer` listening on port 8090. It waits for the `stop` instruction to be sent to it.
For more details, you can refer to the static `stop` method of the
[JettyServer](https://github.com/arey/embedded-jetty-webapp/blob/master/src/main/java/com/javaetmoi/jetty/JettyServer.java) class
as well as to the [Monitor](https://github.com/arey/embedded-jetty-webapp/blob/master/src/main/java/com/javaetmoi/jetty/Monitor.java) class.

Another technique would be to use JMX to communicate with Jetty.
You then need to add the [jetty-jmx module](http://mvnrepository.com/artifact/org.eclipse.jetty/jetty-jmx).

## Creating the package

As I mentioned in the introduction, I suggest packaging your web application in 2 different ways.

**1\. Appassembler**

The [Appassembler plugin for Maven](http://mojo.codehaus.org/appassembler/appassembler-maven-plugin/) creates a `target/appassembler` directory
that you just have to copy/paste to install the application. It contains 3 subdirectories:

1. **bin**: start.sh, start.bat, stop.sh and stop.bat scripts used to start / stop the webapp.
   These scripts take care of finding the JRE, are compatible with cygwin and set the classpath.
1. **conf**: optional, this directory contains the application configuration (properties or YAML files, logback.xml...)
1. **lib**: all the JARs the application needs to work

Enabled by default, the `appassembler` Maven profile gathers the necessary configuration:

```xhtml
<profile>
    <id>appassembler</id>
    <activation>
        <activeByDefault>true</activeByDefault>
    </activation>
    <build>
        <plugins>
            <!-- Generate both Windows and Linux bash shell execution scripts -->
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>appassembler-maven-plugin</artifactId>
                <version>${version.plugin.appassembler-maven-plugin}</version>
                <executions>
                    <execution>
                        <goals>
                            <goal>assemble</goal>
                        </goals>
                    </execution>
                </executions>
                <configuration>
                    <repositoryLayout>flat</repositoryLayout>
                    <useWildcardClassPath>true</useWildcardClassPath>
                    <!-- Set the target configuration directory to be used in the bin scripts -->
                    <configurationDirectory>conf</configurationDirectory>
                    <!-- Copy the contents from "/src/main/config" to the target
                         configuration directory in the assembled application -->
                    <copyConfigurationDirectory>true</copyConfigurationDirectory>
                    <!-- Include the target configuration directory in the beginning of
                         the classpath declaration in the bin scripts -->                    <includeConfigurationDirectoryInClasspath>true</includeConfigurationDirectoryInClasspath>

                    <!-- Extra JVM arguments that will be included in the bin scripts -->
                    <extraJvmArguments>-Xmx1024m</extraJvmArguments>

                    <programs>
                        <program>
                            <id>start</id>
                            <mainClass>com.javaetmoi.jetty.JettyServer</mainClass>
                            <name>start</name>
                        </program>
                        <program>
                            <id>stop</id>
                            <mainClass>com.javaetmoi.jetty.Stop</mainClass>
                            <name>stop</name>
                        </program>
                    </programs>
                    <binFileExtensions>
                        <unix>.sh</unix>
                    </binFileExtensions>
                </configuration>
            </plugin>
        </plugins>
    </build>
</profile>
```

Here are the commands to run to test this type of packaging:

```sh
git clone git://github.com/arey/embedded-jetty-webapp.git
cd embedded-jetty-webapp
mvn clean install
target/appassembler/bin/start.sh &
curl http://localhost:8080/HelloWorld
target/appassembler/bin/stop.sh
```

1. **Assembly**

One of the features offered by the [Assembly plugin for Maven](http://maven.apache.org/plugins/maven-assembly-plugin/) is to gather
all the JARs of an application into a single big JAR, commonly suffixed with `jar-with-dependencies`
(example: jetty-webapp-1.0.0-SNAPSHOT-jar-with-dependencies.jar).
To make this JAR self-executable, its main class must be specified in its manifest.

Here is the configuration of the `flatjar` Maven profile:

```xhtml
<profile>
    <id>fatjar</id>
    <build>
        <plugins>
            <plugin>
                <artifactId>maven-assembly-plugin</artifactId>
                <version>${version.plugin.maven-assembly-plugin}</version>
                <configuration>
                    <descriptorRefs>
                        <descriptorRef>jar-with-dependencies</descriptorRef>
                    </descriptorRefs>
                    <archive>
                        <manifest>
                            <mainClass>com.javaetmoi.jetty.JettyServer</mainClass>
                        </manifest>
                    </archive>
                </configuration>
                <executions>
                    <execution>
                        <id>make-assembly</id>
                        <phase>package</phase>
                        <goals>
                            <goal>single</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>
        </plugins>
    </build>
</profile>
```

Here are the commands to run to test this type of packaging:

```sh
git clone git://github.com/arey/embedded-jetty-webapp.git
cd embedded-jetty-webapp
mvn clean install -Pflatjar
java -jar target/jetty-webapp-1.0.0-SNAPSHOT-jar-with-dependencies.jar &
curl http://localhost:8080/HelloWorld
java -cp target/jetty-webapp-1.0.0-SNAPSHOT-jar-with-dependencies.jar com.javaetmoi.jetty.Stop
```

## Conclusion

With this article, I hope I have convinced you of how easy it is to embed Jetty in any web app.
[Tomcat can be integrated in a similar way](https://devcenter.heroku.com/articles/create-a-java-web-application-using-embedded-tomcat).
With this approach, updating Jetty only requires a simple Jetty version bump in the pom.xml.

Another advantage: running a Jetty when your application starts pays off during development.
Indeed, you no longer need to install and/or use any plugin in your IDE.
The web application is started with a simple `Run` or `Debug` on the `main` class.

References:

- [Appassembler maven plugin](http://mojo.codehaus.org/appassembler/appassembler-maven-plugin/)
- [Eclipse Maven Jetty Plugin](https://github.com/eclipse/jetty.project)
- [Apache Assembly Maven Plugin](http://maven.apache.org/plugins/maven-assembly-plugin/)
- [WAR-less Java Web Apps by James Ward](http://www.jamesward.com/2011/08/23/war-less-java-web-apps)
