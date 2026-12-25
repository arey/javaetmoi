---
author: Antoine Rey
categories:
  - experience-report
date: "2016-06-10T05:32:14+00:00"
thumbnail: logo/logo-java-duke.png
tags:
  - java
title: Java 8 Streams by example
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2016/06/java-8-streams-by-example/

---
Although **Java 8** came out 2 years ago, not every developer has yet had the chance to use, at work,
all the **functional programming** concepts introduced in this major version:
lambda expressions, functional interfaces, default methods, Optional, method references, Streams...
And yet, Java 8 is on our doorstep: application server migration projects are wrapping up, corporate platforms are being updated,
frameworks are taking advantage of these new features (e.g. JUnit 5)...
And we will finally be able to put all these new features to good use. But before that, getting up to speed is a must.
It was with this goal in mind that I recently introduced my colleagues to **Streams**.
Starting from a small dataset (a list of 3 customers),
**I implemented a few business rules both in Java 7 with loops and in Java 8 with Streams**, just to show them the difference.

{{< slideshare src="https://www.slideshare.net/slideshow/embed_code/key/FPrcdFUrK8MNWr" >}}
