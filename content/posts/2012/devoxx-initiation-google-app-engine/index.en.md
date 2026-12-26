---
author: Antoine Rey
categories:
  - conference
date: "2012-04-20T20:17:10+00:00"
thumbnail: /logo/logo-google-app-engine.jpg
usePageBundles: true
summary: |-
  During the first morning of **Devoxx France**, I was able to attend a **Hands-on-Lab** providing an **introduction to the SDK**
  and to the **Google App Engine** platform.

  Entitled "[Le Président est ...](http://www.devoxx.com/pages/viewpage.action?pageId=6128177)" (The President is ...) \[1\],
  this code lab was co-hosted by [Didier Girard](http://www.devoxx.com/display/FR12/Didier+Girard) (SFEIR),
  [Ludovic Champenois](http://www.devoxx.com/display/FR12/Ludovic+Champenois) (Google),
  [Martin Görner](http://www.devoxx.com/display/FR12/Martin+Gorner) (Google)
  and [Patrice de Saint Steban](https://twitter.com/#!/patoudss) (SFEIR).
  It consisted of developing, in 3 hours, a website meant to announce the name of the new French President on the evening of May 6, 2012.
  There was just one constraint: handling potential traffic of 50 million users
  and being able to withstand **a peak load of 2 million users** at around 8 p.m.
  As an example, a [demo application](http://electionfr2012.appspot.com/) \[2\] was already available online.

  Topical, and quoting figures that would excite any architect, this code lab was the perfect opportunity to get started with Google App Engine.
  In this post, I will tell you what I learned there and give you access to the source code, which you in turn will be able to deploy on Google's PaaS.

  ![Hands-on-Lab "Le Président est ..." at Devoxx France 2012](/2012/04/devoxx-initiation-google-app-engine/2012-04-18-11.56.37.jpg)
tags:
  - app-engine
  - bigtable
  - cloud
  - devoxx
  - google
  - html-5
  - java
  - nosql
  - objectify
  - paas
title: Introduction to Google App Engine
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2012/04/introduction-to-google-app-engine-at-devoxx/

---
![Google App Engine logo:right](/logo/logo-google-app-engine.jpg)
During the first morning of **Devoxx France**, I was able to attend a **Hands-on-Lab** providing an **introduction to the SDK**
and to the **Google App Engine** platform.

Entitled "[Le Président est ...](http://www.devoxx.com/pages/viewpage.action?pageId=6128177)" (The President is ...) \[1\],
this code lab was co-hosted by [Didier Girard](http://www.devoxx.com/display/FR12/Didier+Girard) (SFEIR),
[Ludovic Champenois](http://www.devoxx.com/display/FR12/Ludovic+Champenois) (Google),
[Martin Görner](http://www.devoxx.com/display/FR12/Martin+Gorner) (Google)
and [Patrice de Saint Steban](https://twitter.com/#!/patoudss) (SFEIR).
It consisted of developing, in 3 hours, a website meant to announce the name of the new French President on the evening of May 6, 2012.
There was just one constraint: handling potential traffic of 50 million users
and being able to withstand **a peak load of 2 million users** at around 8 p.m.
As an example, a [demo application](http://electionfr2012.appspot.com/) \[2\] was already available online.

Topical, and quoting figures that would excite any architect, this code lab was the perfect opportunity to get started with Google App Engine.
In this post, I will tell you what I learned there and give you access to the source code, which you in turn will be able to deploy on Google's PaaS.

[![Hands-on-Lab "Le Président est ..." at Devoxx France 2012](2012-04-18-11.56.37.jpg)](2012-04-18-11.56.37.jpg)

**Overview of Google App Engine**

App Engine is an application server designed for the Cloud. Historically aimed at Python applications, it now targets Java applications.

The App Engine SDK lets you develop an application, test it and then deploy it to the Cloud. It also offers a minimalist administration console.

Good to know: deployment is done over the HTTP protocol. It can therefore get through corporate proxies and firewalls.

The so-called RUN part gives access to many services: NoSQL database (the famous BigTable that inspired HBase), MySQL database,
authentication (Google's SSO), CRON, task queue, channel, images, mail (sending and receiving!!), MemCache, XMPP, URLFetch, BlobStore
and soon FullText Search (announced at the last Google IO).
The speakers emphasized the **URLFetch service**, which lets you use Google's infrastructure to retrieve HTTP pages.
Crawling the web is Google's core business. With its caching and domain name resolution systems,
it is therefore probably the most optimized stack in the world.

**Focus on the DataStore**

So what is the DataStore? It is Google's NoSQL solution based on BigTable.
You can think of it as a **big HashMap** in which you store documents in any format: XML, JSON, String, CSV...
It is up to the developer to handle the marshalling of the data when persisting it.
Each document has an identifier and can have several indexes. Indexes are used to perform searches; they are typed and can be multi-valued.
As in the relational world, creating an index has a cost. That is why Google charges for them.

The DataStore is optimized for the best possible read performance. It takes care of data replication, concurrent access and scaling.

One point to watch: where clauses are limited to a single comparison order.
This leads to some sophisticated workarounds: interval-based classification systems, geographic coordinates converted from 2D to 1D.
The DataStore can be manipulated using a Java API that is easy to pick up but basic.
The [Objectify](http://code.google.com/p/objectify-appengine/) \[3\] project adds an ORM layer on top of it, using the JPA annotations.

**AppEngine architecture**

Applications hosted on Google App Engine are hosted in the same Data Centers and on the same physical servers as Google applications
such as Google Search, Google Mail, Google Docs...
Applications deployed on AppEngine therefore benefit from Google's infrastructure, which is reputed to be reliable, robust and highly scalable.

Originally, the AppEngine architecture was based on a so-called **"system 2000" architecture**: user sessions in RAM with sticky load balancers.
Many problems resulted from this: server shutdowns, insufficient memory, slow load balancing, scalability issues.

The current architecture solves these problems: stateless instances, state in a MemCache and persistence in a DataStore.
As on Amazon EC2, Google's **load balancers** are configured as simply as possible, in **round robin**,
which makes them **10x more efficient than sticky sessions.**

**How the hands-on exercises went**

Code lab participants were required to bring a laptop equipped with the following **prerequisites**:

- JDK 6
- Eclipse Indigo 3.7, JEE edition (the basic edition works, but you will have to forget about JSP syntax highlighting, for example)
- Google Plugin for Eclipse 3.7 and Google App Engine Java SDK 1.6.4,
  available from the [Google plugin repository for Eclipse](http://dl.google.com/eclipse/plugin/3.7) \[4\]
- A Gmail account

Of course, the organizers were ready for any eventuality: a USB stick containing all these tools was at our disposal.
It also contained the
[slides of the hands-on exercises](http://code.google.com/p/devoxx-france-appengine/source/browse/#svn%2Ftrunk%2FLePresidentEst%20presentation) \[5\].
Oh, surprise: the slides, in **HTML 5 format,** were made with the open source
[Google HTML5 slides template](http://code.google.com/p/html5slides/) \[6\] project.
Impressive, but not quite there yet: navigation that requires mixing keyboard and mouse, display bugs,
Google Chrome needed to get past the first slide, rendering bugs with the graphics cards of Sony VAIOs...

Well thought out, the exercises introduce us step by step to the use of the SDK and to the various services of Google's Cloud:

1. Creating and then configuring an **Eclipse project** for AppEngine
1. Developing a comment submission form in **JSP**
1. **Running** the application **locally**
1. **Deploying** to the Google AppEngine infrastructure
1. Using AppEngine's **UserService** to authenticate users with their Gmail account
1. Persisting the comments in the **DataStore** using the Java API
1. Migrating the persistence layer to **Objectify**
1. Optimizing the rendering of the page with the comments cached thanks to the **MemCache** service
1. Creating a servlet whose invocation is scheduled by the **CRON service**

During the code lab, that is as far as I got. [My first Google AppEngine site](http://lepresidentantoine.appspot.com/) \[7\] was online.
Of course, the fastest participants could go even further: shared counter, index management, file upload, receiving and reading an email.

During the development phase, following what I thought was an anomaly, I learned that when a piece of data is persisted in BigTable,
you are not certain to find it immediately afterwards when you run a read query against BigTable. Indeed, there is a **propagation delay**.
I must admit this is rather disconcerting, especially when your reference is the relational world,
where data committed to the database is immediately available to other clients.
What is more, this phenomenon can be made worse by poor use of the cache.
One reassuring thing though: no need to deploy to AppEngine to notice it, this behavior can be observed from Eclipse.

Before deploying your application, you can specify its version in the appengine-web.xml file.
Up to **10 versions** of the same application can be available **online simultaneously**. Handy for production releases and any rollbacks.
The only thing to keep in mind: all the versions share the same data.

**Conclusion**

In a few hours, I was able to put online a working site written in Java.
Although I had already tried deploying applications on other platforms (CloudBees and Heroku, to name but two), it is still impressive.
Thanks to the Cloud, **deploying Java applications** is becoming **disconcertingly easy**, something that was impossible just a few years ago.
Without being able to rival the PHP world, there are now **many Java hosting providers** and increased competition.
Most of them provide a free environment below a certain load.

This enthusiasm is unfortunately tempered by the **lock-in** observed on AppEngine.
Indeed, the more AppEngine services you use, the more dependent the application becomes on Google's Cloud platform.

References:

1. Presentation of the "Le Président est ..." code lab:
   [http://www.devoxx.com/pages/viewpage.action?pageId=6128177](http://www.devoxx.com/pages/viewpage.action?pageId=6128177)
1. Sample application for the Devoxx code lab: [http://electionfr2012.appspot.com/](http://electionfr2012.appspot.com/)
1. Objectify AppEngine website: [http://code.google.com/p/objectify-appengine/](http://code.google.com/p/objectify-appengine/)
1. Google's Eclipse 3.7 plugin repository: [http://dl.google.com/eclipse/plugin/3.7](http://dl.google.com/eclipse/plugin/3.7)
1. Source code of the sample application and of the presentation:
   [http://code.google.com/p/devoxx-france-appengine/source/browse/](http://code.google.com/p/devoxx-france-appengine/source/browse/)
1. Google HTML5 slides template project: [http://code.google.com/p/html5slides/](http://code.google.com/p/html5slides/)
1. My first Google AppEngine site: [http://lepresidentantoine.appspot.com/](http://lepresidentantoine.appspot.com/)
