---
author: Antoine Rey
categories:
  - conference
thumbnail: logo-apache-cassandra.png
featureImage: photo-lab-apache-cassandra-devoxx-france-2018.jpg
featureImageAlt: The Apache Cassandra introductory lab at Devoxx France 2018
usePageBundles: true
date: "2018-04-22T15:08:55+00:00"
toc: true
summary: |-
  At **Devoxx France 2018**, I attended the
  **[Introduction to Apache Cassandra Hands-on Lab](https://cfp.devoxx.fr/2018/talk/GVY-2134/Initiation_a_Apache_Cassandra)**.
  Led by Alexander Dejanovski (The LastPickle) and Maxence Lecointe (Ippon), this Lab finally gave me the chance to discover this
  **NoSQL database**, grasp its fundamental concepts, play with a local cluster and write a few CQL queries through its Java client.

  The Lab was built around a slide deck and 5 practical exercises. The **slides**
  [Devoxx France - Initiation à Apache Cassandra - Avril 2018.pdf](https://github.com/thelastpickle/devoxxfr2018/raw/master/Devoxx%20France-%20Initiation%20%C3%A0%20Apache%20Cassandra%20-%20Avril%202018.pdf)
  (in French) and the **exercises** are available in the GitHub repository
  [thelastpickle/devoxxfr2018](https://github.com/thelastpickle/devoxxfr2018/).

  The goal of this post is to let developers who were not lucky enough to attend this Lab benefit from the preparation work of the 2 speakers
  (many thanks to them) by giving it some visibility. You will thus be able to teach yourself Cassandra.
  The explanations given in this post complement the slides but are no substitute for reading them.

  [![Photo of the Apache Cassandra introductory Lab at Devoxx France 2018](/2018/04/lab-initiation-apache-cassandra/photo-lab-apache-cassandra-devoxx-france-2018.jpg)](/2018/04/lab-initiation-apache-cassandra/photo-lab-apache-cassandra-devoxx-france-2018.jpg)
tags:
  - cassandra
  - devoxx
  - nosql
title: Introduction to Apache Cassandra
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2018/04/introduction-to-apache-cassandra-lab/

---
At **Devoxx France 2018**, I attended the
**[Introduction to Apache Cassandra Hands-on Lab](https://cfp.devoxx.fr/2018/talk/GVY-2134/Initiation_a_Apache_Cassandra)**.
Led by Alexander Dejanovski (The LastPickle) and Maxence Lecointe (Ippon), this Lab finally gave me the chance to discover this
**NoSQL database**, grasp its fundamental concepts, play with a local cluster and write a few CQL queries through its Java client.

![logo-apache-cassandra.png:right](logo-apache-cassandra.png)
The Lab was built around a slide deck and 5 practical exercises. The **slides**
[Devoxx France - Initiation à Apache Cassandra - Avril 2018.pdf](https://github.com/thelastpickle/devoxxfr2018/raw/master/Devoxx%20France-%20Initiation%20%C3%A0%20Apache%20Cassandra%20-%20Avril%202018.pdf)
(in French) and the **exercises** are available in the GitHub repository
[thelastpickle/devoxxfr2018](https://github.com/thelastpickle/devoxxfr2018/).

The goal of this post is to let developers who were not lucky enough to attend this Lab benefit from the preparation work of the 2 speakers
(many thanks to them) by giving it some visibility. You will thus be able to teach yourself Cassandra.
The explanations given in this post complement the slides but are no substitute for reading them.

## Installing CCM

Slides: 4 to 5

Part of the Lab relies on the Cassandra Cluster Manager (CCM). This tool is particularly handy for developing locally with Cassandra.
It lets you create clusters with multiple nodes and multiple Data Centers (DC).
One prerequisite of this Lab is therefore to install CCM by following its [installation guide](https://pypi.org/project/ccm/).

Cassandra is not yet compatible with Java 9 (see [CASSANDRA-9608](https://issues.apache.org/jira/browse/CASSANDRA-9608)).
You therefore need a JDK 8 to start it.

To test your installation, you can simulate the creation of a cluster of 2 DCs (3 nodes each) with the following command:

```sh
ccm create my_cluster_3016 -v binary:3.0.16 -n 3:3
```

Other use cases for CCM are:

- testing a program against different versions of Cassandra, and thus performing upgrade / downgrade tests,
- running integration tests on an ephemeral cluster.

## Fundamental concepts

Slides: 6 to 48

Before starting the Lab, you need to pick up some knowledge of Cassandra and the Cassandra Query Language (**CQL**). The latter looks like SQL.

In Cassandra, the unit of storage and replication is the **Keyspace**. It is similar to a schema in the relational database world.
When creating the Keyspace, you specify the **replication factor** across the cluster nodes.
The scalability and fault tolerance of the application will depend on this setting.
Note that multi-datacenter replication is native in Cassandra.

Creating a **Table** requires declaring a **primary key** made up of a **partition key** (id\_flux in the rest of the article)
and a **clustering key**. As in SQL, the primary key is unique.
The partitioning system is based on hashes. Each partition key is hashed.
The Murmur3 hashing algorithm makes it possible to use the whole range of Java Longs.
Before Cassandra 1.2 and the arrival of VNodes, a 4-node cluster split the tokens (hashes) by range.
Node A was responsible for one of the 4 ranges. When nodes were added, node A became responsible for a smaller range.
The problem: you had to double the number of nodes to scale the cluster cleanly (each range is then the same size).
With **VNodes**, each node assigns itself several ranges of tokens at random.

How do you determine which partition a record belongs to?
By applying the formula: Hash(id\_flux) = token
Each node has an internal directory containing the token distribution.

Data replication is handled when the data is written. The id\_flux is in the developer's hands.

The Storage Engine is inspired by that of InnoDB. It is not master/slave. There is a notion of primary range, but it is purely logical.

Very important: **Cassandra is optimized for retrieving data from a single partition**.
**To perform well, queries must therefore target a single partition**.

The **clustering key** is used to **order the data**.
The partition key and the clustering key can both be composite.

There are many **CQL types**: counter, inet, collections (to denormalize, since there are no joins), tuples, uuid...
(see slide 17 for a more exhaustive list)

Limitations of CQL compared to SQL (slide 18):

- No joins between tables
- No OR in WHERE clauses (only ANDs)
- Restrictions on the fields in the WHERE clause
- No INSERT/SELECT. This limitation means you need a program to move data from one table to another. You must plan the data model carefully.
- No views. Alexander strongly advises against using Materialized Views
- Poorly performing indexes
- GROUP BY, introduced in 3.10, only works on one partition.

How do you query a table?

Queries are constrained by the columns that define the primary key.
For example, with PRIMARY KEY (id\_flux, id\_etape, start\_time), you can run a query whose WHERE clause covers

- `id_flux`
- `id_flux` and `id_etape`
- `id_flux`, `id_etape` and `start_time`

The order of the columns is very important.
You are not allowed to query Cassandra on:

- id\_etape
- id\_flux and start\_time, because the clause on `id_etape`, which comes before `start_time` in the primary key, would be missing

This limitation is very restrictive. You have to maintain as many tables as there are queries.
Table modeling therefore depends directly on how the tables are read.

In short, **the practice in Cassandra is** **1 table per query**. This increases the volume of data.
But writes in Cassandra are cheap (an in-memory write followed by a sequential write to disk).
Data is compressed in Cassandra. Version 3.0 greatly improved disk space usage.
Does Cassandra ensure consistency between the 2 tables? Yes, if all goes well.

Slides 25 and 26 cover the **idempotence** of Cassandra.
Two identical `INSERT` statements (with the same primary key) will run without error. The last write wins over the 1st one.
The 1st row is therefore overwritten. There are no integrity constraints as in SQL.
An `INSERT` is equivalent to an `UPDATE`. Before inserting a row, you no longer need to know whether the record exists or not.
Note that Sets are used more often than Lists because Sets guarantee idempotence. Syntax difference: {} is used instead of \[\]

The notion of **Tombstone** is very important, because it is the root of many performance problems.
A `DELETE` writes a special piece of data called a TOMBSTONE. It is a **logical deletion marker**.
Cassandra is written in Java. Reading TOMBSTONES into memory not only generates a lot of I/O for nothing, but also puts a lot of pressure on the GC.
Records can have a time to live (TTL). Once it has elapsed, they become TOMBSTONES. To keep a 3-month history, set the TTL to ~7776000.
The conditions for purging Tombstones are complex. The minimum lifetime of a Tombstone is 10 days.
From 100,000 Tombstones onwards, Cassandra will kill the query, thus protecting itself from the GC.

A **Counter** column is updated by increments. It is not idempotent.
It is perfect for building approximate statistics in real time (e.g. one counter per hour, day and month).
Spotify uses counters to compute the approximate number of plays during the day. At night, they use a batch job to compute the exact number.

To guarantee optimal performance, a basic rule is to try to keep **partitions under 100 MB** because of the Heap.
To stay on the safe side, you can add the day to the partition key.
Example: PRIMARY KEY ((id\_flux, jour), id\_etape, start\_time) (`jour` means day).
You then need to run several queries in parallel to query several days.
Although Cassandra lets you create **Secondary Indexes**, it is recommended to avoid them.
Response times can degrade considerably. Note that the default timeout of a query is 10 seconds.

Now that the introductions are over, the Lab will take place in 2 parts:

1. A 1st part dedicated to administering a cluster and querying it
1. A 2nd part where you will write a Java program that reads from and writes to a Cassandra database

## Lab - Part 1

Slides: 49 to 99

You will start by creating a Cassandra 3.0.16 cluster, then learn how to start it, check its status and access the configuration of each node.

Connecting to a Cassandra cluster relies on the principle of **Seed** **Nodes**. It is the same principle as in Peer-to-Peer networks like eMule.
To access the cluster, you need to know at least one Seed Node. As a rule, 3 Seed Nodes are configured per Data Center.
Seed Nodes are **used when a node starts up, to discover the topology of the cluster**.
A node is identified by its **Host ID** (and not its IP). You can therefore change the IP of a node.
A Rack can be compared to an AWS availability zone or to an electrical rack. Cassandra places one replica per rack.
It is recommended to have at least 3 racks.

The rest of the Lab requires the [Cassandra Dataset Manager](https://github.com/rustyrazorblade/cdm/) (CDM).
This tool will be used to import movie data into your Cassandra cluster.
The `movielens` Keyspace is made up of 5 tables.
The main table, `movies`, uses the ID column of type UUID as its primary key and therefore as its partition key.
There is thus 1 record (1 movie) per partition.
The 2 tables `ratings_by_user` and `ratings_by_movie` answer different queries: by user or by movie.
Note that a Cassandra database is not secured out of the box. You will need to enable authentication.
The Lab highlights that, as things stand, it is impossible to search for a movie by partial title or by its first letter.
You will be asked to create the `movies_by_first_letter` table, which supports searching by 1st letter or 1st word.
To do this, the 1st letter and the 1st word of a movie title must have their own columns.
This table does not support a LIKE search, let alone a fuzzy search.
**Cassandra is not made for search**. It is better to go for a search engine such as Elasticsearch.
Alexander points out that there is a commercial distribution that aligns Elasticsearch sharding with that of Cassandra.
To fill this gap in search, Apple contributed an improvement to Secondary Indexes with
[SASI](https://docs.datastax.com/en/dse/5.1/cql/cql/cql_using/useSASIIndex.html). This feature should be used with caution.

During the Lab, the `ccm node2 nodetool decommission` command streams the data to the other nodes before node 2 is decommissioned.

Cassandra tolerates data loss depending on the configured **Consistency Level**:

- Eventual consistency: level ONE / LOCAL\_ONE: reads are not necessarily up to date if the update has not completed (1 replica only)
- Strong consistency: Cassandra uses the timestamp to return up-to-date data according to the quorum

When a write operation requires a **Quorum**, Cassandra waits for a majority of replicas before validating the write.
It is the number of replicas that affects the quorum, not the number of nodes.
When you only have 2 Data Centers, you are forced to use Local Quorum because of the split-brain problem.
When the 2 DCs resynchronize, the last write wins.
A Quorum read does not query all the replicas. It queries a sufficient number of replicas (whatever the Data Center)
Alexander's advice: **assume that applications need consistency and use Quorum.**
When you come from the relational world, you are used to seeing consistency. Start with Local Quorum, which is simpler than Quorum.

Let's now look at the **Client** of a Cassandra database. A single connection is enough for all CQL queries.
It is however possible to create one connection per CPU core.
Creating a connection is expensive because it connects to all the nodes of the cluster.
The connection knows the schema and the topology of the nodes (token distribution). This lets drivers know if nodes go down or are added.
A large part of the intelligence lies in the cluster.

When creating a connection, several strategies can be specified:

1. **Load Balancing** policies: choose the node that will process the CQL query. Cassandra lets you create your own policy.
1. **Retry** policies: in a distributed system, there can be transient network problems.
   Be careful to set setIdempotent(true) on the query when using a Retry.
   Some drivers are a bit more complete than others: SpeculativeRetry is only available in the Java driver.

Slides 84 to 99 explain how to code a Cassandra client in Java:

1. Adding the `cassandra-driver-core` Maven dependency
1. Creating and configuring the `Cluster` object
1. Creating the `Session` object: once the Cluster object is created, you need to create a Session object that will run CQL queries.
1. Running a CQL query, then retrieving the returned data
1. Using a `PreparedStatement` (recommended)
1. Running **asynchronous** queries: `executeAsync()` returns control after sending the writes to the cluster.
   You then loop over the list of Futures to wait for the writes to finish. Guava makes this simpler to write: `Futures.successfulAsList(futures)`

## Lab - Part 2

Slides: 100 to 140

In this second part, you will code 2 main classes in Java:

1. A **Writer** class in charge of writing messages to the `messages` table
1. A **Reader** class in charge of reading the messages from the `messages` table, copying them to a second table, `devoxx.messages_ack`,
   then deleting them from the 1st table.

To help you, you can refer to the code examples in the previous slides.
The [part2-first-design-squelette](https://github.com/thelastpickle/devoxxfr2018/tree/part2-first-design-squelette) branch
("squelette" means skeleton) provides a Maven project along with class skeletons to complete.

The solution is available in the [part2-first-design](https://github.com/thelastpickle/devoxxfr2018/tree/part2-first-design) branch.
To test it locally, remember to change the ContactPoint.

As it stands, this implementation has 2 problems:

1. **Performance degradation** over time. As deletions pile up, more and more Tombstones are read.
1. **Read concurrency**: messages can be processed by several participants.

The rest of the Lab consists of coding a second implementation that fixes these 2 problems.
Start from the skeleton provided in the
[part2-second-design-squelette](https://github.com/thelastpickle/devoxxfr2018/tree/part2-second-design-squelette) branch.
To fix the performance problem, one solution is to design the database around Tombstones.
We have to delete the records, but we limit the lifetime of the partitions by using time bucketing (by the minute).
As a result, there will be fewer tombstones per partition/read.
To solve the concurrent processing problem, a locking system is implemented by introducing a `processed_by` column.
The LightWeight Transactions performed on the `processed_by` field are what allow us to lock the records.

The solution is available in the [part2-second-design](https://github.com/thelastpickle/devoxxfr2018/tree/part2-second-design/) branch.

The Lab ends with a presentation of the compaction mechanism. Compaction merges data in order to have up-to-date data.
It also removes Tombstones.
On write operations, Cassandra writes to the Heap, then flushes to disk in an SSTable (an immutable file).
On a read operation, Cassandra will try to hit as few SSTables as possible.

**Postscript (December 2026)**: SpeculativeRetry is no longer limited to the Java driver.
[The C#, C/C++, Go, Node.js and Python drivers offer it too](https://docs.datastax.com/en/dse/5.1/drivers/speculative-execution.html). It is disabled by default.
