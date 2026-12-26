---
author: Antoine Rey
categories:
  - conference
date: "2015-04-14T04:28:48+00:00"
toc: true
thumbnail: spark-logo.png
usePageBundles: true
summary: |-
  At this 2015 edition of Devoxx France, [**Apache Spark**](https://spark.apache.org/) is one of the technologies that stands out,
  as Docker and Java 8 did in 2014 or AngularJS in 2013. Known as the worthy successor to Hadoop, the Spark framework is one of the
  [Big Data tools I discovered at the NoSQL Matters 2015 conference](http://javaetmoi.com/en/2015/03/nosql-matters-paris-2015-conference-report/).

  Presented by Hayssam Saleh and Olivier Girardot,
  [the hands-on lab "Initiation à Spark avec Java 8 et Scala"](http://cfp.devoxx.fr/2015/talk/YGL-3979/_Initiation_a_Spark_avec_Java_8_et_Scala)
  (Introduction to Spark with Java 8 and Scala) was therefore the ideal opportunity to get some hands-on experience with the features Spark offers
  and to discover the world of **Machine Learning**.

  If you were not lucky enough to attend this lab, all the resources used during it have been put online so that you can follow it offline
  (or finish it at home).

  1. A [gitbook, Initiation à Spark avec Java 8 et Scala](initiation-a-spark-avec-java-8-et-scala.pdf) (in French).
     At 33 pages, this book contains both the presentation given by the speakers during the session and the exercise instructions.
  2. [The datasets](https://github.com/arey/initiation-spark-java/tree/master/src/main/resources) in CSV and JSON format needed for the lab
  3. The [Maven configuration for Java or sbt configuration for Scala](https://github.com/ebiznext/Initiation-Apache-Spark/blob/master/partie_0__mise_en_place_de_lenvironement.md).
tags:
  - bigdata
  - devoxx
  - hadoop
  - java
  - scala
  - spark
title: Introduction to Apache Spark with Java
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/04/introduction-to-apache-spark-in-java-at-devoxx/

---
[![spark-logo:right](spark-logo.png)](spark-logo.png)
At this 2015 edition of Devoxx France, [**Apache Spark**](https://spark.apache.org/) is one of the technologies that stands out,
as Docker and Java 8 did in 2014 or AngularJS in 2013. Known as the worthy successor to Hadoop, the Spark framework is one of the
[Big Data tools I discovered at the NoSQL Matters 2015 conference](/en/2015/03/nosql-matters-paris-2015-conference-report/).

Presented by Hayssam Saleh and Olivier Girardot,
[the hands-on lab "Initiation à Spark avec Java 8 et Scala"](http://cfp.devoxx.fr/2015/talk/YGL-3979/_Initiation_a_Spark_avec_Java_8_et_Scala)
(Introduction to Spark with Java 8 and Scala) was therefore the ideal opportunity to get some hands-on experience with the features Spark offers
and to discover the world of **Machine Learning**.

If you were not lucky enough to attend this lab, all the resources used during it have been put online so that you can follow it offline
(or finish it at home).

1. A [gitbook, Initiation à Spark avec Java 8 et Scala](initiation-a-spark-avec-java-8-et-scala.pdf) (in French).
   At 33 pages, this book contains both the presentation given by the speakers during the session and the exercise instructions.
1. [The datasets](https://github.com/arey/initiation-spark-java/tree/master/src/main/resources) in CSV and JSON format needed for the lab
1. The [Maven configuration for Java or sbt configuration for Scala](https://github.com/ebiznext/Initiation-Apache-Spark/blob/master/partie_0__mise_en_place_de_lenvironement.md).

Although they had prepared their presentation particularly well, Hayssam and Olivier overestimated the velocity of their audience.
We only had time to code 3 of the 9 workshops initially planned. The presenters gave participants the choice of using Java 8 or Scala.
The vast majority of the audience chose Java, and so did I.
In this post, I intend to share with you what I learned during those 3 hours of lab.
I will pass on the **best practices** given by Hayssam, who recently passed the Spark certification.
To help you, I have published the Java code in the [initiation-spark-java GitHub project](https://github.com/arey/initiation-spark-java).

## Hello World with Spark

The prerequisite for using Spark is a [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/index.html).
The [Apache Spark 1.3](http://www.apache.org/dyn/closer.cgi/spark/spark-1.3.0/spark-1.3.0-bin-hadoop2.4.tgz) distribution is cross-platform.
Once the archive is unzipped, you can check that it works by using its command-line shell `bin/spark-shell`
and then running a first Scala command:
sc.parallelize(1 to 1000).foreach(println)

This command prints 1000 numbers in no particular order. The `parallelize` function builds a **distributed collection**.
The list can be spread across several machines and/or several cores. Here, it is spread over a **local cluster**.
On a MacBook with 8 cores, 8 partitions are created. Each number is printed to the console. The display order is not predictable.

## Spark, but what for?

Apache Spark is a **distributed computing framework** that is part of the Big Data movement.
It is aimed at data scientists as well as developers.

Introduced in 2010, Spark is the worthy successor to the Map/Reduce architecture pattern implemented at Google as early as 2003.
Map/Reduce is designed as distributed batch processing: no user interaction, no real time... Spark, on the other hand, can process data **on the fly**.
It makes it possible to run **micro-batches.** Spark does everything it can to go as fast as possible by taking advantage of data locality.
If a failure occurs, the lost partitions are recomputed.
Spark includes the MLlib library of Machine Learning algorithms.

Written in Scala, Spark is designed to be used in Scala. Nevertheless, Spark offers a Java API.
Compared to the Scala API, the Java API often lags slightly behind.
In Hayssam Saleh's experience, the size of Spark programs is around 700 lines of Scala code.

## Spark concepts

### The RDD

The fundamental concept of Spark is the **RDD**, which stands for **Resilient Distributed Dataset.**
It is an **immutable**, **iterable** and completely **lazy** **data structure**.

This structure represents an **directed acyclic graph** (in the same way as Git commits) of the various **operations to apply to the data**
loaded by Spark. It is, in a way, **an execution plan**.

**All Spark processing starts with loading an RDD**. Spark can load data from several sources: HDFS, a text file, an in-memory structure,
serialized data, Hadoop data or SequenceFiles...

### Transformations and actions

The 2 concepts of **transformations** and **actions** apply to the RDD.
Transformations can be stacked on RDDs. Since RDDs are immutable, a transformation therefore creates a new RDD.
Transformations are lazy. This means that they are not evaluated right away.

To actually launch the processing on a cluster or on the local CPUs, you go through an action. **Actions are terminal**.
When you launch an action, you return to the (calling) JVM. An action ends the chain of transformations,
but you can launch several actions on the same RDD.

In the Spark API, method names do not let you determine whether you are dealing with a transformation or an action.
For that, you have to look at the return type: if it is an RDD, the method is a transformation; otherwise it is an action.

### The Spark Context

The SparkContext is the abstraction layer that lets Spark know where it is going to run the processing.
In the code, it usually takes the form of the `sc` variable.
Once development is finished, the SparkContext is redefined when the binary is deployed on a cluster of 50 machines.
In Java, the JavaSparkContext is preferred: it returns JavaRDDs and knows how to handle Java collections.

## Loading a first RDD in Java

As we have seen, every Spark program starts by loading an RDD. To bootstrap our IDE, we are going to create a Java project
that loads an RDD from a CSV file.
We start by writing a [pom.xml](https://github.com/arey/initiation-spark-java/blob/master/pom.xml) containing the dependency on **spark-core**:

```xhtml
<dependency>
    <groupId>org.apache.spark</groupId>
    <artifactId>spark-core_2.11</artifactId>
    <version>1.3.1</version>
</dependency>
```

Note that at the time of the lab, version 1.3.1 of Spark was only a Release Candidate, so it was necessary to add
a [repository for early adopters](https://repository.apache.org/content/repositories/orgapachespark-1080).
Version 1.3.1 lets you make full use of Spark 1.3 in Java.

An _mvn dependency:tree_ lists all the libraries Spark is built on: Hadoop, Jackson, Metrics and of course Scala.
The 2.11 suffix of the spark-core artifact corresponds to the version of Scala used.
So, for Scala 2.10, there is the spark-core\_2.10 artifact.

The default Maven scope, `compile`, is used here so that the Spark code can be run from an IDE.
To deploy the code on a Spark cluster, you will need to set it to `provided` and build a single JAR using the Maven assembly plugin.

Here is the source code of the
[FirstRDD](https://github.com/arey/initiation-spark-java/blob/master/src/main/java/org/devoxx/spark/lab/devoxx2015/FirstRDD.java)
class, which prints the number of lines contained in the
[ratings.txt](https://github.com/arey/initiation-spark-java/blob/master/src/main/resources/ratings.txt) file.

```java
public class FirstRDD {

    public static void main(String[] args) {
        SparkConf conf = new SparkConf().setAppName("Workshop").setMaster("local[*]");
        JavaSparkContext sc = new JavaSparkContext(conf);

        Path path = Paths.get(FirstRDD.class.getResource("/ratings.txt").getPath());
        JavaRDD<String> lines = sc.textFile(path.toString());
        System.out.println("Lines count: " + lines.count());
    }
}
```

The `"local[*]"` parameter tells Spark to run the processing on a local cluster, taking advantage of all available cores.

Reading the text file, Java 7 style, returns an RDD of Strings.
The call to the `count()` method triggers an action. 100,000 lines counted.

CSV files are particularly well suited to Spark: each line corresponds to one element.
Nevertheless, Spark can also load JSON using the Jackson parser. You then use an RDD of tuples, RDD\[(String, String)\]:
the path is the key, the value is the entire content of the JSON file.

Spark can also load the RDD from a JDBC data source. 3 elements are needed: a JDBC connection, the JDBC query and its parameters,
and a class responsible for reading a row of the `ResultSet`.

For testing purposes, as we did in the Hello World example, you can use a collection through the `parallelize` function.
Example in Scala:
val rdd1 : RDD\[Int\] = sc.parallelize(1 until 100000)

## Using RDDs

Now that we know how to load an RDD, let's learn how to use it.

Several transformations are available on an RDD. Here is a selection:

1. **Map**: changes the type of the objects contained in a collection
1. **Filter**: selects a subset of a list based on a predicate
1. **Union**: combines several RDDs

As a reminder, Spark does no processing until you execute the terminal action. It stays on the **driver**.
Spark builds an in-memory data structure linking the transformations to one another. It prepares the **directed acyclic graph**.

Actions are executed in a distributed manner on **workers**. Some actions produce no result (e.g. `foreach`),
others return an object or a collection.
The data resulting from the computation is returned to the driver.
For example, in a reduce action (which consists of reducing a list, for example by summing its elements),
a Java or Scala object is returned to the driver.

The speakers warned the audience that, when the action returns too much Java data, an `OutOfMemoryError` is likely to be thrown by the JVM.
So beware of large data volumes.

Depending on the transformation operations applied to the RDD, Spark will optimize the processing.
The network is the enemy of distributed computing because it is very slow. Spark limits **shuffling** and favors **colocation**.

## Workshop 1: first action

The first workshop of this lab consists of computing the average, the min, the max and the number of votes of the user whose ID is 200.

As a data source, we go back to the ratings.txt file, whose first 3 lines are shown here:

```sh
196 242    3  881250949
186    302    3  891717742
22 377    1  878887116
```

Initializing the `JavaSparkContext` and retrieving the path to the ratings.txt file are done in the same way as in the `FirstRDD` class.
3 transformations are then chained:

```java
JavaRDD<Rating> ratings = sc.textFile(ratingsPath)
        .map(line -> line.split("\\t"))
        .map(row -> new Rating(
                Long.parseLong(row[0]),
                Long.parseLong(row[1]),
                Integer.parseInt(row[2]),
                LocalDateTime.ofInstant(Instant.ofEpochSecond(Long.parseLong(row[3])), ZoneId.systemDefault())

        ));
```

The 1st transformation consists of reading the text file into an RDD of Strings.
The 2nd transformation consists of splitting each line into tokens separated by the tab character.
The 3rd transformation maps the 4 tokens to the Rating POJO.
The result of these transformations is an RDD of Rating.
Note that Spark unfortunately does not let you use Java 8 Streams, and that the map methods here are part of the Spark API.

Computing the average of the votes starts from the `ratings` RDD and applies 2 transformations and one action to it:

```java
double mean = ratings
        .filter(rating -> rating.user == 200)
        .mapToDouble(rating -> rating.rating)
        .mean();
```

The filtering and mapping transformations use Java 8 lambdas.
The `mean()` action is terminal. It triggers the distribution of the computation to the workers.

Internally, Akka actors talk to each other. Data is exchanged through Java serialization.
To improve performance, it is possible to use Kryo to serialize the data.
Getting the highest rating given by user no. 200 is similar to computing the average. Only the final action differs:

```default
double max = ratings
        .filter(rating -> rating.user == 200)
        .mapToDouble(rating -> rating.rating)
        .max(Comparator.<Double>naturalOrder());
```

The Scala implementation of these few lines would have been more concise.
Indeed, Scala would have managed to determine the default comparator of the POJOs,
and the use of `Comparator.<Double>naturalOrder()` would have been superfluous.
What's more, there would have been no need to call the `mapToDouble` transformation. Its call would have been implicit.

I won't go into the details of computing the min and the count here. The full source code of the
[Workshop1 class is available on GitHub](https://github.com/arey/initiation-spark-java/blob/master/src/main/java/org/devoxx/spark/lab/devoxx2015/Workshop1.java).

## Workshop 2: the cache

In Workshop 1, the file is read 4 times. Likewise, the filtering on user no. 200 is performed 4 times.
As you might suspect, 4 round trips between the driver and the cluster come at a cost.
That is why, when transformations are common to several operations, Spark offers a caching mechanism.
And the goal of workshop no. 2 is precisely to use the cache.

To do so, you have to tell Spark that the RDD must not be unloaded after an action. Spark then leaves the data on the cluster.
The developer is free to unload the cache when it is no longer needed.
Spark offers 5 caching strategies (example: StorageLevel.MEMORY\_AND\_DISK).

In the [Workshop2](https://github.com/arey/initiation-spark-java/blob/master/src/main/java/org/devoxx/spark/lab/devoxx2015/Workshop2.java) class,
we start again from the ratings RDD, to which we apply a filtering transformation on user 200. These transformations are cached:

```java
JavaRDD<Rating> cachedRatingsForUser = ratings
        .filter(rating -> rating.user == 200)
        .cache();

double max = cachedRatingsForUser
        .mapToDouble(rating -> rating.rating)
        .max(Comparator.<Double>naturalOrder());

double count = cachedRatingsForUser
        .count();

cachedRatingsForUser.unpersist(false);
```

When the _max_ action is called, the logs show that the 2 partitions rdd\_4\_0 and rdd\_4\_1 are cached:

```sh
15/04/12 14:03:43 INFO MemoryStore: ensureFreeSpace(4192) called with curMem=160926, maxMem=2061647216
15/04/12 14:03:43 INFO MemoryStore: Block rdd_4_1 stored as values in memory (estimated size 4.1 KB, free 1966.0 MB)
15/04/12 14:03:43 INFO BlockManagerInfo: Added rdd_4_1 in memory on localhost:65117 (size: 4.1 KB, free: 1966.1 MB)
15/04/12 14:03:43 INFO BlockManagerMaster: Updated info of block rdd_4_1
15/04/12 14:03:44 INFO MemoryStore: ensureFreeSpace(20704) called with curMem=165118, maxMem=2061647216
15/04/12 14:03:44 INFO MemoryStore: Block rdd_4_0 stored as values in memory (estimated size 20.2 KB, free 1966.0 MB)
15/04/12 14:03:44 INFO BlockManagerInfo: Added rdd_4_0 in memory on localhost:65117 (size: 20.2 KB, free: 1966.1 MB)
15/04/12 14:03:44 INFO BlockManagerMaster: Updated info of block rdd_4_0
```

The call to `unpersist` frees the memory:

```sh
15/04/12 14:03:44 INFO MapPartitionsRDD: Removing RDD 4 from persistence list
15/04/12 14:03:44 INFO BlockManager: Removing RDD 4
15/04/12 14:03:44 INFO BlockManager: Removing block rdd_4_0
15/04/12 14:03:44 INFO MemoryStore: Block rdd_4_0 of size 20704 dropped from memory (free 2061474527)
15/04/12 14:03:44 INFO BlockManager: Removing block rdd_4_1
15/04/12 14:03:44 INFO MemoryStore: Block rdd_4_1 of size 4192 dropped from memory (free 2061478719)
```

## Workshop 3: Spark SQL

Spark SQL lets you run good old SQL 92 queries on a structured RDD.
Through JDBC, it is thus possible to plug BI tools such as BusinessObjects or Crystal Reports into an RDD.

Since version 1.3, the notion of SchemaRDD has been replaced by that of **DataFrame**.

The 3rd and last workshop done during this lab consists of loading a JSON file containing an array of products into a DataFrame,
then querying it in SQL.

The `sql()` method is a simple transformation that can be chained with any other transformation, and in particular with other SQL queries.

Before you can use SQL, you have to add the dependency on the **spark-sql module** to the `pom.xml`:

```xhtml
<dependency>
    <groupId>org.apache.spark</groupId>
    <artifactId>spark-sql_2.11</artifactId>
    <version>1.3.1</version>
</dependency>
```

The [Workshop3](https://github.com/arey/initiation-spark-java/blob/master/src/main/java/org/devoxx/spark/lab/devoxx2015/Workshop3.java) class
starts by creating a `SQLContext` from the `SparkContext`. A list of products is then loaded as a `DataFrame` from a JSON file.
The first product in the list is printed:

```java
SQLContext sqlContext = new SQLContext(sc);
String path = Workshop3.class.getResource("/products.json").getPath();
DataFrame products = sqlContext.load(path, "json");
System.out.println(products.first());
```

The `DataFrame` is registered as a temporary table named `products`. A SQL query can then be run on this table:

```java
sqlContext.registerDataFrameAsTable(products, "products");
DataFrame frame = sqlContext.sql("SELECT count(*) FROM products where id > 999");
System.out.println(frame.first());
```

## Conclusion

In addition to the 3 workshops done during the session, the speakers had the opportunity to introduce us to advanced aspects of Spark,
such as pairs, accumulators, broadcast, Spark Streaming and repartitioning.

I particularly enjoyed the presentation given by Hayssam Saleh, who is a very good teacher. I got further confirmation of this when I attended the session
[_Machine Learning avec Spark, MMLIB et D3.js_](https://www.youtube.com/watch?v=O4VhfJ5IGfE) (Machine Learning with Spark, MMLIB and D3.js).
I invite you to watch the presentation on [YouTube](https://www.youtube.com/watch?v=O4VhfJ5IGfE) when it becomes available in 4 to 8 weeks and,
in the meantime, to read my write-up of it, which I will put online soon. Stay tuned.
