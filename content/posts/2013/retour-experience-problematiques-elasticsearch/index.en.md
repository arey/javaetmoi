---
author: Antoine Rey
categories:
  - experience-report
date: "2013-12-16T14:23:37+00:00"
toc: true
thumbnail: logo-elastisearch.png
usePageBundles: true
summary: |-
  _"After nearly 2 years spent with a client as the technical lead of a **search middleware** based on the
  [Elasticsearch](http://www.elasticsearch.org/) search engine, now seems to me a good time to tell you about the various **issues** encountered
  during its **development** and its **operation**."_

  Over 2 major versions and one Elasticsearch upgrade, we tackled many issues: memory usage, reindexing without service interruption,
  Split Brain, IDF and sharding. Ready for this experience report?
tags:
  - elasticsearch
  - nosql
title: Lessons learned from Elasticsearch issues
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/12/lessons-learned-from-elasticsearch-issues/

---
![Elasticsearch logo:right](logo-elastisearch.png) _"After nearly 2 years spent with a client as the technical lead of a **search middleware**
based on the [Elasticsearch](http://www.elasticsearch.org/) search engine, now seems to me a good time to tell you about the various **issues**
encountered during its **development** and its **operation**."_

Over 2 major versions and one Elasticsearch upgrade, we tackled many issues: memory usage, reindexing without service interruption,
Split Brain, IDF and sharding. Ready for this experience report?

## Reindexing without service interruption

In our application, the Elasticsearch index used for searching is built by a Java batch. The indexed data comes from a relational database.
Once built, the index is updated in real time by a sophisticated notification system.  
Despite this mechanism, it is sometimes necessary or preferable to **rebuild the index completely**.
Here are a few examples: running SQL data-fix scripts on the source database, bulk loading of new data, lost notifications, changes to the index mapping...

Depending on the load on the source database and on the Elasticsearch cluster, feeding an index of several tens of millions of documents
can take up to **2 hours**. Yet the search services are **highly available**, with a 24/7 SLA.
Interrupting them during this maintenance window is out of the question.

The solution to this problem is illustrated in the following diagram:

![Switching the alias from the produits1 index to the produits2 index](2013-12-problematiques-elastisearch-alias.jpg)

Here are some details about each of these 3 steps:

1. Instead of querying an index directly by its physical name (here `produits1`), the client application of Elasticsearch (e.g. HTML or Java)
   uses a logical name (`produits`, i.e. products) materialized in Elasticsearch by an **alias**.
1. The batch starts by determining the name of the index it has to build. It looks at which index the _produits_ alias is linked to.
   In the example above, it is `produits1`. The batch deduces that it has to build a new index, `produits2`.
1. At the end of the indexing, the batch uses the Elasticsearch API to make the clients alias point to the new _clients2_ index.
   The _clients1_ index is deleted. This change is transparent for the client application.

Here is the Java code that switches the alias in a single Elasticsearch request:

```java
// Switch the alias from the old index to the new one
IndicesAliasesRequestBuilder aliasesReqBuilder = esClient.admin().indices().prepareAliases();
aliasesReqBuilder.addAliasAction(new AliasAction(Type.ADD, "produits2", "produits"));
aliasesReqBuilder.addAliasAction(new AliasAction(Type.REMOVE, "produits1", "produits"));
aliasesReqBuilder.execute().actionGet();
```

To go further, Clinton Gormley's article [Changing mapping with zero downtime](http://www.elasticsearch.org/blog/changing-mapping-with-zero-downtime/)
explains which operations require the index to be rebuilt.
The author confirms that using an alias is the preferred solution to guarantee the high availability of an application.

## OutOfMemoryError

During the development and load testing of the search middleware, we ran into the much-dreaded **OutOfMemoryError** several times.
Each time, the reasons were different. Let's look at a few of them.

### Sorting the results

![List of the available sort orders](2013-12-problematiques-elastisearch-tri.png)

A recurring expectation of users is to be able to **sort their results** by **predefined criteria**.
Yet, **natively**, results are ordered by a **score** computed by each Lucene instance and aggregated by Elasticsearch.
Depending on the mapping and search rules defined by the developers, **the most relevant results come out on top**.  
To order the results differently, Elasticsearch provides
[sorting features](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/search-request-sort.html).
These features were available in **version 0.19.2**, which we were using.
So we naturally relied on them to implement sort orders similar to the cases shown in the attached screenshot.

They were set up without much difficulty, and acceptance testing of the application confirmed that they met the business expectations.
Unfortunately, our load tests revealed memory problems.
After a few minutes, the Elasticsearch logs reported **OutOfMemoryError** and the offending nodes switched to degraded mode.  
With the sort orders disabled in the search scenarios, the load tests passed with flying colors.

After investigation, we realized that **Elasticsearch caches all the values of the sorted fields**.
The first time a sort is requested on a field, Elasticsearch builds its cache, and the response time is heavily impacted.
Setting up a [warmup](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/indices-warmers.html) is possible
to spare the first user this inconvenience.

Elasticsearch's administration and monitoring **APIs** let you check the **size of the cache** used for sorting.
Based on **production data volumes**, we were able to measure that we would need **2.4 GB of memory** just to enable all the sort orders.
The 2 GB of Xmx allocated by the operations team were therefore not enough.

The APIs of Elasticsearch version 0.19.2 do not show how memory is distributed per field.
We were nevertheless able to measure it by dint of stopping / restarting / sorting on one field at a time.
To give you an idea, **caching the postal codes** of the addresses required **94 MB**. And yet the number of postal codes is finite.
As identifiers are all unique, the size they require is many times greater.

With Elasticsearch installed on a 32-bit JVM and Linux, the 3 GB Xmx limit and the project constraints must have forced us to disable sorting
in the V1 of our application.

We only re-enabled sorting recently, taking advantage of an Elasticsearch upgrade, to **0.90.5** to be precise.
Between the 2 versions, the memory footprint of the cached data was greatly optimized.
For example, with the same number of postal codes, the cache went from 94 MB down to **28 MB**.
Following this upgrade and a few improvements made to the mapping of our index, the cache size was calculated at **773 MB**
(to be compared with the previous 2.4 GB).
Once the JVM was configured to use **3 GB of Xmx**, the load tests were conclusive.

Example of using the stats API to request the cache size of all the nodes of the cluster:

Request: `GET http://localhost:9200/_nodes/stats/indices/fielddata/*?pretty`  
Response:

```js
"nodes" : {
  "BZa34kwxRPqsxumXHIvCXa" : {
    "timestamp" : 1385115057137,
    "name" : "Noeud2",
    "transport_address" : "inet[/172.30.31.12:9300]",
    "hostname" : "localhost",
    "attributes" : {
      "max_local_storage_nodes" : "3",
      "zone" : "zoneB"
    },
    "indices" : {
      "fielddata" : {
        "memory_size" : "773.2mb",
        "memory_size_in_bytes" : 810758963,
        "evictions" : 0,
        "fields" : {
          "codepostal" : {
            "memory_size" : "28.1mb",
            "memory_size_in_bytes" : 29464985
          },
          "tarif" : {
            "memory_size" : "65.9mb",
            "memory_size_in_bytes" : 69101158
          },
...
```

### Lucene and 32-bit JVMs

While migrating the search middleware from version 0.19.2 of Elasticsearch to a 0.90.x version, we unexpectedly ran into an `OutOfMemoryError`
raised by the Elasticsearch Java search API.
As the stack trace below shows, the error message refers to the **Lucene bug**
[LUCENE-1566 Large Lucene index can hit false OOM due to Sun JRE issue](https://issues.apache.org/jira/browse/LUCENE-1566):

```java
[2013-11-25 21:26:14,080][DEBUG][action.search.type] [elasticSeachNode] [client12][0], node[mflXc6jJS9CaJiYaCrKe2g], [P], s[STARTED]: Failed to execute [org.elasticsearch.action.search.SearchRequest@1ea6e24]
java.lang.OutOfMemoryError: OutOfMemoryError likely caused by the Sun VM Bug described in https://issues.apache.org/jira/browse/LUCENE-1566; try calling FSDirectory.setReadChunkSize with a value smaller than the current chunk size (104857600)
    at org.apache.lucene.store.NIOFSDirectory$NIOFSIndexInput.readInternal(NIOFSDirectory.java:184)
    at org.apache.lucene.store.BufferedIndexInput.readBytes(BufferedIndexInput.java:158)
...
    at org.elasticsearch.search.query.QueryPhase.execute(QueryPhase.java:127)
...
```

The Lucene ticket in turn refers to a **HotSpot JVM bug**:
[JDK-6478546 : FileInputStream.read() throws OutOfMemoryError when there is plenty available](http://bugs.sun.com/bugdatabase/view_bug.do?bug_id=6478546).
On 32-bit JVMs, reading files of several hundred megabytes wrongly causes `OutOfMemoryError` on JVMs with a sizeable heap.  
Although this bug is marked as fixed since version 2.9 of Lucene, all the conditions for this bug were met:

1. 32-bit Java 6 JVM
1. On disk, the size of the Lucene indexes ranges from a few megabytes to 2 GB
1. 2 GB heap

To solve this problem, we simply switched to a **64-bit Java 7 JVM**.
This change was made possible by a request made a year earlier to the operations team, in anticipation of a possible memory increase
beyond the 3 GB of heap, the maximum for 32-bit JVMs on Linux.

### Indexing batch in error

During the Elasticsearch upgrade from **version 0.90.2 to 0.90.3**, the indexing batch failed with an `OutOfMemoryError`.
Configured with 512 MB of Xmx, the batch had never caused any particular problem until then.  
Multi-threaded, the batch was set up to process 5,000 documents per thread simultaneously.
The memory footprint of the indexed documents is relatively small, around 1 or 2 KB.

Between the 2 versions, our Java profiler showed us that for the same volume (25,000 requests), the memory footprint of the instances
of the `IndexRequest` class had gone from **29 MB to 823 MB**:

![Memory profile of the indexing batch: IndexRequest instances](2013-12-problematiques-elastisearch-dynatrace2.jpg)

Having identified the problem, I reported [bug 3624](https://github.com/elasticsearch/elasticsearch/issues/3624) on the Elasticsearch GitHub.
Within the hour, Shay Banon, the creator of Elasticsearch in person, took charge of the matter.
Shay identified that the **minimum buffer size** of the requests had gone from **1 KB to 32 KB between the 2 versions**.
The next day, Shay published [a patch](https://github.com/elasticsearch/elasticsearch/issues/3638) bringing the buffer back down to 2 KB.
Ten days later, the patch was available in version 0.90.4 of Elasticsearch.
In the meantime, we used a workaround suggested by Shay that lets you set the buffer size manually.

## Split Brain

During the first months of operating our Elasticsearch cluster, we ran into the Split Brain phenomenon.  
Technically, our Elasticsearch cluster has 2 nodes. Each node is located on a separate geographical site.
Each node hosts a single Elasticsearch index made up of one shard and one replica.  
The Elasticsearch Split Brain occurred after a network outage lasting 1 min 30 s.
The following diagram shows the state of the cluster before, during and after the outage:

![State of the cluster before, during and after the network outage](2013-12-problematiques-elastisearch-splitbrain1.png)

1. To work, an Elasticsearch cluster needs to have a **master node**. _Node 1_ plays this role. It hosts the primary partition (shard 0).
   _Node 2_ is a slave and contains the replica of _node 1_'s partition.
   The replica is a copy of the primary partition and can act as a backup if _node 1_ fails.
1. A network outage occurs between the 2 nodes. When it tries to communicate with its master, _node 2_ gets hit by a `ConnectTransportException`.
   Three times, every 30 seconds, _node 2_ tries to reconnect to the cluster. In vain.
   Holding a complete replica of the index, with no neighboring node, **_node 2_ then proclaims itself master**.
   Two "sub-clusters" exist on the network, each able to respond to search and indexing requests.
1. Once the network is restored, the _2 nodes_ do not come back together into one single cluster as you might expect.
   Two independent clusters coexist. This is what is called Split Brain.
   This situation leads to a **gradual divergence of the data indexed on each of the 2 sub-clusters**, as indexing requests arrive
   sometimes on _node 1_, sometimes on _node 2_.

This problem is hard to spot, because all requests, search and indexing alike, get a response.
We noticed it by chance a few days before a new production release of the search middleware, while checking the Elasticsearch logs.
After restarting one of the nodes, we carried out a complete reindexing of the data.
While waiting to find a more lasting solution, the monitoring runbook was extended to alert us should it happen again.

The solution to this problem is known and documented: move the cluster to 3 nodes and set the `discovery.zen.minimum_master_node` parameter to N/2 + 1,
i.e. 2 in our case.  
This parameter specifies that electing a new master requires an absolute majority.
Split in two, a 2-node cluster would not have been able to elect a master.
Until then the master, Node 1 would have started waiting for the network to reconnect.
The cluster would have lost its high availability: none of the nodes would have been able to serve search requests.  
With 3 nodes, the isolation of one node from its 2 companions would have kept an active cluster.
Note that the 3rd node can be configured not to host any data (`node.data` parameter set to `false`). It then acts solely as an **arbiter**.

## IDF

To compute the score of a document, Elasticsearch relies in particular on the **Inverse Document Frequency** (IDF).
The [statistical formula](http://nlp.stanford.edu/IR-book/html/htmledition/inverse-document-frequency-1.html) behind IDF can be put into one sentence:
**the frequency of a term influences its score**.
And more precisely: the rarer the term is in the indexed documents, the more relevant it is and the higher its score.
In itself, this criterion seems to be common sense.
But in business applications requiring greater precision, this is not always the desired result.

Take the case of a search by last name and first name. Being rarer, people with the last name Antoine come out before those with the first name Antoine.
Conversely, people with the first name Martin come out before those with the last name Martin.
Yet, from a functional standpoint, we were asked to favor the last name.
**The business need therefore requires increasing the weight of the last name relative to the first name**.
This is precisely what [boosts](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/mapping-boost-field.html) allow.
The hardest part is finding the right ratio. To do so, production data and production volumes are essential.
The boost to give to each field will be determined empirically, by running search queries one after another.

IDF can also cause precision problems when an **index is split into several shards**.
Technically, a shard corresponds to a physical Lucene index. Each shard therefore has its own distribution of term frequencies.  
Depending on the other documents indexed in the same shard, the same document can therefore have a different score.  
To overcome this problem, Elasticsearch lets you run searches of type `DFS Query Then Fetch`.
An initial phase is added, which consists in asking each shard for the frequency of the terms and documents to search for.
A frequency global to the whole index can then be computed.  
Of course, this computation is not neutral in terms of performance.

## Sharding

Partitioning (or **sharding**) is a flagship feature of Elasticsearch.
It is what allows a cluster to be fault tolerant and to become highly scalable.  
However, using sharding brings a certain number of **drawbacks specific to distributed systems**.
In addition to possible performance losses or increased memory usage, a search query distributed over several shards may suffer from the following symptoms:

- [Inaccurate facet counts](https://github.com/elasticsearch/elasticsearch/issues/1305)
  (although [accuracy can be improved](https://github.com/elasticsearch/elasticsearch/issues/3821) from version 0.90.6 onwards)
- Incorrect order of the entries of a facet
- Potentially different scoring on two partitions

Moreover, it is known to the team in charge of developing Elasticsearch
[that sharding and pagination do not mix well](https://groups.google.com/forum/#!searchin/elasticsearch/distributed$20sorting/elasticsearch/TJKfuEv9AbU/mKtCR2HIfVMJ).
Indeed, [without efficient routing](http://www.elasticsearch.org/blog/customizing-your-document-routing/),
the cost of sorting the documents grows exponentially with the requested page number.
The diagram below highlights this complexity:

![Accessing the 1st and the 10th page of 20 results of an index spread over 2 shards](2013-12-problematiques-elastisearch-sharding.png)

Despite all the issues discussed in this post, I would like to conclude this experience report by making it clear that
**Elasticsearch has given us complete satisfaction**.
The **response times** are up to the mark, in the order of a few milliseconds. And the users are very satisfied with them.  
Before embarking on its implementation, you must keep in mind **that every use of Elasticsearch is unique**.
Indeed, the techniques used to index press articles or logs are not the same as those used to index business data.
So having a search engine expert by your side is a real asset to ensure the success of a project.

References:

- [How sharding in elasticsearch makes scoring a little less accurate and what to do about it](http://vanwilgenburg.wordpress.com/2013/09/11/scoring-and-sharding-in-elasticsearch/)
- [Understanding "query then fetch" vs "dfs query then fetch"](http://www.elasticsearch.org/blog/understanding-query-then-fetch-vs-dfs-query-then-fetch/)
- [Terms facet gives wrong count with n\_shards > 1](https://github.com/elastic/elasticsearch/issues/1305)
- [Partners of the Elasticsearch company](http://elasticsearch.com/about/partners/)
- [The Kagillion shards problem](http://www.elasticsearch.org/videos/big-data-search-and-analytics/)
- [Elasticsearch in production](https://www.found.no/foundation/elasticsearch-in-production/)
