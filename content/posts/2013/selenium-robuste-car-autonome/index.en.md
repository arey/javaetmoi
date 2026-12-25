---
author: Antoine Rey
categories:
  - test
date: "2013-06-22T13:29:03+00:00"
thumbnail: /logo/logo-selenium.svg
usePageBundles: true
summary: |-
  Nowadays, using a **continuous integration** server to deploy your application and then run its **[Selenium](http://seleniumhq.org/) tests**
  has become relatively commonplace. Nevertheless, the investment made in writing these tests can quickly be undermined by the cost of maintaining them.
  Indeed, UI tests are by nature more **unstable** than simple unit tests.
  Apart from rendering issues and the cross-cutting nature of the features tested, one of the main difficulties lies in the **repeatability of the tests**.
  The **test data** has a lot to do with it.
  This difficulty is multiplied tenfold when your application relies on an **SOA architecture** whose SOAP, XML or REST services are hosted by third parties:
  you have no control over the data of the tested environment, nor over its stability.
  Tests that regularly fail because of data that has been modified make it laborious to detect real **regressions**.
  This article proposes a solution applied for 2 years on an application of modest size (35,000 LOC for 20 screens).

  ![Automating the execution of self-contained Selenium tests](/2013/06/selenium-robuste-car-autonome/deploiement-tests-selenium-autonomes.png)
tags:
  - selenium
  - soa
  - spring-aop
  - test
title: Make your Selenium tests self-contained
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/06/make-your-selenium-tests-self-contained/

---
![Selenium logo:right](/logo/logo-selenium.svg)Nowadays, using a **continuous integration** server to deploy your application
and then run its **[Selenium](http://seleniumhq.org/) tests** has become relatively commonplace.
Nevertheless, the investment made in writing these tests can quickly be undermined by the cost of maintaining them.
Indeed, UI tests are by nature more **unstable** than simple unit tests.
Apart from rendering issues and the cross-cutting nature of the features tested, one of the main difficulties lies in the **repeatability of the tests**.
The **test data** has a lot to do with it.
This difficulty is multiplied tenfold when your application relies on an **SOA architecture** whose SOAP, XML or REST services are hosted by third parties:
you have no control over the data of the tested environment, nor over its stability.
Tests that regularly fail because of data that has been modified make it laborious to detect real **regressions**.
This article proposes a solution applied for 2 years on an application of modest size (35,000 LOC for 20 screens).

## **Building a dataset**

The 1st idea for solving this type of problem is to try to **manually sample** test data that meets the criteria of each Selenium test.
For example, to run the functional scenario for making a contract amendment, a list of current contracts is drawn up.
But what happens when a developer or another Selenium test closes one of the contracts referenced,
or when a copy of the production database removes the contract from the system? The sampling has to be done all over again.

A more advanced solution is to **dynamically sample** the test data.
To do this, the third-party applications must either provide specific search services or give access to their database.
The former require development and maintenance costs, which makes them hard to consider.
The latter requires getting to grips with the model of the various third-party systems, or having a member of the team concerned
help write the SQL queries needed to retrieve the samples.
Though less costly, this solution is not always well regarded. What's more, any later change to the schema risks making the tests fail.

## **Independence is your salvation**

To make the **tests executable ad infinitum** without having to worry about the state of the partners
(back offices, business repositories, SSO server, document generation, EDM...), the solution we put in place consists in mocking all the calls to them.
In practice, we relied on the Mock Switcher component developed by [my illustrious predecessor](https://github.com/gdarmont).
This component makes it possible to **record the partners' responses** according to the call parameters.
Saved in XML or JSON format, these responses can be touched up for the needs of the test.
But above all, they **will simulate the responses** of the partners when the tests are run.
Technically, the Mock Switcher relies on
[**Spring AOP**](http://static.springsource.org/spring/docs/3.2.3.RELEASE/spring-framework-reference/html/aop.html "Aspect Oriented Programming with Spring")
and [XStream](http://xstream.codehaus.org/ "XStream is a simple library to serialize objects to XML and back again.")/
[Jackson](http://jackson.codehaus.org/ "Jackson streaming JSON parser").
It can be likened to an application cache system that persists the data on disk and is used for testing purposes.
Initially, the Mock Switcher had been developed to temporarily mock unavailable partners and thus avoid blocking the developers.
Its use has been somewhat diverted here.

On the same principle, doing away with **infrastructure components** makes it possible to gain in stability and to better ensure the repeatability of the tests.
Nowadays, this virtualization is possible with the help of embedded databases ([H2](http://www.h2database.com/), [HSQLDB](http://hsqldb.org/)),
in-memory JMS providers ([ActiveMQ](http://activemq.apache.org/)) or even mock SMTP mail servers
([Dumbster](http://quintanasoft.com/dumbster/) or [Wiser SubEtha SMTP](http://code.google.com/p/subethasmtp/wiki/Wiser))...

**With these 2 approaches combined, the application can run completely on its own, disconnected from any network**.

In practice, the tests are run by a Maven command that builds the application, starts it with a standalone Spring profile
(use of the test infrastructure and activation of the mocks), then runs the Selenium tests.
The embedded database is initialized with reference data.
If need be, modifications specific to the test scenario can be made before a test starts.
The following diagram illustrates how these different steps are applied:
[![Automating the execution of self-contained Selenium tests](deploiement-tests-selenium-autonomes.png)](deploiement-tests-selenium-autonomes.png)

This type of test has advantages as well as drawbacks:

**Pros**

- The same tests can be run in parallel (by different developers and/or builds)
- Fewer false negatives
- Faster test execution
- Immediate feedback during a technical migration (e.g. framework version upgrade)
- Control over the datasets associated with the test scenarios

**Cons**

- When a test fails, the dataset has to be checked
- Maintenance of the XML / JSON mocks
- Maintenance of the DDL script and the SQL datasets
- Debugging requires starting the application with the standalone profile
- External dependencies not tested

## **Conclusion**

Faster to run than truly connected tests, these tests can be triggered after each commit made by a developer in the source code manager.
A pre-qualification of the application is thus carried out as early as possible.

Complementing the unit tests and the automated integration tests, **these UI-oriented tests cover the main layers of the application**:
from the HTML page to the Java code of the controllers, the business services and the persistence layer, by way of the JavaScript code and the Ajax calls.
Only the exchange part is emulated.
To fill this gap, on our application, other Selenium tests without mocks are run in addition by a nightly build;
they make it possible to check the integration of the application with its partners and all its external dependencies.
To avoid falling back into the repeatability issues mentioned at the beginning of the article, these tests try to be as independent of the data as possible
and thus cover other features.
