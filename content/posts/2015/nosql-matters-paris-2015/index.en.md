---
author: Antoine Rey
categories:
  - conference
date: "2015-03-31T16:32:57+00:00"
toc: true
thumbnail: nosql-matters-logo.png
usePageBundles: true
summary: |-
  Having won a ticket through the Elasticsearch user group (many thanks to them once again), I had the opportunity to attend
  a conference dedicated to NoSQL for the first time. Among the hundred or so attendees, I was undoubtedly the biggest novice.
  Granted, I know Elasticsearch fairly well from having implemented it, but the Hadoop ecosystem and NoSQL databases were still very hazy to me.
  So it was the perfect opportunity to deepen my knowledge of the subject and get a breath of fresh air.
  The icing on the cake: this conference let me appreciate the speaking skills of two former colleagues, Bruno Guedes and Lucian Precup.
tags:
  - elasticsearch
  - nosql
title: NoSQL Matters Paris 2015 conference report
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/03/nosql-matters-paris-2015-conference-report/

---
[![nosql-matters-logo:right](nosql-matters-logo.png)](nosql-matters-logo.png)
Having won a ticket through the Elasticsearch user group (many thanks to them once again), I had the opportunity to attend
a conference dedicated to NoSQL for the first time. Among the hundred or so attendees, I was undoubtedly the biggest novice.
Granted, I know Elasticsearch fairly well from having implemented it, but the Hadoop ecosystem and NoSQL databases were still very hazy to me.
So it was the perfect opportunity to deepen my knowledge of the subject and get a breath of fresh air.
The icing on the cake: this conference let me appreciate the speaking skills of two former colleagues, Bruno Guedes and Lucian Precup.

## Keynote

The opening keynote, "**_[NoSQL: The Good, the Bad and the Ugly](http://fr.slideshare.net/NoSQLmatters/rob-harrop-key-note)_**",
was brilliantly delivered by **Rob Harrop**, whom I knew as the co-founder of SpringSource.
After giving a personal definition of NoSQL, Rob set out to explain what was good and not so good about the movement.
Here are the key ideas I took away:

- The diversity of choice and the sophistication of the solutions can be both a strength and a weakness.
- For once, the innovation came from industry and not from basic / academic research.
- To stay competitive, relational databases are trying to adopt features introduced by NoSQL databases.
- For a beginner, it is hard to tell the marketing pitch of the solution vendors apart from the various trolls you can find on the Internet.
  To find your way around, Rob invites us to refer to the articles by Kyle Kingsbury / Jepsen,
  who tortures many NoSQL solutions and pushes them to their limits.

