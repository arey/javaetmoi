---
author: Antoine Rey
categories:
  - test
date: "2012-05-26T18:51:06+00:00"
toc: true
thumbnail: /logo/logo-jmeter.png
usePageBundles: true
summary: |-
  At my client's, **stress tests** are run on every new version of an application.
  Besides **technically qualifying** the pre-production environment, these runs make it possible to **detect any** performance **degradation**
  and to **anticipate any increase in load** caused, for example, by a new feature.
  Better still, they make it possible to measure the gains brought by any optimizations.
  These stress tests are run with the [Apache JMeter](http://jmeter.apache.org/) tool \[1\].

  To be able to **compare measurements**, the functional cases used during the tests must, as far as possible, be identical to those of the previous runs,
  bearing in mind that the latter may be several months old. In the meantime, many changes may well have broken your JMeter tests.
  On the face of it, you therefore have 2 choices: either you rewrite them, or you keep them up to date.
  If you have already written some, you probably know that maintaining JMeter tests over time comes at a significant cost.
  A 3rd solution, presented here, is to generate them!

  I am lucky enough to work in a team where the [Selenium](https://selenium.dev/) \[2\] UI testing tool has become part of everyday life.
  The automated execution of these tests plays an undeniable role in this. Our management got heavily involved; it invested energy and budget.
  A DSL was developed to make them easier to write and maintain. So when you can make them pay off even more, you might as well do it.
  I therefore suggested maintaining only the Selenium tests and **generating the JMeter tests from the Selenium tests**.

  The purpose of this article is to present the approach we adopted. If you are interested, you are free to adapt it to your own project context.

  ![JMeter Regular Expression Extractor](/2012/05/generer-tests-jmeter-selenium/jmeter-viewstate-extractor.png)
tags:
  - jmeter
  - selenium
  - test
title: Generating JMeter tests from Selenium
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2012/05/generating-jmeter-tests-from-selenium/

---
At my client's, **stress tests** are run on every new version of an application.
Besides **technically qualifying** the pre-production environment, these runs make it possible to **detect any** performance **degradation**
and to **anticipate any increase in load** caused, for example, by a new feature.
Better still, they make it possible to measure the gains brought by any optimizations.
These stress tests are run with the [Apache JMeter](http://jmeter.apache.org/) tool \[1\].

To be able to **compare measurements**, the functional cases used during the tests must, as far as possible, be identical to those of the previous runs,
bearing in mind that the latter may be several months old. In the meantime, many changes may well have broken your JMeter tests.
On the face of it, you therefore have 2 choices: either you rewrite them, or you keep them up to date.
If you have already written some, you probably know that maintaining JMeter tests over time comes at a significant cost.
A 3rd solution, presented here, is to generate them!

I am lucky enough to work in a team where the [Selenium](https://selenium.dev/) \[2\] UI testing tool has become part of everyday life.
The automated execution of these tests plays an undeniable role in this. Our management got heavily involved; it invested energy and budget.
A DSL was developed to make them easier to write and maintain. So when you can make them pay off even more, you might as well do it.
I therefore suggested maintaining only the Selenium tests and **generating the JMeter tests from the Selenium tests**.

The purpose of this article is to present the approach we adopted. If you are interested, you are free to adapt it to your own project context.

## The tools available

![Apache JMeter logo:right](/logo/logo-jmeter.png)

### JMeter's HTTP Proxy Server

The JMeter desktop client can **record all the HTTP requests** passing between the browser and the web application under test.
Technically, it uses the **HTTP proxy** mechanism.
The browser is configured to use the HTTP Proxy Server created in the JMeter WorkBench.
Coupled with a **Recording Controller**, the proxy records the calls before routing them to the target application server.

The [Proxy step by step](http://jakarta.apache.org/jmeter/usermanual/jmeter_proxy_step_by_step.pdf) \[3\] tutorial
available on the JMeter website provides all the steps needed to configure JMeter.

### Some source code

The .jmx file generated during recording will have to be manipulated in Java (well yes, you are on a Java developer's blog).
First relief: it is in XML format, so it can easily be parsed once you have grasped its schema.
But where opting for an open source tool gets interesting is that we will be able to use its Java API to manipulate the .jmx files describing test plans.
And to get a better grasp of the API, access to the source code is invaluable.

When the generator was being developed, the Maven artifacts of version 2.5.1 were not available on the Maven central repository,
which has no longer been the case since version 2.6.
JMeter is split into several modules. For the generator, the Core, HTTP and Components modules were needed.
Not forgetting **jorphan**, whose `collections` package offers all the APIs needed to navigate the Test Plan tree.

All the required artifacts can be retrieved transitively by declaring the following Maven dependencies:

```xhtml
<dependency>
	<groupId>org.apache.jmeter</groupId>
	<artifactId>ApacheJMeter_http</artifactId>
	<version>2.6</version>
</dependency>
<dependency>
	<groupId>org.apache.jmeter</groupId>
	<artifactId>jorphan</artifactId>
	<version>2.6</version>
</dependency>
```

## Implementation

To be replayable, **a raw Selenium test scenario recorded** by the JMeter proxy **must be cleaned up**, **reworked** and **parameterized**.
That is in fact the whole added value of the generator.

### Test template

A first step consists of inserting the content of the "raw file" (that is, all the test elements recorded under the _Recording Controller_)
into what I will call a **test template**.
This reusable template contains all the characteristics of a typical stress test. Here are some of its components:

- _Transaction Controller_ into which all the recorded test elements are inserted programmatically
- _User Defined Variables_: host and port of the environment under test, think time, maximum expected page load time
- _HTTP Header Manager_, for example with the IE 8 user-agent if that is the target browser
- HTTP _Cookie Managers_
- _HTTP_ _Cache Manager_
- Loading of the user accounts (for example from a CSV file)
- Stress test logic, for example using a _Thread Group_ configured for a limit test
- _Constant Timer_ to simulate the users' "Think Time"

### Processing the raw data

The second step consists of implementing the "**processors**" in charge of processing the test elements recorded by the JMeter proxy.
By way of example, here is the processing performed by the generator implemented for a JSF / RichFaces application:

- Parameterizes the javax.faces.ViewState parameter returned in the JSF pages
- Removes the web server's name and IP address from each HTTP request
- Deletes all the URLs containing resources pointing to selenium-server (e.g. http://localhost:3333/selenium-server/core/selenium.css)
- Parameterizes the SSO authentication parameters
- Deletes all the HTTP header managers recorded by the JMeter proxy, in order to use the global manager declared in the test template
- Groups all the calls to the same JSF page into a single transaction sub-controller
- Deletes all the calls to external sites (e.g. Google Analytics)
- Improves the readability of the test elements by renaming them
- Adds an assertion on the execution time of a request
- Adds an assertion that fails the JMeter test when the user is redirected to one of the application's technical error pages

To illustrate this article and make it more concrete, here is an example of a processor:

```java
import java.util.HashSet;
import java.util.Set;

import org.apache.jmeter.extractor.RegexExtractor;
import org.apache.jmeter.protocol.http.sampler.HTTPSamplerBase;
import org.apache.jmeter.testelement.TestElement;

import com.javaetmoi.tests.jmeter.TestElementProcessor;
import com.javaetmoi.tests.jmeter.TestElementTree;

public class ViewStateExtractor implements TestElementProcessor {

    private Set<String> pages = new HashSet<String>();

    @Override
    public boolean isApplicableTo(TestElementTree<TestElement> testElementTree) {
        // All dynamic JSF pages belong to the /pages/ subdirectory and have
        // the .faces extension
        if (testElementTree.getTestElement() instanceof HTTPSamplerBase) {
            HTTPSamplerBase HTTPSamplerBase = (HTTPSamplerBase) testElementTree.getTestElement();
            String path = HTTPSamplerBase.getPath();
            if ((path.contains("/pages/") && path.contains(".faces"))) {
                return !pages.contains(path);
            }
        }
        return false;
    }

    @Override
    public void process(TestElementTree<TestElement> testElementTree) {
        RegexExtractor regexExtractor = new RegexExtractor();
        regexExtractor.setName("Extracteur ViewState");
        regexExtractor.setRefName("VIEWSTATE");
        regexExtractor.setRegex("id=\"javax.faces.ViewState\" value=\"(.*?)\"");
        regexExtractor.setTemplate("$1$");
        regexExtractor.setDefaultValue("INDISPONIBLE");
        regexExtractor.setProperty(TestElement.GUI_CLASS, "RegexExtractorGui");
        testElementTree.getSubTree().add(regexExtractor);

        HTTPSamplerBase HTTPSamplerBase = (HTTPSamplerBase) testElementTree.getTestElement();
        pages.add(HTTPSamplerBase.getPath());
    }
}
```

The _ViewStateExtractor_ class is in charge of extracting the identifier of the JSF view state using a regular expression.
The value is stored in the _VIEWSTATE_ JMeter variable. This extraction is performed when the user reaches a given page for the first time.
The _VIEWSTATE_ variable is then submitted in the _javax.faces.ViewState_ variable.
This behavior is provided by a second processor: the _ViewStateReplacer_.

Note that in our test scenarios, the user never goes back to previously visited pages.
A homemade class, TestElementTree associates a test element (a class inheriting from _org.apache.jmeter.testelement.TestElement_)
with its parent tree (of type _org.apache.jorphan.collections.HashTree_).

Here is the output of the generator as seen from the JMeter desktop client:

[![JMeter Regular Expression Extractor](jmeter-viewstate-extractor.png)](jmeter-viewstate-extractor.png)

### Generation

Finally, the third and last step consists of orchestrating the reading of the raw file, its merge into the test template
and the execution of the various processors. No rocket science here.
The _loadTree_ and _saveTree_ methods of the _org.apache.jmeter.save.SaveService_ class are there to help us.
Walking the tree of JMeter test elements and applying the processing is relatively easy to code.
One point to watch: the order in which the processing is executed may matter.

## Conclusion

With just about a week of development and fine-tuning, you can generate JMeter tests that replicate the functional scenarios of your Selenium tests.
Your stress tests thus match the functional use cases perfectly.
With a rich web UI, the Ajax requests (for example those related to auto-suggestion) are recorded.

From now on, the JMeter desktop client is only used to create the test template and check the result of the generation.

To go even further, the few manual operations described above could be automated:

- Configuring the browser's HTTP proxy could, for example, be replaced by the use of a preconfigured Firefox profile.
- Configuring and starting the JMeter HTTP Proxy Server could be done programmatically via the JMeter API.

Once this is done, the tests could then be generated in **one click**.
And since our Selenium tests are run every night by a continuous integration platform,
it would be interesting to trigger the generation of the JMeter tests whenever they succeed.
We would then have **load tests that are always up to date, without any further human intervention.**

**References:**

1. [Official Apache JMeter website](http://jmeter.apache.org/)
1. [Official Selenium website](https://selenium.dev/)
1. [JMeter Proxy step by step](http://jakarta.apache.org/jmeter/usermanual/jmeter_proxy_step_by_step.pdf) tutorial
