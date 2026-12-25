---
author: Antoine Rey
categories:
  - spring
date: "2015-12-07T17:50:46+00:00"
summary: |-
  Every day, many developers use the **Spring Framework** for **dependency injection** and **transaction management**.
  These 2 major features do not take much effort to learn. Even so, the way the framework implements them is complex.
  Out of intellectual curiosity, but also to avoid certain pitfalls and take full advantage of Spring's capabilities,
  it is worth understanding the **internal mechanisms of the framework** we use every day:
  bean **life cycle**, **proxy**, **interceptor**, **post-processor**, bean **factory**, **context hierarchy**, **scope**...
  The slides of this presentation aim to introduce them to you.

tags:
  - spring-framework
title: Under the hood of the Spring Framework
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/12/under-the-hood-of-the-spring-framework/
thumbnail: logo/logo-spring-framework.svg

---
Every day, many developers use the **Spring Framework** for **dependency injection** and **transaction management**.
These 2 major features do not take much effort to learn. Even so, the way the framework implements them is complex.
Out of intellectual curiosity, but also to avoid certain pitfalls and take full advantage of Spring's capabilities,
it is worth understanding the **internal mechanisms of the framework** we use every day:
bean **life cycle**, **proxy**, **interceptor**, **post-processor**, bean **factory**, **context hierarchy**, **scope**...

The slides of this presentation aim to introduce them to you.

{{< slideshare src="https://www.slideshare.net/slideshow/embed_code/key/oIIvl3SYp6fqib" >}}

Topics covered:

- Spring bean post-processors and bean factories
- The transactional interceptor and the pitfalls of the @Transactional annotation
- Resolving ambiguities when injecting beans
- Injecting beans with different scopes
- Spring context hierarchy
- Creating your own annotation
- Pluggable architecture
- Accessing the Spring context
