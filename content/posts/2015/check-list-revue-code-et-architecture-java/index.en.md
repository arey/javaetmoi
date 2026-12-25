---
author: Antoine Rey
categories:
  - experience-report
date: "2015-08-27T05:20:24+00:00"
toc: true
thumbnail: clean_code_72_color.png
usePageBundles: true
summary: |-
  Carrying out **code reviews** is something I do regularly on the projects I lead technically.
  Generally speaking, they **take place at the developer's workstation**.
  The developer walks me through their latest changes, justifies their choices and explains the difficulties they ran into.
  Depending on their experience on the project, the frequency of the reviews varies from once a day to twice a month.
  Improvements are either made on the spot in pair programming or recorded directly in the code with a TODO.
  I make the most of this valuable time together to explain and/or discuss coding and software architecture rules.

  When the **development** of an application is **outsourced**, code reviews are done differently,
  because the code is often delivered after a long stretch with no visibility.
  Developers must know what I expect right from the start of development.
  The purpose of this post is to set out these expectations concisely.
title: Java code review checklist
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/08/java-code-and-architecture-review-checklist/
tags:
  - java
  - clean-code
  - architecture
  - test
  - sécurite
---

[![clean_code_logo:left](clean_code_72_color.png)](clean_code_72_color.png)
Carrying out **code reviews** is something I do regularly on the projects I lead technically.
Generally speaking, they **take place at the developer's workstation**.
The developer walks me through their latest changes, justifies their choices and explains the difficulties they ran into.
Depending on their experience on the project, the frequency of the reviews varies from once a day to twice a month.
Improvements are either made on the spot in pair programming or recorded directly in the code with a TODO.
I make the most of this valuable time together to explain and/or discuss coding and software architecture rules.

When the **development** of an application is **outsourced**, code reviews are done differently,
because the code is often delivered after a long stretch with no visibility.
Developers must know what I expect right from the start of development.
The purpose of this post is to set out these expectations concisely.

## Sonar: good, but not enough

In both types of review, **code quality** is measured automatically by **[SonarQube](http://www.sonarqube.org/)**.
Thresholds are set for each metric: test coverage, number of defects...
Available online and documented, the SonarQube profile serves as the reference for the rules to follow:
from simple code formatting rules to exception handling.

Even so, not all code quality and architecture best practices can be checked by this tool.
What's more, it is sometimes possible to fool SonarQube.
For example, by using tools that automatically generate unit tests, or by writing unit tests without assertions,
you artificially increase code coverage. **A "manual" review therefore remains mandatory**.

The points examined during this review are listed in a **checklist**. They are divided into 5 categories:

1. Code design
1. Software architecture
1. Performance
1. Tests
1. Security

Some points are specific to the technical architecture of the application.
In our example, the web application is split into 3 layers and relies on Spring MVC, CXF and JDBC.
Unsurprisingly, many of the rules come from the developers' reference book,
"[Clean Code](http://www.amazon.fr/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)" by Uncle Bob.
The others come from best practices, the state of the art and experience.

## Code design

| Topic | Description |
|---|---|
| **Quality** | Follow the rules of SonarQube's "Sonar way" profile |
| **Code readability** | Elegant, easy-to-read code.<br>Classes and methods must be relatively small (classes < 300 lines and methods < 20).<br>Conditions must be understandable.<br>Consistent code: naming rules, package structure...<br>No dead code and no commented-out code.<br>Appropriate names (they must reveal intent; do not truncate or abbreviate them) |
| **Simplicity** | KISS principle. No over-design<br>Justified use of design patterns<br>Minimal dependencies on other classes |
| **Reuse** | Prefer open source frameworks to in-house code.<br>Factor out common code. Avoid duplicated code.<br>Appropriate use of inheritance and composition |
| **Comments** | Javadoc adds value and must help with the maintenance of the application. Public interfaces, classes, properties and methods must have Javadoc.<br>Comments in the code must be limited to explanations (the why). |
| **Configuration** | Variables likely to change from one environment to another must be externalized and parameterized per environment.<br>The text and labels of JSP pages are externalized in message bundles (.properties) |

## Software architecture

| Topic | Description |
|---|---|
| **Transaction management** | Database transactions are managed in the business service layer. |
| **Spring configuration** | Prefer Spring annotations to XML configuration (less verbose). XML or Java configuration is reserved for infrastructure beans and for configuring the application architecture. |
| **Decoupling** | Use dependency inversion (Spring IoC).<br>Use abstract types or interfaces.<br>Avoid static method calls. |
| **Thread safety** | Resources shared between 2 HTTP requests must be synchronized.<br>Watch out for stateful Spring beans with singleton and prototype scopes. |
| **Exception handling** | Use checked exceptions for recoverable business errors.<br>Use unchecked exceptions (`RuntimeException`) for unrecoverable technical errors.<br>Throw exceptions as soon as necessary (as early as possible). Defensive programming, with assertions.<br>Handle exceptions at the highest level. Handle exceptions at intermediate levels only if necessary. |
| **Frameworks** | Use the libraries and frameworks listed in the company's catalog of norms and standards<br>Adding third-party dependencies requires an exemption and must be justified. |
| **Singleton** | Do not use the Singleton pattern.<br>Let Spring manage the object life cycle (singleton-scoped beans) |
| **Application logs** | Relevant log messages that provide context.<br>Wrapping an exception adds further information about the calling context.<br>User login always displayed thanks to SLF4J's MDC.<br>Do not log the same error twice.<br>Only technical errors are logged at the ERROR level. |
| **Layering** | Compliance with the 3-layer structure: Controller => Business services => DAO/Repository.<br>Business services and DAOs are declared in the root context.<br>Spring MVC controllers, for their part, are declared in a child context. |

## Performance

| Topic | Description |
|---|---|
| **Web service** | Limit the number of WS calls.<br>Fail fast (short timeout). |
| **Database** | Keep the number of SQL queries executed by a DAO under control.<br>Use indexes.<br>Avoid like searches starting with a %.<br>When pagination is not used, always limit the number of results returned by a query. |
| **Cache** | The use of the Hibernate cache or of an application-level cache must be justified. The gains must be measurable.<br>The application must work when the cache is disabled. |
| **Object-object mapping** | Mappings between DTOs must be done manually in Java.<br>The use of frameworks such as Dozer or Orika is prohibited. |

## Unit tests

| Topic | Description |
|---|---|
| **Golden rules** | As important as production code.<br>They document the code. Use method names that document the unit test.<br>One scenario per test method. |
| **Scope** | Test edge cases.<br>Test exceptions.<br>Test SQL queries.<br>A test without an assertion is worth (almost) nothing. |
| **DAO / Repository** | DbUnit (or DbSetup) and an embedded database can be used to test DAOs. |

## Security

| Topic | Description |
|---|---|
| **SQL** | Use `PreparedStatement` with JDBC. |
| **Logs** | Do not log sensitive data. |
| **Web** | Web applications are secured with Spring Security.<br>Systematically validate the data entered by the user.<br>A user must not be able to escalate their own privileges by forging their own HTTP request. |

## Conclusion

This checklist is probably not exhaustive. What's more, you probably won't agree with all of these principles.
**Feel free to customize it** to suit your technical constraints and your architecture rules.
Please also **leave your comments**, so that we can discuss them.
Depending on your feedback, I will add to/amend this post.
