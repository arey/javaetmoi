---
author: Antoine Rey
categories:
  - spring
  - test
date: "2012-12-01T17:54:55+00:00"
toc: true
thumbnail: /logo/logo-spring-framework.svg
usePageBundles: true
summary: |-
  ## Context

  I recently took part in the development of a batch job able to index data coming from a third-party **database**
  into the [Elasticsearch](http://www.elasticsearch.org/) search engine.
  Developed in Java, this batch relies on [Spring Batch](http://static.springsource.org/spring-batch/),
  the most famous batch processing framework in the Java ecosystem.<br>More precisely,
  this batch is broken down into 2 Spring Batch jobs, very similar to each other:

  1. the first one is able to initialize the search engine from scratch
  2. and the second one only processes the daily data changes.

  ## The problem

  During batch processing, the execution of the query by Oracle to prepare its **cursor** was identified as the most expensive operation,
  far ahead of reading the records by **streaming** them across the network, processing them to build the Lucene documents to index,
  or **writing them in bulk mode** to ElasticSearch.
  As an example, on production volumes, the preparation on the Oracle server side of a SQL query returning 10 million records can take up to an hour and a half.

  With the goal of getting the batch **under the 2-hour mark** at a low cost, 2 lines of optimization were studied:
  reducing the execution time in Oracle and reducing the processing time.

  ## Solutions studied

  The optimizations of a DBA, which consisted of using **temporary tables** and **stored procedures**, were not conclusive:
  too little gain (10 to 20%) for a partial rewrite of our batch, and with the risk of introducing regressions.

  After measurements and calculations, the use of **pagination** over ranges of 100, 1,000 or even 10,000 records was also ruled out.
  In our context, it would have degraded performance. The choice to stick with a **JDBC cursor** was upheld.<br>On this occasion,
  we noticed that the time needed to set up an Oracle cursor preparing 1 million or 10 million records was of the same order of magnitude.

  Since we were already using one of the techniques offered by Spring Batch to parallelize our batch processing, why not call on its loyal services again?

  ![Physical data model of the MASTERPIECE, MUSIC_ALBUM and MOVIE tables](/2012/12/parallelisation-de-traitements-batchs-spring-batch/ParallélisationTraitementsBatch_MPD.jpg)
tags:
  - elasticsearch
  - spring-batch
  - test
title: Parallel processing with Spring Batch
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2012/12/parallel-processing-with-spring-batch/

---
## Context

![Spring Batch logo:right](/logo/logo-spring-framework.svg)
I recently took part in the development of a batch job able to index data coming from a third-party **database**
into the [Elasticsearch](http://www.elasticsearch.org/) search engine.
Developed in Java, this batch relies on [Spring Batch](http://static.springsource.org/spring-batch/),
the most famous batch processing framework in the Java ecosystem.  
More precisely, this batch is broken down into 2 Spring Batch jobs, very similar to each other:

1. the first one is able to initialize the search engine from scratch
1. and the second one only processes the daily data changes.

## The problem

During batch processing, the execution of the query by Oracle to prepare its **cursor** was identified as the most expensive operation,
far ahead of reading the records by **streaming** them across the network, processing them to build the Lucene documents to index,
or **writing them in bulk mode** to ElasticSearch.
As an example, on production volumes, the preparation on the Oracle server side of a SQL query returning 10 million records can take up to an hour and a half.

With the goal of getting the batch **under the 2-hour mark** at a low cost, 2 lines of optimization were studied:
reducing the execution time in Oracle and reducing the processing time.

## Solutions studied

The optimizations of a DBA, which consisted of using **temporary tables** and **stored procedures**, were not conclusive:
too little gain (10 to 20%) for a partial rewrite of our batch, and with the risk of introducing regressions.

After measurements and calculations, the use of **pagination** over ranges of 100, 1,000 or even 10,000 records was also ruled out.
In our context, it would have degraded performance. The choice to stick with a **JDBC cursor** was upheld.  
On this occasion, we noticed that the time needed to set up an Oracle cursor preparing 1 million or 10 million records was of the same order of magnitude.

Since we were already using one of the techniques offered by Spring Batch to parallelize our batch processing, why not call on its loyal services again?

## Spring Batch and its parallelization techniques

As stated in its reference manual, Spring Batch natively offers **4 techniques** to parallelize processing:

1. Multi-threaded Step (single process)
1. Parallel Steps (single process)
1. Remote Chunking of Step (multi process)
1. Partitioning a Step (single or multi process)

To optimize the batch, 2 of these techniques were used.

**Remote Chunking of Step** was ruled out from the start. In the client's context, installing a single batch in production is already quite an undertaking.
So installing several interconnected ones, I dare not imagine it: to be considered as a last resort.

The **Multi-threaded Step** is without doubt the simplest technique to implement. Only a bit of configuration is needed:
adding a `taskExecutor` to the tasklet to parallelize. The major consequence is that items may be processed out of order.  
A prerequisite for this technique is that the `ItemReader` and `ItemWriter` be **stateless** or **thread-safe**.
Spring Batch's
[`JdbcCursorItemReader`](https://github.com/spring-projects/spring-batch/blob/2.1.9.RELEASE/spring-batch-infrastructure/src/main/java/org/springframework/batch/item/database/JdbcCursorItemReader.java)
class inherits from the
[`AbstractItemCountingItemStreamItemReader`](https://github.com/spring-projects/spring-batch/blob/2.1.9.RELEASE/spring-batch-infrastructure/src/main/java/org/springframework/batch/item/support/AbstractItemCountingItemStreamItemReader.java)
class, which is not thread-safe.
Using a [`synchronized` wrapper](http://static.springsource.org/spring-batch/faq.html#threading-reader) could have been considered if the subclass of
[`JdbcCursorItemReader`](https://github.com/spring-projects/spring-batch/blob/2.1.9.RELEASE/spring-batch-infrastructure/src/main/java/org/springframework/batch/item/database/JdbcCursorItemReader.java)
developed for the needs of the batch did not itself rely on a stateful `RowMapper` that depends on the order in which the items are read.

**Parallel Steps** were implemented from the very beginning of the batch to process data of different types in parallel (e.g. Music and Movies).
Because of their joins, the SQL queries of each type differed. Before optimization, **9 steps** were already **executed in parallel** this way.

The fourth and last technique, **Partitioning a Step**, is the avenue we explored to reduce the execution time of the 3 longest steps.
It consists of partitioning the data according to a carefully chosen criterion (e.g. identifier, year, category),
the goal being to obtain partitions of equivalent size and therefore with the same processing time.  
Although it was not perfectly linearly distributed, the **discriminator** chosen for the batch was the business identifier of the data to index.
The data was split into **3 partitions**.
As expected, although the volume of data was divided by three, the time needed to set up the Oracle cursor did not decrease.
On the other hand, the processing time was divided by 3, bringing the batch execution time down from 3 hours to 2.  
Despite an increase in the number of queries executed simultaneously, the Oracle database showed no sign of weakness.
An overload could indeed have tarnished this result.

## Implementation example

After this long speech, nothing beats a little exercise.
For the needs of this post, and to capitalize on the experience gained with Spring Batch configuration,
I updated the [spring-batch-toolkit](https://github.com/arey/spring-batch-toolkit/) project hosted on GitHub.
The [`blog-parallelisation.zip`](https://github.com/arey/spring-batch-toolkit/archive/blog-parallelisation.zip) file contains all the mavenized source code.

I started from the simplest of examples: **a batch in charge of reading masterpieces from a database and then displaying them on the console**.

![Physical data model of the MASTERPIECE, MUSIC\_ALBUM and MOVIE tables](ParallélisationTraitementsBatch_MPD.jpg)

In the database, there are 2 types of masterpieces: movies and music albums.
As the physical data model diagram opposite shows, each type of masterpiece has its own table: `MOVIE` and `MUSIC_ALBUM` respectively.
The common data is normalized in the `MASTERPIECE` table.

As for the design of the batch, the **job** can be **broken down into 2 steps executed in parallel**,
one in charge of processing the music albums, the other the movies.
Once these 2 steps are finished, a **last step** displays the **total number of masterpieces processed**.

As the volume of albums is higher than that of movies, **the album step** **is split into 2 partitions** executed in parallel.

The requirement is simple. Let's take a TDD approach and start by writing an integration test.

First of all, let's tackle the **test data**, probably the most tedious part.
Executed when the embedded database is created, the
[`TestParallelAndPartitioning.sql`](https://raw.githubusercontent.com/arey/spring-batch-toolkit/blog-parallelisation/src/test/resources/com/javaetmoi/core/batch/test/TestParallelAndPartitioning.sql "Complete SQL script")
SQL script contains the DDL statements of the schema above as well as INSERT queries to populate it.

Here is a sample of the test data:

```tsql
Insert into MASTERPIECE (MASTERPIECE_ID, NAME, YEAR, GENRE) values (2, 'Star Wars: Episode IV - A New Hope!', 1977, 'Movie');
Insert into MOVIE (MOVIE_ID, MASTERPIECE_ID, REALISATOR, ACTORS) values (1, 2, 'George Lucas', 'Mark Hamill, Harrison Ford, Carrie Fisher');
…
Insert into MASTERPIECE (MASTERPIECE_ID, NAME, YEAR, GENRE) values (4, 'The Wall', 1979, 'Music');
Insert into MUSIC_ALBUM (ALBUM_ID, MASTERPIECE_ID, BAND) values (3, 4, 'Pink Floyd');
```

In total, **11 albums** and **8 movies** are listed.  
The [`TestParallelAndPartitioning`](https://github.com/arey/spring-batch-toolkit/blob/blog-parallelisation/src/test/java/com/javaetmoi/core/batch/test/TestParallelAndPartitioning.java "TestParallelAndPartitioning test class")
**test class** relies on **Spring Test**, **Spring Batch Test** and **JUnit**.

As the following code excerpt shows, the `JobLauncherTestUtils` class from **Spring Batch Test**
lets us run our one and only job without having to pass it any parameters, and wait for it to finish.

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration
public class TestParallelAndPartitioning extends AbstractSpringBatchTest {

    @Autowired
    private JobLauncherTestUtils testUtils;

    @Test
    public void launchJob() throws Exception {
        // Launch the parallelAndPartitioningJob
        JobExecution execution = testUtils.launchJob();

        // Batch Status
        assertEquals(ExitStatus.COMPLETED, execution.getExitStatus());

        // Movies
        assertEquals("8 movies", 8, getStepExecution(execution, "stepLogMovie").getWriteCount());

        // Music Albums
        StepExecution stepExecutionMusic = getStepExecution(execution, "stepLogMusicAlbum");
        assertEquals("11 music albums", 11, stepExecutionMusic.getWriteCount());
        Object gridSize = ExecutionContextTestUtils.getValueFromStep(stepExecutionMusic,
                "SimpleStepExecutionSplitter.GRID_SIZE");
        assertEquals("stepLogMusicAlbum divided into 2 partitions", 2L, gridSize);

        StepExecution stepExecPart0 = getStepExecution(execution,
                "stepLogMusicAlbumPartition:partition0");
        assertEquals("First partition processed 6 music albums", 6, stepExecPart0.getWriteCount());
        StepExecution stepExecPart1 = getStepExecution(execution,
                "stepLogMusicAlbumPartition:partition1");
        assertEquals("Second partition processed 5 music albums", 5, stepExecPart1.getWriteCount());
    }

```

The job execution is followed by assertions:

1. The job completed successfully
1. The `stepLogMovie` movie step processed the 8 expected movies
1. The `stepLogMusicAlbum` music album step processed the 11 expected albums
1. And looking more closely, the album step was split into two "sub-steps",
   `stepLogMusicAlbumPartition:partition0` and `stepLogMusicAlbumPartition:partition1`, which correspond, as their names suggest, to each of the 2 partitions.
   The 11 albums were separated into 2 batches of similar size, namely 6 and 5 albums. With 3 partitions, we could have expected a 4-4-3 split.

The batch configuration starts with the declaration of Spring infrastructure beans that are fairly generic for tests:

- An H2 in-memory database initialized with the schema of the 6 Spring Batch tables
- The transaction manager used by Spring Batch to manage its chunks
- The `JobRepository` in which the history and the execution context of the batches will be persisted
- The `SimpleJobLauncher` and `JobLauncherTestUtils` beans used to run the tested job

These beans are declared in the
[`AbstractSpringBatchTest-context.xml`](https://github.com/arey/spring-batch-toolkit/blob/blog-parallelisation/src/test/resources/com/javaetmoi/core/batch/test/AbstractSpringBatchTest-context.xml "Spring configuration file of the test infrastructure beans")
file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans" xmlns:jdbc="http://www.springframework.org/schema/jdbc"
 xmlns:p="http://www.springframework.org/schema/p" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:batch="http://www.springframework.org/schema/batch"
  xmlns:c="http://www.springframework.org/schema/c"
  xsi:schemaLocation="
           http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.2.xsd
           http://www.springframework.org/schema/batch http://www.springframework.org/schema/batch/spring-batch-2.2.xsd
           http://www.springframework.org/schema/jdbc http://www.springframework.org/schema/jdbc/spring-jdbc-3.2.xsd
        ">

  <!-- Create an in-memory Spring Batch database from the schema included into the spring-batch-core module -->
  <jdbc:embedded-database id="dataSource" type="H2">
    <jdbc:script location="classpath:org/springframework/batch/core/schema-drop-h2.sql" />
    <jdbc:script location="classpath:org/springframework/batch/core/schema-h2.sql" />
  </jdbc:embedded-database>

  <!-- Datasource transaction manager used for the Spring Batch Repository and batch processing -->
  <bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager"
    p:dataSource-ref="dataSource" />

  <!-- Helps with testing (autowired, injected in the test instance) -->
  <bean class="org.springframework.batch.test.JobLauncherTestUtils" lazy-init="true" />

  <!-- Starts a job execution -->
  <bean id="jobLauncher" class="org.springframework.batch.core.launch.support.SimpleJobLauncher">
    <property name="jobRepository" ref="jobRepository" />
  </bean>

  <!-- In-memory database repository -->
  <batch:job-repository id="jobRepository" />

</beans>
```

Most of the Spring configuration is defined in the
[`TestParallelAndPartitioning-context.xml`](https://github.com/arey/spring-batch-toolkit/blob/blog-parallelisation/src/test/resources/com/javaetmoi/core/batch/test/TestParallelAndPartitioning-context.xml "Spring application context configuration file of the TestParallelAndPartitioning test")
file, from which the following excerpts are taken.  
In addition to the schema required by Spring Batch's persistent `JobRepository`, the 3 tables of our example are created
and then populated with our dataset of 19 masterpieces:

```xml
  <!-- Initialize database with 8 movies and 11 music albums -->
  <jdbc:initialize-database>
    <jdbc:script location="classpath:com/javaetmoi/core/batch/test/TestParallelAndPartitioning.sql" />
  </jdbc:initialize-database>
```

A **thread pool** will be used to parallelize the job. This pool is sized to 4 threads:
one thread for each of the 2 parallel steps + one thread for each of the 2 "sub-steps" corresponding to the 2 partitions.

```xml
  <!-- Thread pools : 1 thread for stepLogMovie and 3 threads for stepLogMusicAlbum -->
  <task:executor id="batchTaskExecutor" pool-size="4" />
```

Next comes the declaration of the Spring Batch **job**. The `split` and `flow` tags are used to implement the **Parallel Steps**.
Combined with the `task-executor` attribute, the sequence of the Steps referenced by the flows is then no longer linear.  
The 2 flows `flowMovie` and `flowMusicAlbum` are executed in parallel. Once these 2 flows are finished, the `stepEnd` step will end the job.

```xml
  <!-- Job combining both parallel steps and an local partitions -->
  <batch:job id="parallelAndPartitioningJob">
    <batch:split id="splitIndexDelta" task-executor="batchTaskExecutor" next="stepEnd">
      <!-- 2 parall steps. The first one will be partitioned -->
      <batch:flow parent="flowMusicAlbum" />
      <batch:flow parent="flowMovie" />
    </batch:split>
    <!-- The stepEnd will be executed after the 2 flows flowMusicAlbum and flowMovie -->
    <batch:step id="stepEnd">
      <batch:tasklet>
        <bean class="com.javaetmoi.core.batch.test.EndTasklet" />
      </batch:tasklet>
    </batch:step>
  </batch:job>
```

Made up of a single **step** (without partitions), the declaration of the `flowMovie` flow in charge of logging the **movies** is the simplest.
Of type **chunk**, the step has a reader that uses a **JDBC cursor** to iterate over the list of movies.
The `BeanPropertyRowMapper` class performs the mapping between the columns of the SQL query's `ResultSet` and the `Movie` Java bean;
it relies on the column names and on the bean's property names.

The **writer** displays the properties of the `Movie` bean using the `ToStringBuilder.reflectionToString()` method from Apache Commons Lang.  
The chunk's `commit-interval` attribute is deliberately set to 2. This way, the writer is called every 2 movies.
This makes it easier to see how the different threads interleave.

```xml
  <!-- The movie flow is composed of a single step that reads all movies then log them -->
  <batch:flow id="flowMovie">
    <batch:step id="stepLogMovie">
      <batch:tasklet>
        <batch:chunk writer="anyObjectWriter" commit-interval="2">
          <batch:reader>
            <bean class="org.springframework.batch.item.database.JdbcCursorItemReader" p:dataSource-ref="dataSource">
              <property name="rowMapper">
                <bean class="org.springframework.jdbc.core.BeanPropertyRowMapper" c:mappedClass="com.javaetmoi.core.batch.test.Movie" />
              </property>
              <property name="sql">
                <value><![CDATA[
                select a.masterpiece_id as id, name, year, realisator, actors
                from masterpiece a
                    inner join movie b on a.masterpiece_id=b.masterpiece_id
                where genre='Movie'
            ]]></value>
              </property>
            </bean>
          </batch:reader>
        </batch:chunk>
      </batch:tasklet>
    </batch:step>
  </batch:flow>
```

The flow in charge of processing the music albums is also made up of a single step: `stepLogMusicAlbum`.
This one is **partitioned** into 2 (`grid-size="2"` property of the handler). The same thread pool is used to process the 2 partitions.
The bean in charge of partitioning the data is referenced: `partitionerMusicAlbum`.
The processing of the partitioned "sub-steps" is entrusted to the `stepLogMusicAlbumPartition` bean.

```xml
  <!-- The music flow is composed of a single step which is partitioned -->
  <batch:flow id="flowMusicAlbum">
    <batch:step id="stepLogMusicAlbum">
      <!-- Executes partition steps locally in separate threads of execution -->
      <batch:partition step="stepLogMusicAlbumPartition" partitioner="partitionerMusicAlbum">
        <batch:handler grid-size="2" task-executor="batchTaskExecutor" />
      </batch:partition>
    </batch:step>
  </batch:flow>
```

The `partitionerMusicAlbum` bean relies on the
[`ColumnRangePartitioner`](http://static.springsource.org/spring-batch/apidocs/org/springframework/batch/sample/common/ColumnRangePartitioner.html)
class borrowed from the [Spring Batch samples](http://static.springsource.org/spring-batch/spring-batch-samples/index.html "Spring Batch Samples home page").
The **partition key** must be given to it as a **table name / column name pair**.  
Technically, this class uses this data to retrieve the **minimum** and **maximum values** of the key. To do so, 2 SQL queries are executed.
From the min and the max, and knowing the number of partitions to create (grid-size), it calculates **data intervals of equivalent size**.
For the partitions to be of equivalent size in terms of data, the key values must be uniformly distributed.
This is for example the case with a technical identifier generated by a database sequence and for which no data is ever deleted (no gaps).
The `minValue` and `maxValue` keys of each interval are made available in the **execution context** of each "sub-step".

```xml
  <!-- The partitioner finds the minimum and maximum primary keys in the music album table to obtain a count of rows and
    then calculates the number of rows in the partition -->
  <bean id="partitionerMusicAlbum" class="com.javaetmoi.core.batch.partition.ColumnRangePartitioner">
    <property name="dataSource" ref="dataSource" />
    <property name="table" value="music_album" />
    <property name="column" value="album_id" />
  </bean>
```

Like its cousin `stepLogMovie`, the `stepLogMusicAlbumPartition` bean is made up of a chunk tasklet.
It references 2 beans defined further down in the configuration file: `readerMusicAlbum` and `anyObjectWriter`,
the latter already being used by the `stepLogMovie` bean.

```xml
  <!-- Read music albums from database then write them into logs -->
  <batch:step id="stepLogMusicAlbumPartition">
    <batch:tasklet>
      <batch:chunk reader="readerMusicAlbum" writer="anyObjectWriter" commit-interval="2" />
    </batch:tasklet>
  </batch:step>
```

Compared to the one in charge of reading the movies, the `readerMusicAlbum` bean stands out in 2 ways:

1. The SQL query filters the masterpieces not only by genre (`where genre='Music'`),
   but also by a range of identifiers (`and  b.album_id >= ? and b.album_id <= ?`) related to the partitioning key.
   This query is therefore dynamic. Based on a JDBC `PreparedStatement`, it is executed as many times as there are partitions to process.

1. The 2 **query parameters** (symbolized by a ?) are **evaluated dynamically** from the step's execution context.
   A Spring Expression Language (SpEL) expression is used in the definition of the anonymous bean based on the `ListPreparedStatementSetter` class.
   This is possible thanks to the **scope** of the reader bean, which is of type **step** (scope="step").

```xml
  <!-- JdbcCursorItemReader in charge of selecting music albums by id range -->
  <bean id="readerMusicAlbum" class="org.springframework.batch.item.database.JdbcCursorItemReader" scope="step"
    p:dataSource-ref="dataSource">
    <property name="rowMapper">
      <bean class="org.springframework.jdbc.core.BeanPropertyRowMapper" c:mappedClass="com.javaetmoi.core.batch.test.MusicAlbum" />
    </property>
    <property name="sql">
      <value><![CDATA[
                select a.masterpiece_id as id, name, year, band
                from masterpiece a
                    inner join music_album b on a.masterpiece_id=b.masterpiece_id
                where genre='Music'
                      and  b.album_id >= ? and b.album_id <= ?
            ]]></value>
    </property>
    <property name="preparedStatementSetter">
      <bean class="org.springframework.batch.core.resource.ListPreparedStatementSetter">
        <property name="parameters">
          <list>
            <!-- SPeL parameters order is important because it referes to "where album_id >= ? and album_id <= ?" -->
            <value>#{stepExecutionContext[minValue]}</value>
            <value>#{stepExecutionContext[maxValue]}</value>
          </list>
        </property>
      </bean>
    </property>
  </bean>
```

After trimming the logs and adding a `Thread.sleep(50)` to the `ConsoleItemWriter` class, here is the result of the batch execution:

```diff
Job: [FlowJob: [name=parallelAndPartitioningJob]] launched with the following parameters: [{timestamp=1354297881856}]
Executing step: [stepLogMusicAlbum]
Executing step: [stepLogMovie]
Movie[realisator=George Lucas,actors=Mark Hamill, Harrison Ford, Carrie Fisher,id=2,name=Star Wars: Episode IV - A New Hope!,year=1977]
Movie[realisator=Richard Marquand,actors=Mark Hamill, Harrison Ford, Carrie Fisher,id=6,name=Star Wars : Episode VI - Return of the Jedi,year=1983]
Movie[realisator=Paul Verhoeven,actors=Arnold Schwarzenegger, Sharon Stone,id=7,name=Total Recal,year=1990]
Movie[realisator=James Cameron,actors=Arnold Schwarzenegger,id=11,name=Terminator 2 : Judgement Day,year=1991]
MusicAlbum[band=The Beatles,id=1,name=Help!,year=1965]
MusicAlbum[band=The Police,id=3,name=Outlandos d'Amour!,year=1978]
MusicAlbum[band=Metallica,id=10,name=Black Album,year=1991]
MusicAlbum[band=Radiohead,id=13,name=OK Computer,year=1997]
Movie[realisator=Quentin Tarantino,actors=John Travolta, Samuel L. Jackson, Uma Thurman,id=12,name=Pulp Fiction,year=1994]
Movie[realisator=Peter Jackson,actors=Elijah Wood, Sean Astin,id=15,name=The Lord of the Rings: The Return of the King,year=2003]
MusicAlbum[band=Pink Floyd,id=4,name=The Wall,year=1979]
MusicAlbum[band=U2,id=5,name=War,year=1983]
MusicAlbum[band=Muse,id=14,name=Showbiz,year=1999]
MusicAlbum[band=Muse,id=16,name=The Resistance,year=2009]
Movie[realisator=Christopher Nolan,actors=Leonardo DiCaprio, Marion Cotillard,id=17,name=Inception,year=2010]
Movie[realisator=Christopher Nolan,actors=Christian Bale, Gary Oldman,id=18,name=The Dark Knight Rises,year=2012]
MusicAlbum[band=U2,id=8,name=Achtung Baby,year=1991]
MusicAlbum[band=Nirvana,id=9,name=Nevermind,year=1991]
MusicAlbum[band=Saez,id=19,name=Messina,year=2012]
Executing step: [stepEnd]
19 masterpiece(s) have been processed
Job: [FlowJob: [name=parallelAndPartitioningJob]] completed with the following parameters: [{timestamp=1354297881856}] and the following status: [COMPLETED]
```

These traces confirm that the processing of the masterpieces is evenly distributed over time and between the different threads,
with movies and music albums alternating, and albums from the 2 partitions processed in parallel.

## Conclusion

For minimal effort, barely a few hours of development, the execution time of the batch dropped by 33%,
with a throughput of around 5,000 documents per second indexed into ElasticSearch. So why deprive yourself of it?

The Spring Batch documentation must be followed carefully to avoid falling into certain traps related to parallelization.
The [official documentation](http://docs.spring.io/spring-batch/reference/html/ "Spring Batch reference manual in HTML or PDF"),
the book [Spring Batch in Action](http://www.amazon.fr/Spring-Batch-Action-Arnaud-Cogoluegnes/dp/1935182951 "Spring Batch in Action on Amazon")
and now this post should be sufficient sources to understand and implement at least 2 of the techniques natively offered by Spring Batch:
Parallel Steps and Partitioning a Step.
