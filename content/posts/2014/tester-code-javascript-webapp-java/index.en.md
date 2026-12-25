---
author: Antoine Rey
categories:
  - maven
  - test
date: "2014-03-04T09:27:15+00:00"
toc: true
thumbnail: tester-code-javascript-webapp-logo.png
usePageBundles: true
summary: |-
  You are developing a **web application** in **Java**. The presentation layer is typically handled by a **server**-side **MVC framework**:
  Spring MVC, Struts 2, Tapestry or even JSF.
  Your project has a full engineering toolchain: Maven build infrastructure, continuous integration, unit tests, Selenium tests,
  code quality analysis with Sonar.

  On the face of it, you have no reason to envy the growing wealth of the JavaScript ecosystem, its tooling and its client-side MV\* frameworks.
  And yet, something is sorely missing.
  Ever since RIA and Ajax became the norm, your Java application has contained more JavaScript code than it did 10 years ago.
  Relying on libraries such as jQuery or Underscore, this JavaScript code is typically embedded in your **WAR**.
  To validate it, developers have to start their web container and go to the screen where the code is used.
  Firebug or Chrome are then your best friends for debugging the script.

  This JavaScript code is generally not documented. Testing it manually takes time. Modifications are error-prone. Any change is therefore perilous.
  If, just like your JUnit tests for your Java classes, you had **JavaScript tests**, you would be delighted.
  Well, that is precisely what you are missing. And this is where **Jasmine** and **its Maven plugin** come to your rescue.
tags:
  - htmlunit
  - jasmine
  - javascript
  - maven
  - phantomjs
  - saga
  - selenium
  - test
title: Testing the JavaScript code of your Java webapps
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/03/testing-the-javascript-code-of-your-java-webapps/

---
[![tester-code-javascript-webapp-logo:right](tester-code-javascript-webapp-logo.png)](tester-code-javascript-webapp-logo.png)
You are developing a **web application** in **Java**. The presentation layer is typically handled by a **server**-side **MVC framework**:
Spring MVC, Struts 2, Tapestry or even JSF.
Your project has a full engineering toolchain: Maven build infrastructure, continuous integration, unit tests, Selenium tests, code quality analysis with Sonar.

On the face of it, you have no reason to envy the growing wealth of the JavaScript ecosystem, its tooling and its client-side MV\* frameworks.
And yet, something is sorely missing.
Ever since RIA and Ajax became the norm, your Java application has contained more JavaScript code than it did 10 years ago.
Relying on libraries such as jQuery or Underscore, this JavaScript code is typically embedded in your **WAR**.
To validate it, developers have to start their web container and go to the screen where the code is used.
Firebug or Chrome are then your best friends for debugging the script.

This JavaScript code is generally not documented. Testing it manually takes time. Modifications are error-prone. Any change is therefore perilous.
If, just like your JUnit tests for your Java classes, you had **JavaScript tests**, you would be delighted.
Well, that is precisely what you are missing. And this is where **Jasmine** and **its Maven plugin** come to your rescue.

## Introducing Jasmine

