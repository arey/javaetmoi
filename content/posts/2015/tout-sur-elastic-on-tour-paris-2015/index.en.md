---
author: Antoine Rey
categories:
  - conference
date: "2015-11-13T13:00:47+00:00"
toc: true
thumbnail: /logo/logo-elastic.svg
featureImage: elasticon-patis-2015-keynote.jpeg
featureImageAlt: "Keynote at the Elastic{ON} Tour Paris 2015"
usePageBundles: true
summary: |-
  Out of 12 dates worldwide, the 3rd stop on the European leg of the [Elastic{ON} conference](https://www.elastic.co/elasticon) tour
  took place on November 5, 2015 in Paris.

  I was able to attend thanks to an invitation from [Adelean](http://adelean.com/).
  For all of you who were not so lucky, this post is my way of sharing the day with you.

  ![Keynote at the Elastic{ON} Tour Paris 2015](/2015/11/tout-sur-elastic-on-tour-paris-2015/elasticon-patis-2015-keynote.jpeg)
tags:
  - bigdata
  - elasticsearch
  - kibana
  - logstash
  - spark
title: All about the Elastic{ON} Tour Paris 2015
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/11/all-about-elastic-on-tour-paris-2015/

---
Out of 12 dates worldwide, the 3rd stop on the European leg of the [Elastic{ON} conference](https://www.elastic.co/elasticon) tour
took place on November 5, 2015 in Paris.

I was able to attend thanks to an invitation from [Adelean](http://adelean.com/).
For all of you who were not so lucky, this post is my way of sharing the day with you.

## A deep dive into the product and the roadmap

### Keynote by Shay Banon

![Elastic logo:left](logo-elastic.webp)
As the creator of the Elasticsearch search engine, Shay Banon was the natural choice to open the day.
It was an opportunity for Shay to look back on the origins of this brainchild.
The story of Elasticsearch began 15 years ago with a **cooking application** called iCook, which Shay had developed for his wife.
Built on Spring, Hibernate and Eclipse RCP, its central feature was the search bar located on the home page.
Shay very quickly realized that SQL was not suited to full-text search, and therefore adapted the architecture to use Apache Lucene.
Seeing that its high-level API could address use cases other than cooking, Shay open sourced it under the name **Compass**.
For a user, Shay reminds us, search has to be fast. It is in fact the pride of Google, which displays the execution time of its queries.
Time went by. 5 or 6 years ago, the volume of data to index grew considerably.
Shay was faced with new problems: distributing the data and handling failures. A new project was then started.
After 5 months of development, Shay open sourced it under the name **Elasticsearch** (ES).
Very quickly, the adoption of ES exceeded all of Shay's expectations. Its popularity exploded. An ecosystem was built around it.
Together with Steven Schuurman and Simon Willnauer, Shay then decided to found the Elasticsearch company,
which was recently renamed **Elastic**.

A few figures followed:

- A community of 35,000 members
- 120 user groups spread across 80 cities
- 32,000 commits on the Elasticsearch-Logstash-Kibana (ELK) stack
- 35,000,000 downloads

In France, David Pilato has contributed greatly to the success of ES.
Shay was impressed by everything David had done on ES and quickly brought David on board.
Today, ES is made up of engineers from all walks of life, including a few French people
(by the way, I bumped into [Tanguy Leroux](https://github.com/tlrx) again at Elastic{ON}).
Needs very quickly emerged around Elasticsearch. Data visualization was made possible by Kibana. Data indexing was made easier by Logstash.
And, more recently, Packetbeat made it possible to capture network traffic. These 3 projects have joined Elastic.
Today, the **Core Elastic Stack** is made up of the following 4 products:

- UI: **Kibana**
- Store, Index, Analyze: **Elasticsearch**
- Ingest: **Logstash**, **Beats**

On top of this stack come **extensions**, including commercial products such as **Marvel**.

The keynote ended with a list of companies that use Elastic solutions and need no introduction:

- **Wikimedia**: Elasticsearch is the backbone of Wikipedia
- **Mozilla**: to detect security threats, the ELK stack makes it possible to analyze 300 million events per day in real time.
- **NASA**: 30,000 messages and 100,000 documents sent 4 times a day by the Mars Rover in order to optimize its mission
- **Verizon**: 500 billion documents for real-time log analysis

Players well known to developers, such as GitHub or Stack Overflow, were not mentioned.

### Elasticsearch 2 by Clinton Gormley

Team Leader of Elasticsearch, Clinton Gormley has a background as a **Perl developer**.
Clinton is one of the very first Elasticsearch users and contributed to growing the community on IRC and the mailing list.

Clinton began the talk with a reminder of what ES is.
It is above all an abstraction layer that makes it possible to **distribute** indexing and queries across several Lucene indexes.
ES must detect failures. The idea is to be able to use ES in the same way, whether locally on a development machine or on a 500-node cluster.
From the very beginning, a great deal of effort went into the API, to make it easy to use for developers, whatever their programming language.
A little later in the day, a Java developer confirmed to me that they gave this API 5 stars.
Real-time search and analytics is also a central feature of ES. Aggregations were created with this in mind.
Clinton moved on to the new features of **Elasticsearch 2.0**, released the previous week:

1. Improved **handling of failing nodes** and **recovery** time.
1. **Durable writes**: when a document is indexed, ES now guarantees that an fsync is performed on the disk.
1. Use of the **Java Security Manager** to prevent hackers from exploiting security vulnerabilities.
1. To reduce network traffic on large clusters, shard states are sent as **deltas**.
1. Better **index compression** by using the new features of Lucene 5.0.
1. Reduced **heap usage** in favor of direct memory access (off-heap). **Doc values** enabled by default.
   Their caching is handled by the filesystem cache (much better than the JVM can do it). Performance gains with a smaller heap.
1. Automatic **caching** and **segment merging** are smarter.
1. Simplified **Query DSL**, dropping filters in favor of queries.

The **aggregation pipeline** is a major feature of Elasticsearch 2.0. Adrien Grand came on stage to tell us about it.
Elasticsearch 1.0 had introduced **aggregations**, the successors to facets.
The aggregation pipelines of Elasticsearch 2.0 make it possible to aggregate aggregated data.
In other words, they let you combine the results of several aggregations (e.g. compare 2 averages).
Several operations are available: derivative, cumulative sum, moving average, min/max/avg/sum...

Clinton ended the talk with the Elasticsearch roadmap:

- Complete rewrite of geolocation: less disk space and better speed.
- [Query Profiling](https://github.com/elastic/elasticsearch/pull/12974): makes it easier to diagnose the cause of a slow query.
  Visually, a pie chart shows where the time is being spent.
- Administration:
  - Reindexing API: having to reindex data is a recurring need. Change the mappings, reindex the data... in the background.
  - [Task management API](https://github.com/elastic/elasticsearch/issues/6914): makes it possible to track and interact with
    the processing performed by ES in the background (e.g. reindexing)
- Enrichment & Computations
  - Simplify the pipeline that feeds the index
  - [New scripting language](https://github.com/elastic/elasticsearch/issues/13084). Proprietary, it was designed to make the cluster more reliable.

### Kibana 4 by Boaz Leskes

Boaz, a Software Developer at Elastic, explained that Kibana 4 is a complete rewrite of Kibana 3. Here are the new features, grouped by theme:

- Powerful Analytics
  - Added support for aggregations
  - New analysis functions
- Robust Deployment
  - Kibana comes with a backend server (Node.js). This means you no longer have to expose your Elasticsearch cluster on the Internet.
  - Finer-grained security
- Flexible Architecture
  - Modular design
  - Modern front-end framework
  - Charts rendered with the D3 framework
- Customization
  - Customizable map
  - Formatters for fields
  - Field formatters
- Administration
  - Kibana server status page
  - Configurable log level

### Ingest by Shay Banon

The term "**Ingest**" refers to extracting data and pushing it into ES.

The strength of Logstash 1 came from the number of existing plugins, which made it possible to handle many use cases.
There are indeed more than 200 plugins. And new ones come out regularly: Kafka, JDBC, HTTP and Salesforce.

Released on October 28, 2015, **Logstash** **2.0** brings the following new features:

- Performance and resilience
  - Consistent shutdown across plugins
  - Performance multiplied by 3 on the grok, useragent, geoip and JSON plugins.
- By default, Logstash 1 used only a single core for filters. Version 2 now uses half of the server's cores.

A few announcements were then made about the **future features** of Logstash:

- Use of queues
  - Persistent
  - Variable in size
  - With Dead Letter Queue management
- Management and security
  - Health monitoring
  - Centralized management
  - Offline plugin installation

Shay reminded us of the dual nature of Logstash: being very lightweight as an agent (using as little CPU as possible)
while consuming as many resources as possible as a server.
From now on, Logstash will be confined to the server side.
Its replacement on the client side is **[Beats](https://www.elastic.co/products/beats)**, a very lightweight API for collecting data.

Several projects built on top of Beats can be found in the elastic GitHub organization:

- **[Packetbeat](https://github.com/elastic/packetbeat)**: a network analyzer supporting the HTTP, MySQL and PostgreSQL protocols
  (with ICMP and AMQP coming soon).
- **[Topbeat](https://github.com/elastic/topbeat)**: indexes the CPU usage of an OS's processes (Windows, Mac OS X and Linux are supported).
- [**Filebeat**](https://github.com/elastic/filebeat): ships files (e.g. logs), replacing logstash-forwarder.

Following the example of **Metricsbeat**, new projects based on Beats will see the light of day.

### Extensions by Steve Mayzak

Steve introduced himself as a Solutions Architect Team Lead. The session presented various Elasticsearch extensions.
They are commercial products, included at no extra cost when you subscribe to ES support.

A recurring need among customers was to secure their data. That is now possible with **Shield**:

- Login / password protection
- Document-level and field-level restrictions
- Interfaces with corporate SSO solutions
- ES now accepts user logins

Soon, Shield will improve its integration with a configuration API and Kibana support.

**Watcher** is an extension for managing alerts and notifications:

- Setting up alerts tied to your data
- Flexible notifications

**Marvel** is used to monitor, diagnose and optimize an ES cluster. Changes in Marvel 2.0:

- Redesigned to take advantage of Kibana 4
- Easier to use

The future of Marvel: monitoring of Logstash, Kibana and Beats

**Upcoming extensions** are already on Elastic's roadmap:

- Graph API and UI
- Cluster replication across several data centers (example use: Disaster Recovery)
- Using ES for Machine Learning

### Found: Elasticsearch as a Service by Morten Ingebrigtsen

 [**Found**](https://www.elastic.co/found) was presented as the only full service hosting Elastic products.
As a guarantee of quality for IT departments, its support is provided by the ELK development team.
Based on Docker, it comes in 2 plans: Standard and Premium.
The Found on Premise offering packages the whole ELPK stack for deployment on a private or public cloud.

### Elasticsearch for Apache Hadoop

Costin Leau, an engineer at Elastic, came to talk to us about the product
**[Elasticsearch for Apache Hadoop](https://www.elastic.co/products/hadoop)**.
Costin began by reminding us that the Hadoop ecosystem is vast: Hive, Storm, HDFS, Cloudera, Hortonworks.

The integration between Hadoop and ES was designed to work both ways:

1. ES => Hadoop: backing up data to HDFS + querying ES from Hadoop
1. Hadoop => ES: indexing data directly into ES

Hadoop has come a long way since its early days.

**Hadoop 0.20.x/1.x:**

1. storage (HDFS)
1. and the Map / Reduce framework to extract and process data in a distributed way

Hadoop was then a difficult product to get to grips with. Cascading and Hive were created to make it easier to use.

**Hadoop 2.x**:

Between HDFS and Map / Reduce, the introduction of
the [YARN](http://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YARN.html) layer opened Hadoop up to processing other than Map / Reduce.

**ES-Hadoop** is certified to work with the main Hadoop distributions: Cloudera, Hortonworks, MapR, Concurrent, Databricks.

Costin continued the talk with a slide showing an example of integrating Spark and ES with Scala.
An [introduction to Spark](/en/2015/04/introduction-to-apache-spark-in-java-at-devoxx/) was needed to understand it.
What I took away from it is that importing the _org.elasticsearch.spark_ package of ES-Spark adds 2 methods to `SparkContext` and to RDDs:

1. `esRDD` to load an RDD from ES
1. `saveToEs` to write an RDD to ES

The ES RDD supports Spark SQL. At runtime, the Spark SQL is converted into ES Query DSL.
Finally, no setup is needed to run the code given as an example (no specific ES settings).

The ES-Hadoop roadmap is as follows:

- Support for aggregations
- Integration with Marvel
- Machine Learning: using known information in Spark. Since Hadoop workers do not communicate with each other,
  sharing data will lighten the overall workload

## Experience reports

The afternoon was devoted to various experience reports on rolling out Elasticsearch in large companies:
Orange, ERDF (the French power grid operator), Natixis, PSA and AXA.

### How Orange is moving its French web search engine to Elastic products

Since 1996, Orange has offered on its portal a search engine aimed at French-speaking Internet users. The engine offers themed searches.
Behind each themed search,
there is a [different proprietary technology.](https://www.elastic.co/blog/how-elasticsearch-helped-orange-to-build-out-their-website-search)
Since 2013,
[Orange has been gradually migrating all these themed engines to Elasticsearch](http://blog.lemoteur.fr/pourquoi-le-moteur-de-recherche-dorange-est-un-utilisateur-delasticsearch/).
The 1st themed engine went into production in 2014.
In early 2016, the 1.2 billion URLs analyzed by Orange will be handled by Elasticsearch.

As soon as web pages are crawled, a quality indicator is computed from the URL.
Technically, Orange maintains a file containing regular expressions (regex) that detect whether a page is in French, contains spam...
The regexes are used to tag URLs with labels. Each label has a corresponding score. The URLs can be browsed in Kibana.
The relevance of the results is not limited to the TF/IDF of ES. Orange performs graph computations.

The technical architecture chosen by Orange is as follows:

- Dockerized architecture
- 6 ES clusters, each handling 200 million URLs
- Each cluster is made up of 13 machines
- Node breakdown within a cluster: 3 client nodes and 10 data nodes

The performance on **ES 1.5** was obtained empirically, through several trials with different settings. Here are the notable values they settled on:

- Filter cache size: 20%, 30%, 60%
- Number of machines: 10 (better than 20). Adding machines caused overhead when aggregating the results.
- Number of _processors_: not tuned (they do not know whether this setting is related to the use of Docker or not)
- JSON parser: RapidJSON library (C++)
- Number of shards: 20. Two shards per machine allowed efficient use of the CPU.
- Number of replicas: 0 (there is no point in replicating in their case)
- Amount of RAM: 48 GB. Going from 8 to 48 increased performance, without doubling it.
  They can go back down to 8 GB if they need to free up hardware resources.
- Aggregation in 2 queries: the 1st to retrieve the document IDs, and the 2nd to fetch the desired fields
- The 3 client nodes determine which data node the documents should be indexed on.

Jean-Pierre Paris explained that the upgrade to Elasticsearch 2 will require revisiting these settings and running the benchmarks again.
To be usable, the collection of test results demands rigor. Orange developed a tool specifically for its benchmarks.
They plan to obtain a License Agreement from Elastic so that they can commit on GitHub (CCLA).

To finish, here are a few figures on indexing:

- 1.2 billion documents to index
- 4.2 TB of index
- Indexing time of 2 hours 45 minutes (with their old system, it was 10 or 12 hours)

### Centralizing large volumes of logs at ErDF

Vladislav Pernin, an architect at ErDF, presented the architecture based on the ELK stack, Kafka and Ansible that was chosen to manage its logs.
[The slides are available on Speaker Deck](https://speakerdeck.com/vladislavpernin/elastic-on-tour-paris-centralisation-de-grands-volumes-de-logs).

Context:

- Many servers
- Distributed & asynchronous architecture
- Limited access to logs

Use cases:

- Monitoring the environments: from dev to prod
  - A button to create issues in Jira with the full context of the log
- Bug search patterns. Example: since when has this exception been occurring?
- Proactive auditing (sequences of logs)
- Tracing a user's path
- Business statistics: feature usage rates
- Monitoring the 35 million smart electricity meters currently being rolled out

A few figures:

- In production for 4 years.
- 8 projects, 50 environments, 900 servers
- 65 types of logs
- 1.1 billion docs & 290 GB of disk space
- 250 logs / second

Vladislav went on to share their experience with each of the technical solutions they put in place.

**Logstash**

In 2011, the choice of Logstash was driven by:

- Its smart tail
- Its wealth of features
- Its easy installation
- How easy it is to create a patch while waiting for the dev team to take it into account

Vladislav gave 3 pieces of advice about grok:

- Unit test
- Performance tests to fine-tune the regexes
- Multiply the nodes for horizontal scalability

Problems encountered:

- Still young and evolving
- Possible data loss (non-persistent queue)
- 40 seconds to start up
- Partial log lines when writing logs (on Apache), due to a problem with Linux inodes

**Kafka**

Logs were initially transported via RabbitMQ.
Above 5,000 logs/s, RabbitMQ could no longer handle the load.
Switching to Apache Kafka made it possible to reach a throughput of 200,000 logs/s without tuning.
Despite a few teething problems, Kafka is robust, persistent and scalable.
Java applications now send their logs directly in JSON format (Kafka appender for Logback. Kafka is shaded to avoid version conflicts).
As a result, they no longer need to log to the filesystem.

**Elasticsearch**

Its strengths according to Vladislav:

- Mature tool
- Large community
- Good-quality documentation
- Easy installation
- Frequent releases, easy upgrades

When it was chosen in 2011, ES was still in its infancy.

A few problems

- On old versions: sorting, corrupted indexes, OutOfMemory
- Recovery takes too long
- RabbitMQ river replaced by Logstash in direct push
- Fluctuating volume but fixed sharding
- No native support for security (Shield as a commercial product)
- New mapping only taken into account at index rotation

Query API:

- Powerful but complicated
- Joins are impossible, for developers coming from the SQL world. An ES document must indeed be self-contained.

Mapping:

- You need to know the type of search in order to define the mapping

Good performance on SAN and VMs.

In 2011, the Logstash UI did not work and the Kibana one was unusable. ErDF therefore developed its own proprietary UI.
Today, they would go with Kibana.

Work to be done on log quality:

- Standardizing the structure
- Using a correlation ID: makes it possible to follow calls from one system to another
- Enrichment: environment, project, application

Their deployment is automated with Ansible.
ErDF chose to run grok on the server rather than on the clients.

To monitor this architecture, they generate a log every 5 seconds on each machine and then check that it is present in ES.

In the future, the volume will be multiplied by 100.

### How Natixis Financement enriched its customer view with Elasticsearch

Natixis is the financing bank of the Banque Populaire Caisse d'Epargne group. It sells personal loans and revolving credit.
This entity now has 6 million customers.

While developing a workstation application for customer advisors,
they needed to aggregate data (interactions with customers) coming from around ten applications.
The data is received through different channels: text messages, website, phone calls...
And it is collected both by batch (importing CSV files) and in real time (REST web services).
Their functional requirement was to be able to access it both through a web service
and through a multi-criteria search UI built into the workstation application.
The project was completed in 4 months (from March to June 2015).

A few figures:

- 350 users
- 10 search criteria: customer ID, branch, date, contact channel, reason for the interaction, customer name...
- Response time < 3 seconds
- Growing volume of data: several tens of millions by 2017

No confidential data is stored in ES.

### Kibana, efficiency at PSA

Alexandre Fricker, a Big Data architect at PSA Peugeot Citroën, began the talk by confiding that PSA
has only allowed the use of open source components since 2006.
In 2015, their development stack was open sourced.
Elasticsearch has been used on a small scale since 2011 for log management.
In 2013, Alexandre gave a demo of Elasticsearch to 4 BUs.
Following this demo, 20 ES projects were developed in 2014.
ES is used in several areas: centralized logs, quality of service measurement, geolocation by IP (identifying denial-of-service attempts).
In 2015, no fewer than 75 projects are being carried out with ES.
Its usage is diversifying even further: maintenance of the production line at the Poissy plant, failure analysis.
A presentation of Elasticsearch was given to the CIO and the Industrial Operations department.
In 2016-2017, the plan is to roll out systematically the uses demonstrated in 2015.
New uses are still possible:

- Processing security logs
- Document indexing and search
- Big Data: data coming from connected vehicles
- Metrics closer to real time
- Building management systems, manufacturing and logistics

The technical architecture is simple. All the projects are hosted on an 8-node cluster.
1 index is created per project.

### Panel discussion with Axa

Fabien Janssens, IT Solution Design at Axa, wrapped up the day with a session in question and answer format.
Fabien reminded us that data is at the heart of Axa's business. Their core data is their customers and their contracts.
AXA's information system suffers from a major legacy technology problem caused by successive mergers and acquisitions.
In 2013,
Axa created a [Data Innovation Lab](http://www.latribune.fr/entreprises-finance/banques-finance/20140605trib000833675/axa-se-lance-dans-le-big-data.html).
Its first project was the creation of a **Data Lake**.
All the data from the information system is kept there forever, unprocessed. This lake can be seen as a giant disk. The data history is preserved.

Apache Spark is used to process the data and make it talk. Fraud detection and marketing are 2 use cases among others.
One Data Lake is created for each category of data. Their first Data Lake was devoted to customers. Axa modeled one JSON document per customer.
This document is enriched with the new data sources connected to the Data Lake. In total, 3 million customers are listed.
And all the fields are indexed. The scoring performed by Spark is fed back into ES.
Technically, the ES cluster runs with 3 nodes.
The next Data Lake will be dedicated to products.
