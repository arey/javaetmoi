---
author: Antoine Rey
categories:
  - spring
date: "2014-11-21T06:14:42+00:00"
thumbnail: /logo/logo-spring-framework.svg
summary: |-
  In the [1st workshop](http://javaetmoi.com/en/2014/11/spring-workshop-1-spring-portfolio-and-basics/ "The Spring portfolio and the basics"),
  I introduced you to the Spring ecosystem and the basics of the lightweight container.
  This second workshop focuses on a central layer of most enterprise applications: **data persistence**.
  You will see that Spring makes **exception handling** and **transactions** easier.
  By removing boilerplate code, Spring also makes it easier to access the various persistence technologies: be it **JDBC**, **Hibernate** or even **JPA**.
  Finally, we will see how the **Spring Data JPA** and **QueryDSL** projects further simplify writing the data access layer.

  Here are the slides of the Spring workshop that I ran in December 2011 at my company, and that I updated before publishing them on Slideshare:

  <iframe width="476" height="400" src="//www.slideshare.net/slideshow/embed_code/41020450" frameborder="0" marginwidth="0" marginheight="0" scrolling="no"></iframe>
tags:
  - hibernate
  - jdbc
  - jdo
  - jpa
  - querydsl
  - spring-data
  - transaction
title: Data persistence with Spring
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/11/spring-workshop-data-persistence-jdbc-hibernate-jpa/

---
![Spring Framework logo:right](/logo/logo-spring-framework.svg)
In the [1st workshop](/en/2014/11/spring-workshop-1-spring-portfolio-and-basics/ "The Spring portfolio and the basics"),
I introduced you to the Spring ecosystem and the basics of the lightweight container.
This second workshop focuses on a central layer of most enterprise applications: **data persistence**.
You will see that Spring makes **exception handling** and **transactions** easier.
By removing boilerplate code, Spring also makes it easier to access the various persistence technologies: be it **JDBC**, **Hibernate** or even **JPA**.
Finally, we will see how the **Spring Data JPA** and **QueryDSL** projects further simplify writing the data access layer.

Here are the slides of the Spring workshop that I ran in December 2011 at my company, and that I updated before publishing them on Slideshare:

{{< slideshare src="//www.slideshare.net/slideshow/embed_code/41020450" >}}

On the workshop agenda:

1. **Data persistence made easy**
   1. Exception handling
   1. Declaring a data source
   1. Template Method design pattern
   1. JDBC support
   1. Hibernate and JPA support
1. **Going even further with:**
   1. Spring Data JPA
   1. and QueryDSL
1. **Transaction management**
   1. Transaction support
   1. Declaration with the `@Transactional` annotation
   1. Annotations versus AOP
