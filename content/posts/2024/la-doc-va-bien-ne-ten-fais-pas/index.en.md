---
author: Antoine Rey
categories:
  - conference
thumbnail: logo/logo-devoxx-france.png
featureImage: word-image-2335-1.jpeg
featureImageAlt: Damien Lucas on stage at Devoxx France 2024, in front of the title slide of the talk
usePageBundles: true
date: "2024-04-26T17:55:09+00:00"
toc: true
summary: |-
  Conference: [Devoxx France 2024](https://www.devoxx.fr/)<br>
  Date: April 17, 2024<br>Speaker: [Damien Lucas](https://www.linkedin.com/in/damien-lucas/) (OnePoint)<br>
  Format: Conference talk (45 min)<br>
  Slides: [https://dlucasd.github.io/la-doc-va-bien-ne-t-en-fais-pas/devoxx/#/](https://dlucasd.github.io/la-doc-va-bien-ne-t-en-fais-pas/devoxx/#/)<br>
  YouTube video: [https://www.youtube.com/watch?v=zQ0A75HqFuA](https://www.youtube.com/watch?v=zQ0A75HqFuA)<br>
  GitHub repo: [https://github.com/dlucasd/la-doc-va-bien-ne-t-en-fais-pas](https://github.com/dlucasd/la-doc-va-bien-ne-t-en-fais-pas)

  **Documentation**, a timeless subject. Working on outsourced application maintenance projects, Damien had noticed the following:
  from one project to the next, the structure, organization and level of detail of the documentation vary.
  From time to time, Damien attended meetings aimed at restructuring the documentation. Every participant has their own vision.
  Finding a consensus is not easy. <br>
  So Damien wondered whether there was a turnkey **template for writing documentation**, ideally **Open Source**
  and **recognized** by the developer and architect community.

  While researching, Damien came across the [**arc42**](https://arc42.org/) framework, created in 2005 by 2 Germans: Gernot Starke and Peter Hruschka.
  This template focuses on **software and system architecture**. Several source formats can be downloaded from
  the [https://arc42.org/download](https://arc42.org/download) page: **asciidoc**, **markdown**, latex, Word, Confluence, html, Doxygen, IBM Rhapsody...
  Here, for example, is the (French) arc42 template for Word:
  [arc42-template-FR-withhelp-docx.zip](https://github.com/arc42/arc42-template/raw/master/dist/arc42-template-FR-withhelp-docx.zip)

  Damien has a **preference for asciidoc**, which enables a **docs-as-code approach**: you can commit it to a **git** repository
  and then generate a document in the desired format (e.g. PDF)

  The arc42 templates in asciidoc format (.adoc extension) are available in the
  [arc42-template](https://github.com/arc42/arc42-template/tree/master/FR/asciidoc) GitHub repo:
  **about ten languages** are supported, including **French**.

  This template guides us and asks us the right questions:

  1. **Content**: what should be documented?
  2. **Motivation**: why document, and for whom?
  3. **Representation**: how should it be documented? Is a diagram better than a bulleted list?

  Arc42 suggests documenting an application in **12 chapters**. Each chapter is itself generally made up of 3 subsections. <br>
  In this talk, Damien uses a fictitious project to illustrate each of the 12 chapters.
  The project consists of developing a ticketing application for the Olympic Games.
  It is also an opportunity to introduce **diagram generation tools** (PlantUML and Mermaid), **modeling tools** (C4 and Structurizr)
  and **documentation generation tools** (with a CLI, and therefore easy to integrate into the CI).

  ![Damien Lucas on stage at Devoxx France 2024](/2024/04/la-doc-va-bien-ne-ten-fais-pas/word-image-2335-1.jpeg)
tags:
  - arc42
  - asciidoc
  - c4
  - compodoc
  - devoxx
  - diataxis
  - k8sviz
  - mermaid
  - openapi
  - plantuml
  - redoc
  - spingdoc
  - structurizr
title: The docs are fine, don't worry
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2024/04/the-docs-are-fine-dont-worry/

---
Conference: [Devoxx France 2024](https://www.devoxx.fr/)  
Date: April 17, 2024  
Speaker: [Damien Lucas](https://www.linkedin.com/in/damien-lucas/) (OnePoint)  
Format: Conference talk (45 min)  
Slides: [https://dlucasd.github.io/la-doc-va-bien-ne-t-en-fais-pas/devoxx/#/](https://dlucasd.github.io/la-doc-va-bien-ne-t-en-fais-pas/devoxx/#/)  
YouTube video: [https://www.youtube.com/watch?v=zQ0A75HqFuA](https://www.youtube.com/watch?v=zQ0A75HqFuA)  
GitHub repo: [https://github.com/dlucasd/la-doc-va-bien-ne-t-en-fais-pas](https://github.com/dlucasd/la-doc-va-bien-ne-t-en-fais-pas)

**Documentation**, a timeless subject. Working on outsourced application maintenance projects, Damien had noticed the following:
from one project to the next, the structure, organization and level of detail of the documentation vary.
From time to time, Damien attended meetings aimed at restructuring the documentation. Every participant has their own vision.
Finding a consensus is not easy.  
So Damien wondered whether there was a turnkey **template for writing documentation**, ideally **Open Source**
and **recognized** by the developer and architect community.

While researching, Damien came across the [**arc42**](https://arc42.org/) framework, created in 2005 by 2 Germans: Gernot Starke and Peter Hruschka.
This template focuses on **software and system architecture**. Several source formats can be downloaded from
the [https://arc42.org/download](https://arc42.org/download) page: **asciidoc**, **markdown**, latex, Word, Confluence, html, Doxygen, IBM Rhapsody...
Here, for example, is the (French) arc42 template for Word:
[arc42-template-FR-withhelp-docx.zip](https://github.com/arc42/arc42-template/raw/master/dist/arc42-template-FR-withhelp-docx.zip)

Damien has a **preference for asciidoc**, which enables a **docs-as-code approach**: you can commit it to a **git** repository
and then generate a document in the desired format (e.g. PDF)

The arc42 templates in asciidoc format (.adoc extension) are available in the
[arc42-template](https://github.com/arc42/arc42-template/tree/master/FR/asciidoc) GitHub repo:
**about ten languages** are supported, including **French**.

This template guides us and asks us the right questions:

1. **Content**: what should be documented?
1. **Motivation**: why document, and for whom?
1. **Representation**: how should it be documented? Is a diagram better than a bulleted list?

Arc42 suggests documenting an application in **12 chapters**. Each chapter is itself generally made up of 3 subsections.  
In this talk, Damien uses a fictitious project to illustrate each of the 12 chapters.
The project consists of developing a ticketing application for the Olympic Games.
It is also an opportunity to introduce **diagram generation tools** (PlantUML and Mermaid), **modeling tools** (C4 and Structurizr)
and **documentation generation tools** (with a CLI, and therefore easy to integrate into the CI).

## 1\. Introduction and goals

A high-level view of the project describing its main features.
Example: lets users buy a seat + download a ticket
It is recommended to add links to the existing documentation.
Example: to the mockups, the functional specifications

In the fictitious project, OpenAPI is used to document the REST APIs.
The [**OpenAPI Generator**](https://openapi-generator.tech/) tool can generate the AsciiDoc documentation.
The team could also have chosen to generate a static site.  
To document an API, Damien prefers [**ReDoc**](https://github.com/Redocly/redoc): it is more modern and its interface is more practical.
Case in point: it is used natively in IntelliJ when editing an OpenAPI specification.

![ReDoc online demo showing the documentation of an OpenAPI REST API](word-image-2335-2.png)


Both tools rely on the information in the interface contract. Damien stresses the need to document the interface contract as much as possible.  
When a project does not follow the API First approach, it is still possible to generate the contract from the code
with tools such as [**Springdoc**](http://springdoc.org/).

## 2\. Architecture constraints

When creating a system, architects' decisions and freedom are guided by the constraints they must comply with:
**technical constraints**, **organizational** constraints, **political** constraints and **conventions** (code, naming, commit).

Examples: the webapp must be compatible with Firefox, Edge and Chrome  
The application must be deployed on an on-premises Tomcat server

## 3\. Context and scope

The context and scope delimit the system from all its neighboring systems.
The functional and technical interfaces with partners are described in this section.
A **context diagram** fits perfectly here.
Traditionally, tools such as **Visio** or **draw.io** can be used to create this kind of diagram.
As you may have guessed, Damien recommends favoring diagrams as code to make reviews easier, and advocates the [**C4 model**](https://c4model.com/),
created by Simon Brown between 2006 and 2011 and inspired by UML.  
C4 modeling documents the architecture of a software system using several points of view and 4 levels of abstraction. We will come back to this.

Example of a context diagram designed with [C4-PlantUML](https://github.com/plantuml-stdlib/C4-PlantUML):

![C4 context diagram created with C4-PlantUML](word-image-2335-3.png)

## 4\. Solution strategy

A summary and explanation of the fundamental decisions and solution strategies that govern the system's architecture.  
Example: heavy traffic on the site when ticket sales opened led to the implementation of a purchase queue.
A link to the study that was carried out is added to the documentation.  
A simple table can be used here:

![Table of architectural decisions with links to the associated studies](word-image-2335-4.png)

## 5\. Building block view

Breakdown of the system into boxes with different levels of abstraction. Here we find the 4 levels of the C4 model:

1. Level 1: Context
1. Level 2: Containers
1. Level 3: Components
1. Level 4: Code (class diagram)

![Levels of abstraction of the C4 model: Context, Containers, Components, Code](word-image-2335-5.png)

From the Context view, you can zoom into one of the Container views, and so on.  
From experience, Damien explains that level 4 is rarely used.

Problem no. 1 with C4 is the redundancy of information. The same external system can appear in each of the files representing the 4 levels.  
Problem no. 2 with C4 is caused by the tools' auto-layout when the number of boxes becomes large.

Created by Simon Brown, like C4, the [**Structurizr**](https://structurizr.com/) tool lets you create clear and informative diagrams
that illustrate the structure of a software system.
It relies on the [Structurizr DSL](https://docs.structurizr.com/dsl) domain-specific language, supported in VS Code and IntelliJ:

![Software architecture diagram created with Structurizr DSL](word-image-2335-6.png)

Structurizr diagrams are dynamic and let you zoom in.
The advantages:

- no more redundant information because, in the example above taken from the official website, the `softwareSystem` is reused
- can generate all the incoming flows to the database
- export to many formats such as plantuml, mermaid and c4

To document **Angular** applications, Damien recommends [**Compodoc**](https://compodoc.app/), a tool created by Vincent Ogloblinsky.
Compodoc lets you zoom in on Angular modules and represent routes, and it relies on JSDoc.

![Screenshot of Compodoc for the documentation of an Angular application](word-image-2335-7.png)

For **React** and **Vue.js**, Damien has not found any tool other than **Storybook**.

## 6\. Runtime view

The runtime view describes the concrete behavior of the system's building blocks through scenarios.  
It contains different types of UML diagrams: activity, flow, sequence...  
Example of a sequence diagram generated with **[Mermaid](https://mermaid.js.org/)**:

![Ticket purchase sequence](sequence-achat-billet.png)

Mermaid is very well integrated into GitLab and GitHub, which can natively display the graphical rendering of the diagrams,
unlike **[PlantUML](https://plantuml.com/fr/)**, which requires [GraphViz](https://plantuml.com/fr/graphviz-dot) to be installed for some diagrams
(class, component, state...).

## 7\. Deployment view

The deployment view describes the technical infrastructure used to run the system, as well as the mapping between
software building blocks and infrastructure elements.

Naturally, it contains deployment diagrams for the various environments, with infrastructure information: VM, database type, RHEL version...  
When the application is deployed in **Kubernetes**, you can use [k8sviz](https://github.com/mkimuram/k8sviz)
and [KubeView](https://github.com/benc-uk/kubeview).  
For **Docker Compose**, there are tools such as [docker-compose-diagram](https://skonik.github.io/docker-compose-diagram/#/).

## 8\. Crosscutting concepts

This chapter is usually the largest. It describes the main rules and solution ideas that are relevant to the system.
It contains information on packaging, the deployment mechanism, the architecture pattern used (e.g. n-tier vs hexagonal),
observability, the data model...

The [**SchemaSpy**](https://schemaspy.org/) tool can generate a physical data model from a connection URL.
Among other things, it relies on the SQL comments added to tables, columns and constraints.  
One of its handy features is the ability to zoom in on a table, displaying its level 1 or 2 relationships, and then export the result as images.

Example: zoom on the Track table and its second-degree relationships

![Zoom on the Track table and its second-degree relationships in the database documentation tool](word-image-2335-9.png)

## 9\. Architecture decisions

This chapter records the significant architecture decisions. It bears some similarity to
[**Architecture Decision Records**](https://github.com/joelparkerhenderson/architecture-decision-record) (ADRs).  
It makes it possible to trace the decisions made over time.
Example: why was a given NoSQL database used?
It describes the context and the problem observed, the decision and the status (proposed, accepted, rejected, deprecated...).

## 10\. Quality requirements

This section contains all the quality requirements in the form of a quality tree with scenarios and concrete use cases.

Example of a performance requirement: handling at least 10,000 simultaneous transactions during ticket sales
while responding to users in less than one second.

From experience, working on application maintenance projects, Damien makes little use of this section.

## 11\. Risks and technical debt

This section lists the identified risks and technical debt, sorted by priority.

Example of a risk: insufficient scaling to handle the traffic.  
Example of technical debt: no automated tests for the purchase process.

## 12\. Glossary

A table listing the most important **technical and business terms**.

In the context of **Domain-Driven Design** (DDD) and the **Ubiquitous Language**, a glossary plays a crucial role
by centralizing and formalizing the terminology specific to the business domain.
A glossary also helps maintain a **reference translation** (e.g. English <-> French).

Damien mentions Cyrille Martraire's **Java annotations**, which make it possible to extract the glossary
and which I [already told you about in 2016](Devoxx_France-2016-Live_documentation.pdf).

## Assessment of arc42

Of the 12 chapters, **the content of half of them can be generated**.
This documentation makes it possible to understand the application without reading a single line of code.
At first, diving into documentation can be scary, but Damien insists that in one week you can have a perfectly satisfactory
documentation skeleton, which can then be enriched incrementally.
The asciidoc format is very flexible, since it can be used to generate a static site, a PDF and/or a Confluence publication.

## User documentation

User documentation is not covered by arc42.

Damien recommends the **[Diataxis](https://diataxis.fr/)** framework, which encourages splitting documentation into 4 parts:

1. **Tutorial** with a Hello World
1. **How-to**: lists of steps with a very specific goal
1. **Concepts**: how the tool works
1. **Reference documentation**

![Diagram of the 4 types of documentation: tutorial, how-to, concepts, reference](word-image-2335-10.png)  
The [Quarkus documentation](https://quarkus.io/guides/doc-concept) is now based on the Diataxis concept.

## Conclusion

To conclude, here are the benefits of using the template:

1. **Consistency** from one project to the next, which makes it easy to find your way around
1. The template serves as a **guide**. It is very comprehensive
1. **Less mental load** when writing the documentation: you just let yourself be guided