AngularJS developers already know it. Developed by Pivotal (formerly SpringSource), **[Jasmine](https://github.com/pivotal/jasmine/)**
is a **unit testing framework** for **JavaScript** and CoffeeScript.
Unlike [QUnit](https://qunitjs.com/), which was initially created to test the jQuery project, Jasmine is independent of any JavaScript framework.
Its main advantage is that it does not need a browser to run the tests: a simple JavaScript engine is enough.

Jasmine is comprehensive and offers all the tooling needed to write tests:

| Feature | Description | Equivalent Java frameworks |
| --- | --- | --- |
| **Test structure** | Test suites (describe), test functions (it), setUp and tearDown, ignore | JUnit, TestNG |
| **Matchers** | Functions used for assertions: expect, toEqual, toBe, not, toBeDefined ... | FEST Assert, JUnit, Hamcrest |
| **Test doubles** | Creation of spies and mocks: createSpy, andReturn, andCallFake, toHaveBeenCalled ... | Mockito |

Explaining how to write tests with Jasmine is beyond the scope of this article.
I refer you to the [official documentation](http://jasmine.github.io/1.3/introduction.html) and to the tutorial
[Testing JavaScript using the Jasmine framework](http://www.htmlgoodies.com/beyond/javascript/testing-javascript-using-the-jasmine-framework.html).

In the rest of this article, the Player.js, Song.js, PlayerSpec.js and SpecHelper.js files from the
[standalone version of Jasmine](https://github.com/pivotal/jasmine/tree/v2.0.0/dist) are used as sample data.
For jQuery fans, the **[jasmine-jquery](https://github.com/velesin/jasmine-jquery)** project extends Jasmine in 2 ways:

1. Additional DOM-related matchers: toBeSelected, toContainText, toHaveClass, toContainHtml, toBeVisible ...
1. Initialization of the DOM from an HTML file during the fixture step.

The [PasswordSpec.js](https://github.com/arey/jasmine-test-webapp/blob/billet/src/test/javascript/PasswordSpec.js) file shows an example of its use.

## Integrating Jasmine with Maven

The **[jasmine-maven-plugin](http://searls.github.io/jasmine-maven-plugin/)** for Maven lets you **run your Jasmine tests**
(also called **specs**) during the **test phase** of your **Maven build**.

[![tester-code-javascript-webapp-arbo](tester-code-javascript-webapp-arbo.png)](tester-code-javascript-webapp-arbo.png)
The **[pom.xml](https://github.com/arey/jasmine-test-webapp/blob/billet/pom.xml)** of the
**[jasmine-test-webapp](https://github.com/arey/jasmine-test-webapp)** project gives an example of the plugin configuration.
To better understand this configuration, I need to show you how the project is organized.

The project tree follows the Maven conventions for a WAR. Dynamic pages and static resources are located in the **_src/main/webapp_** directory.

By choice, the application-specific JavaScript code is located in the **_static/js/app_** subdirectory of the _src/main/webapp_ directory.
This is the code that has to be tested.
Third-party libraries, such as jQuery here, are placed in a _static/js/lib_ subdirectory.

As for the JavaScript test files, they are placed in the **_src/test/javascript_** directory.
To use the jasmine-jquery extension in the specs, all it takes is the presence of the
[jasmine-jquery.js](https://github.com/arey/jasmine-test-webapp/blob/master/src/test/javascript/jasmine-jquery.js) file.

The corresponding configuration of the **[jasmine-maven-plugin](http://searls.github.io/jasmine-maven-plugin/)** is as follows:

```xml
<plugin>
  <groupId>com.github.searls</groupId>
  <artifactId>jasmine-maven-plugin</artifactId>
  <version>1.3.1.4</version>
  <executions>
    <execution>
      <goals>
        <goal>test</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <jsSrcDir>${project.basedir}/src/main/webapp/static/js</jsSrcDir>
    <jsTestSrcDir>${project.basedir}/src/test/javascript</jsTestSrcDir>
    <preloadSources>
      <source>/lib/jquery-2.1.0.min.js</source>
    </preloadSources>
  </configuration>
</plugin>
```

Note: so that the $ object is defined when the _Password.js_ script is loaded, the jQuery library is loaded first.

Here is the console output of the mvn test command:

```sh
[INFO] ------------------------------------------------------------------------
[INFO] Building JavaEtMoi Samples :: jasmine-test-webapp - war 1.0-SNAPSHOT
[INFO] ------------------------------------------------------------------------
...
[INFO]
[INFO] --- maven-surefire-plugin:2.10:test (default-test) @ jasmine-test-webapp ---
[INFO] No tests to run.
...
[INFO] --- jasmine-maven-plugin:1.3.1.4:test (default) @ jasmine-test-webapp ---
[INFO] Executing Jasmine Specs
[INFO]
-------------------------------------------------------
 J A S M I N E   S P E C S
-------------------------------------------------------
[INFO]
password validation label
  should become red when password is too short
  should be green when password length is more then 6 symbols
Player
  should be able to play a Song
  when song has been paused
    should indicate that the song is currently paused
    should be possible to resume
  tells the current song if the user has made it a favorite
  #resume
    should throw an exception if song is already playing
Results: 7 specs, 0 failures
...
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 14.035s
[INFO] Finished at: Sat Mar 01 19:26:03 CET 2014
[INFO] Final Memory: 10M/247M
[INFO] ------------------------------------------------------------------------
```

Apart from installing Java and Maven, there are no prerequisites. Magical, don't you think?
But then, how is the JavaScript code interpreted? And what provides the DOM manipulated in the JavaScript?
In addition to Jasmine, the jasmine-maven-plugin embeds **[HtmlUnitDriver](https://code.google.com/p/selenium/wiki/HtmlUnitDriver)**,
an implementation of Selenium WebDriver.
Internally, HtmlUnitDriver relies on **[HtmlUnit](http://htmlunit.sourceforge.net/)** for the DOM and on Rhino for the JavaScript.
Both are written in Java and are Open Source.
Started by Netscape and then handed over to Mozilla, the **[Rhino](https://developer.mozilla.org/en-US/docs/Rhino)** JavaScript engine was integrated into Java 6.
While complying with the HTML standard, HtmlUnitDriver can emulate the specifics of certain browsers.
Jasmine-maven-plugin lets you take advantage of this feature.
You can add the following tag to its configuration: `<browserVersion>FIREFOX_17</browserVersion>`

## Behavior-Driven Development

The [jasmine-maven-plugin](http://searls.github.io/jasmine-maven-plugin/) lets you do TDD without having to run a clean test after each code change.
The mvn jasmine:bdd command starts a web server that watches for any change in the directories of the JavaScript code and the JavaScript tests.
Refreshing your browser window reruns the tests.

[![tester-code-javascript-webapp-bdd](tester-code-javascript-webapp-bdd.png)](tester-code-javascript-webapp-bdd.png)

## Test coverage

Now that the [jasmine-maven-plugin](http://searls.github.io/jasmine-maven-plugin/) is in place on your project,
you can take the opportunity to generate the coverage of the tested JavaScript code at little cost.
Indeed, this plugin interfaces with the **[saga-maven-plugin](http://timurstrekalov.github.io/saga/)**.
The following configuration line tells the jasmine-maven-plugin not to stop the web server once the unit tests have been run:

`<keepServerAlive>true</keepServerAlive>`

The configuration of the [saga-maven-plugin](http://timurstrekalov.github.io/saga/) is trivial
and very [well documented](http://timurstrekalov.github.io/saga/):

```xml
<plugin>
  <groupId>com.github.timurstrekalov</groupId>
  <artifactId>saga-maven-plugin</artifactId>
  <version>1.5.2</version>
  <executions>
    <execution>
      <goals>
        <goal>coverage</goal>
      </goals>
    </execution>
  </executions>
  <configuration>
    <baseDir>http://localhost:${jasmine.serverPort}</baseDir>
    <outputDir>${project.build.directory}/coverage</outputDir>
    <noInstrumentPatterns>
      <pattern>.*/spec/.*</pattern> <!-- Don't instrument specs -->
      <pattern>.*/lib/.*</pattern>  <!-- Don't instrument third librairies -->
    </noInstrumentPatterns>
  </configuration>
</plugin>
```

**Cobertura** and **HTML reports** are generated in the _target/coverage_ subdirectory during the Maven **verify phase**:
[![tester-code-javascript-webapp-saga](tester-code-javascript-webapp-saga.png)](tester-code-javascript-webapp-saga.png)

## Using PhantomJS

The main drawback of the solution presented so far is that neither HtmlUnit nor Rhino is used by any browser on the market.
How can you be sure that your code runs on Chrome or Safari? This is where **PhantomJS** comes into play.
Indeed, PhantomJS is a headless browser (without a graphical interface) based on WebKit (the HTML engine of Safari, Opera and the Chrome fork).
The Jasmine plugin for Maven lets you [use PhantomJS instead of HtmlUnit](http://searls.github.io/jasmine-maven-plugin/phantomjs.html).

To use PhantomJS, you first need to install it. An archive exists for each supported OS: Windows, MacOSX, Linux 32-bit and 64-bit.
So that Maven can install the PhantomJS archive for the OS on which the build is run,
you can upload these archives to your corporate repository (e.g. Nexus, Artifactory). Here is an example of a Maven command:

```default
mvn deploy:deploy-file -DgroupId=org.phantomjs -DartifactId=phantomjs -Dversion=1.9.7 -Dpackaging=zip -Dclassifier=windows -Dfile=phantomjs-1.9.7-windows.zip -DrepositoryId=javaetmoi-cloudbees-release -Durl=https://repository-javaetmoi.forge.cloudbees.com/release/
```

Once deployed, the archives are available in the
[org/phantomjs/phantomjs/1.9.7/](https://repository-javaetmoi.forge.cloudbees.com/release/org/phantomjs/phantomjs/1.9.7/) directory.

The **unpack goal** of the **[maven-dependency-plugin](http://maven.apache.org/plugins/maven-dependency-plugin/)**
installs PhantomJS in the _target/_ directory during the **initialize phase** of the mvn test command:

```xhtml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-dependency-plugin</artifactId>
  <executions>
    <execution>
      <phase>initialize</phase>
      <goals>
        <goal>unpack</goal>
      </goals>
      <configuration>
        <artifactItems>
          <artifactItem>
            <groupId>org.phantomjs</groupId>
            <artifactId>phantomjs</artifactId>
            <version>1.9.7</version>
            <type>zip</type>
            <classifier>windows</classifier>
            <outputDirectory>${project.build.directory}</outputDirectory>
          </artifactItem>
        </artifactItems>
      </configuration>
    </execution>
  </executions>
</plugin>
```

Another way to install PhantomJS automatically is to use the
[PhantomJS plugin for Maven](http://kylelieber.com/phantomjs-maven-plugin/index.html).

Finally, to substitute PhantomJS for HtmlUnit, the jasmine-maven-plugin must be configured as follows:

```xhtml
<webDriverClassName>org.openqa.selenium.phantomjs.PhantomJSDriver</webDriverClassName>
<webDriverCapabilities>
  <capability>
    <name>phantomjs.binary.path</name>
    <value>${project.build.directory}/phantomjs-1.9.7-windows/phantomjs.exe</value>
  </capability>
</webDriverCapabilities>
```

When tests fail, the errors reported by PhantomJS are, generally speaking, easier to understand than their HtmlUnit counterparts.
Here is an example of the error message you get when you forget to add the underscore.js library and the global variable \_ is not defined:

With HtmlUnit:

```sh
[ERROR] java.lang.RuntimeException: org.openqa.selenium.WebDriverException: com.gargoylesoftware.htmlunit.ScriptException: TypeError: Impossible dappeler la méthode "{1}" de {0} (script in http://localhost:3213/ from (6, 34) to (15, 12)
```

With PhantomJS:

```sh
[WARNING] JavaScript Console Errors:
  * TypeError: 'undefined' is not an object (evaluating '_.each')
```

The [pom.xml](https://github.com/arey/jasmine-test-webapp/blob/billet/pom.xml) relies on Maven profiles to use PhantomJS on demand.
It installs the PhantomJS version matching the OS on which the Maven command is run.
The **phantomJS profile** lets you run the tests with PhantomJS:
mvn test -PphantomJS

## Conclusion

In this post, we have seen how to integrate the execution of JavaScript unit tests into a Maven-based build infrastructure.
The integration of Jasmine with Maven is so good that there is no need at all to set up tools from the JavaScript world
based on [Node.JS](http://nodejs.org/), such as [Grunt](http://gruntjs.com/) or [Gulp](http://gulpjs.com/).
With the Jasmine plugin for Maven, your unit tests can test business functions just as well as functions that manipulate the browser DOM.
Moreover, integrating PhantomJS guarantees that the tested JavaScript code will work on WebKit-based browsers.

Your JavaScript unit tests can be added to your continuous integration platform right now.
As proof, the unit tests of the [jasmine-test-webapp](https://github.com/arey/jasmine-test-webapp) project have been run by
[Travis CI](https://travis-ci.org/arey/jasmine-test-webapp) and by the
[CloudBees Jenkins](https://javaetmoi.ci.cloudbees.com/job/jasmine-test-webapp/1/).
