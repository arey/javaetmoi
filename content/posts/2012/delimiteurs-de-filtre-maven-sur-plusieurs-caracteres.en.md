---
author: Antoine Rey
categories:
  - maven
date: "2012-07-22T16:24:28+00:00"
toc: true
thumbnail: /logo/logo-maven.svg
summary: |-
  At my client's, the **configuration files** are **parameterized** (e.g. logback configuration files, hosts of the various repositories and back offices,
  application settings, ehcache configuration...).
  This technique makes it possible to have the **same template whatever the environment** the application is deployed to
  (e.g. integration, acceptance, production).
  It is then up to the deployment tool to generate the final configuration file from the template
  and from the variables file specific to the target environment of the deployment.
tags:
  - maven
title: Multi-character Maven filter delimiters
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2012/07/multi-character-maven-filter-delimiters/

---
## Context

![Apache Maven logo:right](/logo/logo-maven.svg)
At my client's, the **configuration files** are **parameterized** (e.g. logback configuration files, hosts of the various repositories and back offices,
application settings, ehcache configuration...).
This technique makes it possible to have the **same template whatever the environment** the application is deployed to
(e.g. integration, acceptance, production).
It is then up to the deployment tool to generate the final configuration file from the template
and from the variables file specific to the target environment of the deployment.
<!--more-->

Not very flexible, the **deployment tool delimits** the template variables with a **double @ character** that cannot be redefined.
Example: @@PROJECT\_LOG\_DIRECTORY@@
In development, on a Windows environment, the PROJECT\_LOG\_DIRECTORY variable can for example take the value c:\\temp\\log\\myapp
whereas in production, on a Linux server, it will have the value /app/log/myapp

As you might expect, the deployment tool is not used in development to deploy the application from Eclipse.
However, the configuration file templates are reused (and therefore tested).
Since it is used for the build tasks, it is quite naturally **Maven** that is responsible for replacing the variables with their values.
The directory containing the generated configuration files is added to the application's classpath.

## The Maven resources plugin in action

Natively, Maven is able to filter resources.
The `<resources>` tag specified in Maven's 4.0.0 XSD lets you declare a list of directories containing the resources
(which include the configuration files).
As for the `<filters>` tag, it lets you list the filter files that will be used during Maven's `process-resources` phase,
which is in charge of copying and filtering the resource files to the target directory.

Internally, this mechanism relies on the [maven-resources-plugin](http://maven.apache.org/plugins/maven-resources-plugin/).
Two delimiters are set by default:

```xhtml
<delimiters>
 <delimiter>${*}</delimiter>
  <delimiter>@</delimiter>   <!-- equivalent to @*@ -->
</delimiters>
```

Since version 2.4 of the plugin, the delimiters can be redefined. The syntax to use is the following: `'beginToken*endToken'`.
When the begin and end tokens are identical, the syntax is simplified: `'token'`.

Certain that I was on the right track, I tried to redefine the delimiter to fit my needs.
Alas, declaring an @@\*@@ delimiter does not work. The plugin seems to be limited to a single character for the end token.

Never mind: one svn checkout of
[http://svn.apache.org/viewvc/maven/shared/tags/maven-filtering-1.0](http://svn.apache.org/viewvc/maven/shared/tags/maven-filtering-1.0) later,
I was quickly dragged into the intricacies of the
`org.apache.maven.shared.filtering.MultiDelimiterInterpolatorFilterReaderLineEnding` class.

If I had had more time ahead of me, I could have tried to improve how it works, or even submit a patch to the community.
However, it would have been difficult for me to deploy a patched version of Maven on all the development workstations,
let alone on the continuous integration platform.
I needed a solution that was easier to implement and much quicker to deploy.

## The Maven replacer plugin to the rescue

Let's change strategy: instead of asking the [maven-resources-plugin](http://maven.apache.org/plugins/maven-resources-plugin/)
to accept the @@ delimiter, we might as well directly give it a file that it can natively consume, with a single @ as the delimiter.
It is at times like these that you are glad to be using a tool with such a rich ecosystem.
The operation we are looking for is precisely the purpose of the [maven-replacer-plugin](http://code.google.com/p/maven-replacer-plugin/)
hosted on Google Code.

To be executed before the filtering operation, the replace goal of the [maven-replacer-plugin](http://code.google.com/p/maven-replacer-plugin/)
is bound to Maven's `generate-resources` phase. The plugin is configured to replace the @@ characters with @.
The files are generated in the target/generated-resources directory.
The latter will be used as input by the [maven-resources-plugin](http://maven.apache.org/plugins/maven-resources-plugin/)
to filter and copy the resources to the target/classes directory during the `process-resources` phase.

Here is a concrete example of Maven configuration:

```xml
<build>
  <!-- Filters the resource files -->
  <resources>
    <resource>
      <directory>target/generated-resources</directory>
      <!-- Uses the default delimiters ${*} and @ -->
      <filtering>true</filtering>
    </resource>
  </resources>
  <filters>
    <!-- Development environment -->
    <filter>src/main/filters/dev.properties</filter>
  </filters>

  <plugins>
    <!-- Generates resource files that can be filtered -->
    <plugin>
      <groupId>com.google.code.maven-replacer-plugin</groupId>
      <artifactId>replacer</artifactId>
      <version>1.5.0</version>
      <executions>
        <execution>
          <phase>generate-resources</phase>
          <goals>
            <goal>replace</goal>
          </goals>
        </execution>
      </executions>
      <!-- In all .properties files, replaces @@ with @ -->
      <configuration>
        <basedir>src/main/resources</basedir>
        <outputBasedir>${basedir}/target/generated-resources</outputBasedir>
        <includes>
          <include>configuration/**/*.properties</include>
        </includes>
        <outputDir>.</outputDir>
        <token>@@</token>
        <value>@</value>
      </configuration>
    </plugin>
  </plugins>
</build>
```

In the src/main/resources/configuration directory, you can find, for example, an application.properties file looking like this:

```css
log.directory=@@APPLICATION_LOG_DIRECTORY@@
reporting.email=@@SUPPORT_EMAIL@@
backoffice.url=http://@@BACK_OFFICE_HOST@@
```

And here is what the associated src/main/filters/dev.properties file would look like:

```css
APPLICATION_LOG_DIRECTORY=c:/temp/log/myapp
SUPPORT_EMAIL=dev-team@myapp.com
BACK_OFFICE_HOST=my.backoffice.com
```

In use for several months now, this solution has proved its viability.
Note one point to watch, however: do not use the @ character in the templates.

## Conclusion

Without any pretension, this article lets you experience both the rigidity and the flexibility of Maven:

- **Rigidity** in the sense that when a plugin cannot do what you are trying to ask of it,
  Maven does not offer any extension points (e.g. through scripting, plugins for plugins).
- **Flexibility** through the ability to make several plugins work together: the output of one is the input of the other,
  thus showing a certain similarity with pipes on Linux.

My only regret: the time spent writing this post should perhaps have been spent debugging the
`MultiDelimiterInterpolatorFilterReaderLineEnding` class.
