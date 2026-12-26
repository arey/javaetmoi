---
_edit_last: "1"
_wp_old_slug: up-to-date-spring-framework-petclinic-presentation
author: Antoine Rey
categories:
  - spring
date: "2017-02-10T07:40:20+00:00"
guid: http://javaetmoi.com/?p=1672
parent_post_id: null
post_id: "1672"
post_views_count: "5788"
thumbnail: logo/logo-spring-framework.svg
tags:
  - aop
  - bootstrap
  - ehcache
  - hibernate
  - jpa
  - junit
  - less
  - spring-framework
  - spring-mvc
  - transaction
  - webjar
title: Up-to-date Spring Framework Petclinic presentation
# No leading slash: Hugo then adds the /en/ prefix. The former address redirects here from static/ (a Hugo alias would stay under /en/).
url: 2017/02/spring-framework-petclinic-presentation/

---
Spring Petclinic is a sample application that has been designed to show how the Spring Framework can be used to build simple but powerful database-oriented applications.
The « canonical » version of Spring Petclinic is based on Spring Boot and Thymeleaf. But many forks exist: distributed version (microservices) built with Spring Cloud, React, AngularJS. The fork we are talking about is named **Spring** **Framework** **Petclinic**. It maintains a Petclinic version both with a **plain old Spring Framework configuration** and a **3-layer architecture** (i.e. presentation --> service --> repository).

Over the last 3 years, the community has committed a lot of improvements: Bootstrap 3 migration, PostgreSQL support, alternative Java configuration, LESS, switch to the Spring IO Platform, stateless architecture, SQL optimizations, unit tests, templating with JSP tags.

The **slides** Michael Isvy shared 4 years ago have just been updated with all those new features. You may have a look. It covers a lot of interesting topics: software architecture, domain model presentation, data access, Spring profiles, caching, transaction management, exception handling, AOP, exception handler, validation, webjars, Java configuration, unit testing and so on.

{{< slideshare src="https://www.slideshare.net/slideshow/embed_code/key/gtjlzyEjjZGbbV" >}}
