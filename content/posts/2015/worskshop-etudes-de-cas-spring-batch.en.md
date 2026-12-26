---
author: Antoine Rey
categories:
  - spring
date: "2015-02-02T07:16:08+00:00"
thumbnail: /logo/logo-spring-framework.svg
featured: true
summary: |-
  To build your web UIs in Java, you are spoiled for choice: Vaadin, JSF, GWT, Spring MVC, Tapestry...

  To access data, to each their own: Hibernate, JPA 2, iBatis, Spring JDBC, Spring Data...

  When it comes to web services, just take your pick: CXF, JAX-WS, JAX-RS, Spring WS, Restlet...

  But what about writing your batch jobs? java.io? Let's go crazy: commons-io. Not very sexy...
  JSR-352, Java Batch from JEE 7? Go for the original.

  So take the plunge and come and discover Spring Batch in a workshop based on a concrete use case.

  <iframe width="476" height="400" src="https://www.slideshare.net/slideshow/embed_code/42784653" frameborder="0" marginwidth="0" marginheight="0" scrolling="no"></iframe>
tags:
  - spring-batch
title: 'Spring Batch workshop: case studies'
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/02/spring-batch-workshop-case-studies/

---
![Spring Framework logo:left](/logo/logo-spring-framework.svg)
To build your web UIs in Java, you are spoiled for choice: Vaadin, JSF, GWT, Spring MVC, Tapestry...

To access data, to each their own: Hibernate, JPA 2, iBatis, Spring JDBC, Spring Data...

When it comes to web services, just take your pick: CXF, JAX-WS, JAX-RS, Spring WS, Restlet...

But what about writing your batch jobs? java.io? Let's go crazy: commons-io. Not very sexy...
JSR-352, Java Batch from JEE 7? Go for the original.

So take the plunge and come and discover Spring Batch in a workshop based on a concrete use case.

{{< slideshare src="https://www.slideshare.net/slideshow/embed_code/42784653" >}}

Outline of the presentation:

1. **Introduction**
1. **Presentation of the case study**
   1. Functional scope
   1. Origin of the migration project
   1. Project goals
1. **Implementation**
   1. Breaking down the batch into a single step
   1. Spring Batch vocabulary
   1. Sequence diagram of the processing of a chunk
   1. Configuring a Job and a Step
   1. Hibernate reader
   1. Some available reader implementations
   1. Declaring and implementing an Item Processor
   1. Configuring the writers
   1. Some available Writer implementations
   1. Excerpt from the Spring bean dependency diagram
   1. Transaction management
   1. Error handling
   1. Running the batch
1. **Demo**
1. **Going further**
1. **Conclusion**
   1. Feedback on the migration to Spring Batch
   1. Spring Batch in 3 words