To ease into the NoSQL world, Rob advises us to start with something modest, such as distributed caching or full-text search.
To be on the safe side, a dual run can then be considered.
Rob also stresses that you should first try to get the most out of your relational database.
And for that, I can only recommend the excellent book [SQL Performance Explained](http://sql-performance-explained.com/).

Then came a series of talks on Hadoop, Spark, Elasticsearch, MongoDB, Druid and Cassandra.

## The return of SQL

 [![NoSQL Matters - Lucian Precup](NoSQL-Matters-Lucian-Precup.jpg)](NoSQL-Matters-Lucian-Precup.jpg)

Paradoxically, one of the recurring themes of this conference was **SQL**.
Indeed, unlike in the world of relational databases, no query standard has emerged for NoSQL databases.
Granted, frameworks such as [Hibernate OGM](http://hibernate.org/ogm/) or [Spring Data](http://projects.spring.io/spring-data/)
provide a common framework. But you still have to get to grips with their APIs.
When data scientists want to make this data talk, they need an expressive language. Often coming from BI, they are familiar with SQL.
Both relatively recent,
**[HAdoop With Queries (HAWQ)](http://pivotal.io/big-data/white-paper/a-true-sql-engine-for-hadoop-pivotal-hd-hawq)**
and [**Spark SQL**](https://spark.apache.org/sql/) now make it possible to query petabytes of data using SQL.

To convince us of its effectiveness, Duy Hai Doan, evangelist at Datastax, gave a demo that indexed tweets as JSON
in a Cassandra database and then queried them with Spark SQL.

Bruno Guedes, CTO of Zenika, gave a similar demo with HAWQ.
HAdoop With Query is an implementation of PostgreSQL that natively stores its data in [HDFS](http://hortonworks.com/hadoop/hdfs/).
HAWQ is therefore not a map/reduce technology. It can be seen as an alternative to Hive that supports the ANSI SQL-92 standard.
Together with Hortonworks,
[Pivotal is in the process of open sourcing HAWQ](http://blog.pivotal.io/big-data-pivotal/news-2/pivotal-big-data-suite-open-agile-cloud-ready)
within the [Open Data Platform](http://opendataplatform.org/) (ODP) consortium.
In the talk
"[Back to the future: SQL 92 for Elasticsearch?](http://fr.slideshare.net/lucianprecup/back-to-the-future-sql-92-for-elasticsearch-nosql)",
Lucian Precup, CTO of [Adelean](http://www.adelean.com/fr/solutions.html), explains that many Elasticsearch users wonder
how to rewrite this or that SQL query with Elasticsearch.
The classic case is a developer who wants to migrate business search services implemented until then in SQL or in HQL / Hibernate Criteria.

However, to date, Elasticsearch does not support the SQL syntax (yet?).
To query Elasticsearch, developers have to go through one of its APIs: REST / JSON, Java, JavaScript...

Just as in SQL, there are several ways to query the search engine.
Lucian takes the example of 2 ES queries that return the same result, but the 2nd one is 100x faster than the 1st
because the filter is applied before the search.
Working from examples, Lucian then shows the ES queries equivalent to SQL aggregations (sum, avg, count), group by and having clauses, and joins.
For one SQL query, up to 4 ES operations are needed to get the same result.

## Migrate or rewrite?

The session "**_[From SQL to NoSQL in less than 40mn](http://fr.slideshare.net/NoSQLmatters/tugdual-grall)_**",
presented by Tugdual Grall, MongoDB evangelist, particularly caught my attention.
It covered the reasons for migrating to a NoSQL database: high performance, 99.999% availability (<10 min / year)
but above all, the effort and the difficulties involved in moving from a relational database to a NoSQL database.
Migrating from an Oracle database to Mongo has nothing to do with migrating from Oracle to MySQL.
Such a migration impacts every layer of an architecture:

- **Storage**: relational databases are usually stored on SAN-type equipment, whereas NoSQL databases use local hard drives, a cheap storage space.
- **JDBC**: different drivers, proprietary API, connection pool not provided by the application server.
- **Transactions**: no multi-document transactions with Mongo. Not necessarily a problem, because where 4 SQL queries are needed
  to insert a Product and 3 Features, you will only have to insert a single JSON document.
- **SQL / ResultSet**: no SQL with Mongo, no data returned as a table, and no JOIN.
- **ORM**: possible with Hibernate OGM, but not necessary with Mongo
- **POJO**: watch out for any technical code that might be in there. A well-thought-out software architecture,
  with service and data access layers, reduces the migration effort.

Moving to NoSQL also impacts the various professions of an IT department: Solution Architects, Data Architects,
**System Administrators**, **Developers**, **DBAs**, and more particularly the last 3.
Tug then gets us to think about the following question: **should you migrate an application or rewrite everything?**
There is no standard answer. Both scenarios must be considered and costed.
A migration will be preferred for a well-architected application with few tables.
A rewrite gives you the opportunity to change the architecture (e.g. REST API).
To help us make a decision, Tug shows us a few tools we can rely on:

[![NoSQL Matters - MongoDB](NoSQL-Matters-MongoDB.jpg)](NoSQL-Matters-MongoDB.jpg)

## Wrap-up

In conclusion, this 8th edition of NoSQL matters gave me the chance to meet and talk with NoSQL and Big Data experts.
To my great surprise, I did not come across a single DBA there.
Could it be that the NoSQL world is mostly of interest only to developers and a few sysadmins?

My only regret about this day is that I could not take part in the hands-on session held the day before at Zenika's offices.
Next year, who knows?
