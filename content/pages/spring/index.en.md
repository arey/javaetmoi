---
author: Antoine Rey
date: "2012-12-27T15:37:09+00:00"
title: Spring
url: spring/

---
I have been developing applications based on the Spring Framework since 2006 and hold 2 Spring certifications.
This page lists the most relevant Spring articles published on this blog.

Most of these articles are written in French. Their titles are translated here to help you find your way around.

## Spring certifications

1. [Core Spring 3.0 Certification Mock Exam](/en/2012/02/core-spring-3-0-mock-exam-and-feedback/): a mock exam with 50 questions
   in English, online or as a PDF, to prepare for the Core Spring 3.0 certification.
1. [Enterprise Spring Integration Certification Mock Exam](/en/2012/10/enterprise-spring-integration-certification-mock-exam/):
   a mock exam to prepare for the Enterprise Integration with Spring certification (EIwS 1.x). It includes 25 questions covering
   web services, REST, remoting, JMS, transactions, Spring Batch and Spring Integration.
1. [Certified Spring Enterprise Integration Specialist Study Notes](/en/2012/09/spring-enterprise-integration-specialist-certification-study-notes/):
   a study guide for the Spring Enterprise Integration Specialist certification. The topics covered are Spring Batch,
   Spring Integration, Spring Remoting, Spring WS, Spring REST, Spring JMS and XA transactions.

## Spring Batch

1. [Parallelizing batch jobs](/en/2012/12/parallel-processing-with-spring-batch/): based on experience with a batch job
   that indexes data into the Elasticsearch search engine, this article explains step by step how to implement 2 of the
   parallelization and partitioning techniques natively provided by Spring Batch.
1. [Spring Batch cleans up after itself](/en/2012/06/spring-batch-cleans-up-after-itself/): a tasklet that cleans up the Spring Batch history.
1. [Elasticsearch indexing with Spring Batch](/en/2013/11/elasticize-the-musicbrainz-database-on-openshift/): indexing the MusicBrainz
   music database illustrates the use of tasklets to delete, create and configure an Elasticsearch index.
   A JDBC reader, a processor and an Elasticsearch writer are also put to work in a chunk-oriented tasklet.
1. [Spring Batch case study](/en/2015/02/spring-batch-workshop-case-studies/): slides sharing lessons learned from migrating
   an existing batch job to Spring Batch.

## Spring Boot

1. [Introduction to Spring Boot](/en/2016/10/introduction-to-spring-boot/): slides presenting the main principles of Spring Boot,
   demystifying how auto-configuration works, then showing how Spring Boot makes testing even simpler.
1. [Migrating to Spring Boot](/en/2016/08/migrating-to-spring-boot/): the steps needed to migrate the Spring Petclinic demo application
   from Spring Framework to Spring Boot.
1. [Migrating from Spring MVC to Spring WebFlux](/en/2017/12/migrating-from-spring-mvc-to-spring-webflux/): a case study on migrating
   a demo application based on Spring Boot 2.
1. [An application skeleton generator based on Spring Initializr](/en/2022/07/application-skeleton-generator-based-on-spring-initializr/):
   how to create a specialized version of Spring Initializr, using the configuration of the openapi-generator-maven-plugin as an example.

## Spring MVC

1. [HTML 5 validation with Spring MVC and Bean Validation](/en/2014/09/html5-validation-with-spring-mvc-and-bean-validation/):
   how to extend the Spring MVC _InputTag_ JSP tag so that it generates HTML 5 code for client-side form validation
   from Bean Validation constraints (JSR 330).
1. [Demystifying the Spring MVC @SessionAttributes annotation](/en/2014/10/demystifying-spring-mvc-sessionattributes-annotation/):
   combined with the _@ModelAttribute_ annotation, _@SessionAttributes_ can simulate a conversation scope.
   Defining a model, unit testing and freeing memory are all explained.

## Spring Cloud

1. [Microservices architecture with Spring Cloud](/en/2018/10/microservices-architecture-with-spring-cloud/): discover how to build
   a microservices architecture with Spring Cloud, Netflix OSS, Zipkin and Docker.
1. [Moving off Spring Cloud Netflix](/en/2019/11/paying-off-spring-cloud-netflix-technical-debt/): lessons learned from paying down the
   technical debt of Spring Cloud Netflix, migrating from Zuul 1 to Spring Cloud Gateway, from Ribbon to Spring Cloud LoadBalancer
   and from Hystrix to Spring Cloud Circuit Breaker / Resilience4j.

## Spring Framework

1. [Configuring Spring in Java](/en/2014/06/configure-spring-in-java/): how to configure the application context of a Spring
   application in Java, without XML. The @Configuration, @Bean, @Import, @ComponentScan, @Scope and @EnableXXX annotations are described.
   A demo application and a unit test based on Spring MVC, Spring Security, Spring Data JPA and Hibernate illustrate the article.
1. [Architecture of an indexing engine](/en/2013/02/architecture-of-an-elasticsearch-indexing-middleware/): the architecture used to index data
   into Elasticsearch, with Spring AOP intercepting data updates and Spring Integration indexing them in real time.
1. [DbSetup, an alternative to DbUnit](/en/2013/09/dbsetup-an-alternative-to-dbunit/): what the DbSetup framework offers to populate
   a database, and how to integrate it with Spring Test, notably by using the rollback pattern.
1. [JBoss 5 VFS 2 support in Spring 4](/en/2014/04/jboss-5-vfs-2-support-in-spring-4/): presentation of the
   [spring4-vfs2-support](https://github.com/arey/spring4-vfs2-support/) project, which makes it possible to deploy an application
   based on Spring Framework 4.0 to JBoss AS 5 or JBoss EAP 5.x.
1. [Modern Enterprise Java Architecture with Spring 4.1](/en/2015/04/18-sets-of-notes-from-devoxx-france-2015/): notes from the talk given
   by Juergen Hoeller at Devoxx France 2015 on the state of the art of Spring-based applications and the new features of
   Spring Framework 4.0 and 4.1.
1. [Moving off the ehcache-spring-annotations project](/en/2014/12/migrating-from-ehcache-spring-annotations-to-spring-cache/): a guide to migrating
   from the ehcache-spring-annotations project to the cache support of the Spring Framework.
1. [The Spring portfolio and the basics](/en/2014/11/spring-workshop-1-spring-portfolio-and-basics/): slides from a workshop that explores
   the wealth of the [Spring portfolio](http://spring.io/projects) and introduces the fundamentals of the Spring Framework.

## Spring Petclinic

1. [Discover the Spring Petclinic forks](/en/2016/12/discover-the-spring-petclinic-forks/): this article starts with a technical presentation
   of the Spring Petclinic demo application, then gives an overview of the forks gathered in the Spring Petclinic GitHub organization:
   React, AngularJS, microservices with Spring Boot, plain old Spring Framework...
1. [A Docker image for Spring Boot Petclinic](/en/2016/11/docker-image-for-spring-boot-petclinic/): how to build a Docker image of
   Spring Petclinic with the docker-maven-plugin developed by the Spotify team.
1. [Discovering Kotlin by migrating a Spring Boot webapp](/en/2017/09/discover-kotlin-by-migrating-a-spring-boot-webapp/): a guide to
   migrating the Spring Petclinic demo application from Java to Kotlin.
1. [Integrating a chatbot into a Java webapp with LangChain4j](/en/2024/11/integrating-a-chatbot-into-a-java-webapp-with-langchain4j/):
   a step-by-step guide to integrating a virtual assistant into a Java business application with the LangChain4j framework,
   its Spring Boot starter and the OpenAI and Azure OpenAI LLMs.
