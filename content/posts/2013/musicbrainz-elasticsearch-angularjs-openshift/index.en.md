---
author: Antoine Rey
categories:
  - experience-report
date: "2013-11-15T19:35:01+00:00"
toc: true
thumbnail: logo-musicbrainz.jpg
usePageBundles: true
summary: |-
  For the purposes of a workshop on Elasticsearch, I had some fun **indexing a music encyclopedia**
  and putting online a small **HTML 5 application** for running **searches**.

  As the source of music data, I chose **[MusicBrainz](http://musicbrainz.org/ "MusicBrainz Home")**, an open platform that collects metadata
  about artists, their albums and their songs, and then makes it available to the public.

  To index the data from a PostgreSQL database, I preferred **Spring Batch** over a river.
  For the UI, I adapted a prototype based on **AngularJS**, jQuery and Bootstrap that [Lucian Precup](https://twitter.com/lucianprecup)
  had built for the [Scrum Day 2013](http://agenda2013.scrumday.fr/event/149).
  Putting the Elasticsearch index online gave me the opportunity to try out Red Hat's **OpenShift** Cloud platform.

  The purpose of this article is to describe the various steps I needed to go through to build my demo, and to explain what I have made freely available
  on [GitHub](https://github.com/arey/musicbrainz-elasticsearch)
  and on the [Internet](http://musicsearch.javaetmoi.com/).
tags:
  - angularjs
  - cloud
  - dbsetup
  - elasticsearch
  - spring-batch
title: Elasticize the MusicBrainz database on OpenShift
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/11/elasticize-the-musicbrainz-database-on-openshift/

---
![logo-musicbrainz:right](logo-musicbrainz.jpg) For the purposes of a workshop on Elasticsearch, I had some fun **indexing a music encyclopedia**
and putting online a small **HTML 5 application** for running **searches**.

As the source of music data, I chose **[MusicBrainz](http://musicbrainz.org/ "MusicBrainz Home")**, an open platform that collects metadata
about artists, their albums and their songs, and then makes it available to the public.

To index the data from a PostgreSQL database, I preferred **Spring Batch** over a river.
For the UI, I adapted a prototype based on **AngularJS**, jQuery and Bootstrap that [Lucian Precup](https://twitter.com/lucianprecup)
had built for the [Scrum Day 2013](http://agenda2013.scrumday.fr/event/149).
Putting the Elasticsearch index online gave me the opportunity to try out Red Hat's **OpenShift** Cloud platform.

The purpose of this article is to describe the various steps I needed to go through to build my demo, and to explain what I have made freely available
on [GitHub](https://github.com/arey/musicbrainz-elasticsearch)
and on the [Internet](http://musicsearch.javaetmoi.com/).

## Overview

The following diagram shows the architecture I set up.

![MusicBrainz indexing batch](2013-11-musicbrainz-elastique.png)

An indexing batch connects to the MusicBrainz database over JDBC and indexes the music albums into Elasticsearch.
An HTML 5 application is used to query the Elasticsearch index.

## The MusicBrainz database

Just as IMDb does for cinema, MusicBrainz is a **database dedicated to music**.
It lists artists, bands, albums, cover art and songs from all over the world.
Besides the music database, MusicBrainz also offers a graphical interface for running searches, browsing the data and helping to enrich the database.
[Last.fm](http://blog.last.fm/2011/11/24/the-brainz-are-back-in-town),
[The Guardian](http://www.theguardian.com/open-platform/blog/linked-data-open-platform)
and even the [BBC](http://www.bbc.co.uk/music/brainz/) interface with MusicBrainz.  
Because the PostgreSQL database of the MusicBrainz.org site is not accessible from the Internet, but also because I wanted to be able to run my demo
disconnected from the network, I looked for a way to install the database locally. MusicBrainz offers 2 solutions:

1. Download the [virtual machine image](http://musicbrainz.org/doc/MusicBrainz_Server/Setup) of the MusicBrainz server, or
1. Download the latest archive of the PostgreSQL database and install it by following the instructions in
   [INSTALL.md](https://github.com/metabrainz/musicbrainz-server/blob/master/INSTALL.md)

For my part, I went for the simplest solution: installing a VM. Available in OVA format, it can be deployed in VirtualBox as well as in VMware.
Once you have completed the [VM installation guide](http://musicbrainz.org/doc/MusicBrainz_Server/Setup),
2 more steps are needed for the host to be able to access the PostgreSQL database:

1. _[![VirtualBox NAT settings for MusicBrainz](2013-11-virtualbox-musicbrainz-nat.png)](2013-11-virtualbox-musicbrainz-nat.png)_**Configure port
   forwarding**: VirtualBox can redirect the TCP connections made to a port of the host to another port of the VM.
   Since the PostgreSQL database listens on port 5432, the following rule can be added through the VirtualBox interface:
   `PostgreSQL database - TCP - host : 5432 / guest : 5432`
1. **Configure PostgreSQL**: as a security measure, the PostgreSQL database does not allow remote access.
   For the batch running on the host OS to be able to connect to it,
   [these instructions](http://www.cyberciti.biz/tips/postgres-allow-remote-access-tcp-connection.html) must be followed.
   Start the VM, log in to it (login: vm / musicbrainz) and edit the 2 configuration files `pg_hba.conf` and `postgresql.conf`.

From the host, it is now possible to connect to the database with any SQL client (SQuirreL, pgAdmin...). Use the following connection settings:

- URL: jdbc:postgresql://localhost:5432/musicbrainz
- Login: musicbrainz / musicbrainz

The Java batch is now able to fetch the data to index.

### Local Elasticsearch server

The batch connects to an Elasticsearch cluster. You therefore need to install a cluster, whether on your development workstation or on another machine.
Installing an Elasticsearch server could not be simpler. A few command lines are all it takes.
For further explanations, I refer you to Tanguy Leroux's article
[Premiers pas avec ElasticSearch](http://blog.zenika.com/index.php?post/2012/11/14/Premiers-pas-avec-ElasticSearch-Partie-1)
(First steps with ElasticSearch). Given the volume of data and the light load, a single node is more than enough.

## The indexing batch

The batch does not index the whole MusicBrainz database. It confines itself to **music albums**, which are a subset of the `release groups`.
Only the "main" albums are indexed. Singles, EPs, compilations, live albums and other remixes are not indexed.

The indexing batch consists of a single Spring Batch job.
The configuration of the **infrastructure beans** the batch relies on is spread across the files
[`applicationContext-datasource.xml`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/resources/com/javaetmoi/elasticsearch/musicbrainz/batch/applicationContext-datasource.xml),
[`applicationContext-elasticsearch.xml`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/resources/com/javaetmoi/elasticsearch/musicbrainz/batch/applicationContext-elasticsearch.xml)
and [`applicationContext-batch.xml`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/resources/com/javaetmoi/elasticsearch/musicbrainz/batch/applicationContext-batch.xml).
They declare:

- the MusicBrainz data source and its transaction manager,
- an Elasticsearch client declared through the Spring bean factory provided by David Pilato
  in the [spring-elasticsearch](https://github.com/dadoonet/spring-elasticsearch) project,
- an in-memory `JobRepository` and a Spring Batch `JobLauncher`.

Declared in the
[`applicationContext-job.xml`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/resources/com/javaetmoi/elasticsearch/musicbrainz/batch/applicationContext-job.xml) file,
the `musicAlbumJob` job is broken down into 4 successive steps:

1. Deletion of any previous index
1. Creation of the **musicalbum index**
1. Definition of the **album document type**
1. Indexing into Elasticsearch

The job definition presents no particular difficulty:

```xml
  <job id="musicAlbumJob" xmlns="http://www.springframework.org/schema/batch">
    <step id="deleteIndexIfExists" next="createIndexSettings">
      <tasklet ref="deleteIndexTasklet" />
    </step>
    <step id="createIndexSettings" next="createIndexMapping">
      <tasklet ref="createIndexSettingsTasklet" />
    </step>
    <step id="createIndexMapping" next="indexMusicAlbum">
      <tasklet ref="createIndexMappingTasklet" />
    </step>
    <step id="indexMusicAlbum">
      <!-- Executes partition steps locally in separate threads of execution -->
      <batch:partition step="indexMusicAlbumPartition" partitioner="partitionerMusicAlbum">
        <batch:handler grid-size="${batch.partition}" task-executor="batchTaskExecutor" />
      </batch:partition>
    </step>
  </job>
```

Note on line 13 that the batch takes advantage of the partitioning mechanism presented in the previous post
[Parallelizing batch processing](/2012/12/parallelisation-de-traitements-batchs-spring-batch/).
Each of the beans referenced by the steps is defined in the same Spring configuration file. The first 3 steps are implemented with tasklets:

```xhtml
  <bean id="deleteIndexTasklet" class="com.javaetmoi.core.batch.tasklet.DeleteElasticIndexTasklet"
    p:esClient-ref="esClient" p:indexName="${es.index}" />

  <bean id="createIndexSettingsTasklet" class="com.javaetmoi.core.batch.tasklet.CreateElasticIndexSettingsTasklet"
    p:esClient-ref="esClient" p:indexName="${es.index}" p:indexSettings="${es.settings.filename}" />

  <bean id="createIndexMappingTasklet" class="com.javaetmoi.core.batch.tasklet.CreateElasticIndexMappingTasklet"
    p:esClient-ref="esClient" p:indexName="${es.index}" p:indexMapping="${es.mapping.filename}" p:mappingType="${es.mapping.type}" />
```

Based on the Elasticsearch Java API, these tasklets are generic enough to be reused in other projects.
Until I contribute them, who knows, to Olivier Bazoud's [spring-batch-elasticsearch](https://github.com/obazoud/spring-batch-elasticsearch) project,
I have made them available in version 0.2 of the [spring-batch-toolkit](https://github.com/arey/spring-batch-toolkit) project.

As an example, here is an extract from the
[`CreateElasticIndexSettingsTasklet`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/core/batch/tasklet/CreateElasticIndexSettingsTasklet.java) tasklet:

```java
public class CreateElasticIndexSettingsTasklet implements Tasklet {

    private static final Logger LOG = LoggerFactory.getLogger(CreateElasticIndexSettingsTasklet.class);

    private Client              esClient;

    private String              indexName;

    private Resource            indexSettings;

    @PostConstruct
    public void afterPropertiesSet() {
        Assert.notNull(esClient, "esClient must not be null");
        Assert.notNull(indexName, "indexName must not be null");
        Assert.notNull(indexSettings, "indexSettings must not be null");
    }

    @Override
    public RepeatStatus execute(StepContribution contribution, ChunkContext chunkContext) throws Exception {
        LOG.debug("Creating the index {} settings", indexName);

        String source = IOUtils.toString(indexSettings.getInputStream(), "UTF-8");
        CreateIndexRequestBuilder createIndexReq = esClient.admin().indices().prepareCreate(indexName);
        createIndexReq.setSettings(source);
        CreateIndexResponse response = createIndexReq.execute().actionGet();
        if (!response.isAcknowledged()) {
            throw new RuntimeException("The index settings has not been acknowledged");
        }

        esClient.admin().indices().refresh(new RefreshRequest(indexName)).actionGet();

        LOG.info("Index {} settings created", indexName);
        return RepeatStatus.FINISHED;
    }

    /**
     * Sets the Elasticsearch client used to defined index settings.
     *
     * @param esClient
     *            Elasticsearch client
     */
    public void setEsClient(Client esClient) {
        this.esClient = esClient;
    }

    /**
     * Sets the name of the index where documents will be stored
     *
     * @param indexName
     *            name of the Elasticsearch index
     */
    public void setIndexName(String indexName) {
        this.indexName = indexName;
    }

    /**
     * Sets the JSON resource defining index settings.
     *
     * @param indexSettings
     *            Spring resource descriptor, such as a file or class path resource.
     */
    public void setIndexSettings(Resource indexSettings) {
        this.indexSettings = indexSettings;
    }
}
```

The `indexMusicAlbumPartition` partition bean, for its part, relies on a Spring Batch _chunk_ made up of a _reader_, a _writer_
and a composite _processor_:

```xml
  <!-- Read music albums from database then index them into ElasticSearch -->
  <batch:step id="indexMusicAlbumPartition">
    <tasklet transaction-manager="musicBrainzTransactionManager">
      <chunk reader="musicAlbumReader" processor="musicAlbumProcessor" writer="musicAlbumWriter"
        commit-interval="${batch.commit.interval}" retry-limit="3">
        <retryable-exception-classes>
          <include class="org.elasticsearch.client.transport.NoNodeAvailableException" />
          <include class="org.elasticsearch.transport.ReceiveTimeoutTransportException" />
        </retryable-exception-classes>
      </chunk>
      <listeners>
        <listener>
            <bean class="com.javaetmoi.core.batch.listener.LogStepListener" scope="step"
                p:commitInterval="${batch.commit.interval}"/>
        </listener>
      </listeners>
    </tasklet>
  </batch:step>
```

In the properties file that configures the batch, the chunk size (`commit-interval`) is set to 5,000 albums.

The `musicAlbumReader` bean uses Spring Batch's
[`JdbcCursorItemReader`](http://docs.spring.io/spring-batch/apidocs/org/springframework/batch/item/database/JdbcCursorItemReader.html) class
to execute the SQL query that reads the albums.
This query joins 10 tables and filters on criteria that produce a `ResultSet` in which an album corresponds to one row only.
The `reader` therefore has no row aggregation to perform.
Enriching the album with multi-valued data (e.g. tags) is done in the processing phase.  
To understand the query, the [MusicBrainz physical data model](http://musicbrainz.org/doc/MusicBrainz_Database/Schema) can be consulted online.

```xml
  <bean id="musicAlbumReader" class="org.springframework.batch.item.database.JdbcCursorItemReader" scope="step"
    p:dataSource-ref="musicBrainzDataSource" p:rowMapper-ref="albumRowMapper">
    <property name="sql">
      <value><![CDATA[
            SELECT
                release_group.id AS albumId,
                release_group.gid AS albumGid,
                release_group.type AS albumPrimaryTypeId,
                release_name.name AS albumName,
                artist_name.name AS artistName,
                artist.gid AS artistGid,
                artist.type as artistTypeId,
                artist.begin_date_year artistBeginDateYear,
                artist.gender as artistGenderId,
                area.name as artistCountryName,
                artist_meta.rating artistRatingScore,
                artist_meta.rating_count artistRatingCount,
                release_group_meta.first_release_date_year albumYear,
                release_group_meta.rating albumRatingScore,
                release_group_meta.rating_count albumRatingCount
            FROM
                artist
             INNER JOIN artist_credit_name
                ON artist_credit_name.artist = artist.id
             INNER JOIN artist_credit
                ON artist_credit.id = artist_credit_name.artist_credit
             INNER JOIN release_group
                ON release_group.artist_credit = artist_credit.id
             INNER JOIN release_name
                ON release_name.id = release_group.name
             INNER JOIN artist_name
               ON artist.name = artist_name.id
             INNER JOIN area
               ON artist.area = area.id
             LEFT OUTER JOIN release_group_secondary_type_join
                ON release_group_secondary_type_join.release_group = release_group.id
             LEFT OUTER JOIN artist_meta
                ON artist.id = artist_meta.id
             LEFT OUTER JOIN release_group_meta
                ON release_group_meta.id = release_group.id
            WHERE
                release_group.type = '1'
                  AND artist_credit.artist_count = 1
                AND release_group_secondary_type_join.secondary_type IS NULL
                AND release_group.id >= ? and release_group.id <= ?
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

The [`ResultSet`](http://docs.oracle.com/javase/7/docs/api/java/sql/ResultSet.html) is mapped by the
[`AlbumRowMapper`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/elasticsearch/musicbrainz/batch/mapper/AlbumRowMapper.java) class, which implements
Spring JDBC's [`RowMapper`](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/jdbc/core/RowMapper.html) interface.
The `reader` outputs an instance of the
[`Album`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/elasticsearch/musicbrainz/domain/Album.java) class.

```java
public class Album {

	private Integer id;

	private String gid;

	private String name;

	private ReleaseGroupPrimaryType type;

	private Integer year;

	private Rating rating = new Rating();

	private Artist artist = new Artist();

	private List<String> tags;
```

At this stage, the list of tags used in MusicBrainz to describe the musical genre of an album is empty.

The `musicAlbumProcessor` bean is made up of 2 successive operations embodied by 2 classes:
[`EnhanceAlbumProcessor`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/elasticsearch/musicbrainz/batch/item/EnhanceAlbumProcessor.java)
and [`MusicAlbumDocumentProcessor`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/elasticsearch/musicbrainz/batch/item/MusicAlbumDocumentProcessor.java).
The first one executes a JDBC query to load the tags of the album.
The second one transforms the Album class into a document that can be indexed in Elasticsearch.

```xml
  <bean id="musicAlbumProcessor" class="org.springframework.batch.item.support.CompositeItemProcessor">
    <property name="delegates">
        <list>
            <bean class="com.javaetmoi.elasticsearch.musicbrainz.batch.item.EnhanceAlbumProcessor" />
            <bean class="com.javaetmoi.elasticsearch.musicbrainz.batch.item.MusicAlbumDocumentProcessor"
                p:documentType="${es.mapping.type}" />
        </list>
    </property>
  </bean>
```

The [`MusicAlbumDocumentProcessor`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/elasticsearch/musicbrainz/batch/item/MusicAlbumDocumentProcessor.java) class
indirectly implements Spring Batch's
[`ItemProcessor`](http://docs.spring.io/spring-batch/apidocs/org/springframework/batch/item/ItemProcessor.html) interface.
It takes an [`Album`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/elasticsearch/musicbrainz/domain/Album.java) as input
and transforms it into an [`EsDocument`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/core/batch/item/EsDocument.java).
The `EsDocument` class models a document that can be indexed in Elasticsearch.
It has an **identifier**, a **type**, a **content** and optionally a **version**.
This class is generic enough to have been factored out into the [spring-batch-toolkit](https://github.com/arey/spring-batch-toolkit) project.

```java
public class EsDocument {

    private String          id;

    private String          type;

    private Long            version;

    private XContentBuilder contentBuilder;

    /**
     * EsDocument constructor.
     *
     * @param type
     *            type of the Elasticsearch document
     * @param contentBuilder
     *            Elasticsearch helper to generate JSON content.
     */
    public EsDocument(String type, XContentBuilder contentBuilder) {
        this.type = type;
        this.contentBuilder = contentBuilder;
    }

    protected String getId() {
        return id;
    }

    /**
     * Set the ID of a document which identifies a document.
     *
     * @param id
     *            ID of a document (may be <code>null</code>)
     */
    public void setId(String id) {
        this.id = id;
    }

    protected XContentBuilder getContentBuilder() {
        return contentBuilder;
    }

    protected String getType() {
        return type;
    }

    /**
     * Sets the version, which will cause the index operation to only be performed if a matching
     * version exists and no changes happened on the doc since then.
     *
     * @param version
     *            version of a document
     * @see http://www.elasticsearch.org/blog/versioning/
     */
    protected void setVersion(Long version) {
        this.version = version;
    }

    protected boolean isVersioned() {
        return version !=null;
    }

    public Long getVersion() {
        return version;
    }

}
```

The [`XContentBuilder`](https://github.com/elasticsearch/elasticsearch/blob/v0.90.5/src/main/java/org/elasticsearch/common/xcontent/XContentBuilder.java)
type is part of the Elasticsearch Java API. It is used to build the representation of a JSON object in memory.
The abstract class [`EsDocumentProcessor`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/core/batch/item/EsDocumentProcessor.java), which
[`MusicAlbumDocumentProcessor`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/elasticsearch/musicbrainz/batch/item/MusicAlbumDocumentProcessor.java) extends,
implements the **template method pattern** and drives the creation of the
[`EsDocument`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/core/batch/item/EsDocument.java).
The JSON object is built by hand, using the `startObject`, `field`, `array` and `endObject` methods exposed by the `XContentBuilder`.
As an alternative, [Jackson](https://github.com/FasterXML/jackson) could have been used to serialize the
[`Album`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/elasticsearch/musicbrainz/domain/Album.java) class to JSON.

The **musicAlbumWriter** bean completes the batch processing.
It uses Elasticsearch's _bulk request_ feature to index all the documents read in a chunk (i.e. 5,000 here) at the same time.
Also factored out into the [spring-batch-toolkit](https://github.com/arey/spring-batch-toolkit) project,
the [`EsDocumentWriter`](https://github.com/arey/musicbrainz-elasticsearch/blob/musicbrainz-elasticsearch-1.0.0/src/main/java/com/javaetmoi/core/batch/item/EsDocumentWriter.java) class brings the code together:

```java
/**
 * Index several documents in a single bulk request.
 */
public class EsDocumentWriter implements ItemWriter<EsDocument> {

    private static final Logger LOG = LoggerFactory.getLogger(EsDocumentWriter.class);

    private Client              esClient;

    private String              indexName;

    private Long                timeout;

    @PostConstruct
    public void afterPropertiesSet() {
        Assert.notNull(esClient, "esClient must not be null");
        Assert.notNull(indexName, "indexName must not be null");
    }

    @Override
    public final void write(List<? extends EsDocument> documents) throws Exception {
        BulkRequestBuilder bulkRequest = esClient.prepareBulk();
        for (EsDocument doc : documents) {
            IndexRequestBuilder request = esClient.prepareIndex(indexName, doc.getType()).setSource(
                    doc.getContentBuilder());
            request.setId(doc.getId());
            if (doc.isVersioned()) {
                request.setVersion(doc.getVersion());
            }
            bulkRequest.add(request);
        }
        BulkResponse response;
        if (timeout != null) {
            response = bulkRequest.execute().actionGet(timeout);
        } else {
            response = bulkRequest.execute().actionGet();
        }
        processResponse(response);
    }

    private void processResponse(BulkResponse response) {
        if (response.hasFailures()) {
            String failureMessage = response.getItems()[0].getFailureMessage();
            throw new ElasticSearchException("Bulk request failed. First failure message: " + failureMessage);
        }
        LOG.info("{} documents indexed into ElasticSearch in {} ms", response.getItems().length,
                response.getTookInMillis());
    }

    /**
     * Sets the Elasticsearch client used for bulk request.
     *
     * @param esClient
     *            Elasticsearch client
     */
    public void setEsClient(Client esClient) {
        this.esClient = esClient;
    }

    /**
     * Sets the name of the index where documents will be stored.
     *
     * @param indexName
     *            name of the Elasticsearch index
     */
    public void setIndexName(String indexName) {
        this.indexName = indexName;
    }

    /**
     * Waits if necessary for at most the given time for the computation to complete, and then
     * retrieves its result, if available.
     *
     * @param timeout
     *            the maximum time in milliseconds to wait
     */
    public void setTimeout(Long timeout) {
        this.timeout = timeout;
    }

}
```

As output, here is an example of the JSON document representing the album "Achtung Baby" by the band U2:

```json
{
    "id": "744c7a1b-ac79-35c4-bd92-7e2c6a24c8d8",
    "name": "Achtung Baby",
    "year": 1991,
    "tags": [
        "rock",
        "pop rock",
        "pop",
        "album rock",
        "90s"
    ],
    "rating": {
        "score": 84,
        "count": 15
    },
    "artist": {
        "name": "U2",
        "id": "a3cb23fc-acd3-4ce0-8f36-1e5aa6a18432",
        "type_id": 2,
        "type_name": "Group",
        "begin_date_year": "1976",
        "country_name": "Ireland",
        "rating": {
            "score": 87,
            "count": 21
        }
    }
}
```

## Elasticsearch mapping

As explained earlier, the batch is responsible for creating the **musicalbum index**. Besides the number of **shards** and **replicas**,
the [`es-index-settings.json`](https://github.com/arey/musicbrainz-elasticsearch/blob/master/src/main/resources/com/javaetmoi/elasticsearch/musicbrainz/batch/es-index-settings.json) file
declares the **filters** and **analyzers** used to index and then search for albums.  
The **myEdgeNGram** filter and the **myPartialNameAnalyzer** analyzer are used, for example, by the **autosuggestion** of search results:

```json
 "analysis": {
          "filter": {
            "myEdgeNGram": {
              "side": "front",
              "max_gram": 10,
              "min_gram": 1,
              "type": "edgeNGram"
            }
          },
          "analyzer": {
            "myStandardAnalyzer": {
              "filter": [
                "standard",
                "lowercase",
                "asciifolding"
              ],
              "type": "custom",
              "tokenizer": "standard"
            },
            "myPartialNameAnalyzer": {
              "filter": [
                "standard",
                "lowercase",
                "asciifolding",
                "myEdgeNGram"
              ],
              "type": "custom",
              "tokenizer": "standard"
            },
```

The [`es-index-mappings.json`](https://github.com/arey/musicbrainz-elasticsearch/blob/master/src/main/resources/com/javaetmoi/elasticsearch/musicbrainz/batch/es-index-mappings.json) file
tells Elasticsearch how to index the various fields of the _EsDocument_ built from an _Album_.
How the search is going to be used is what guides the writing of the mapping file.
For example, the name of an album will be indexed in 2 ways with a property of type **multi\_field**:
one for full-text search and the other for autosuggestion.

```json
 {
  "_source": {
    "enabled": "true",
    "compress": "true"
  },
  "properties": {
    "id": {
      "type": "string",
      "analyzer": "myIdAnalyzer"
    },
    "name": {
      "type": "multi_field",
      "fields": {
        "name": {
          "type": "string",
          "analyzer": "myStandardAnalyzer"
        },
        "start": {
          "search_analyzer": "myStandardAnalyzer",
          "index_analyzer": "myPartialNameAnalyzer",
          "type": "string"
        }
      }
    },
    "year": {
      "type": "multi_field",
      "fields": {
        "year": {
          "type": "date",
          "format": "year"
        },
        "string": {
          "type": "string",
          "analyzer": "myBasicAnalyzer"
        }
      }
    },
    "rating": {
      "type": "object",
      "properties": {
        "score": {
          "type": "integer"
        },
        "count": {
          "type": "integer"
        }
      }
    },
    "tags": {
      "type": "string",
      "index_name": "tag"
    },
    "artist": {
      "type": "object",
      "properties": {
        "name": {
          "type": "multi_field",
          "fields": {
            "name": {
              "type": "string",
              "analyzer": "myStandardAnalyzer"
            },
            "start": {
              "search_analyzer": "myStandardAnalyzer",
              "index_analyzer": "myPartialNameAnalyzer",
              "type": "string"
            }
          }
        },
        "type_id": {
          "type": "integer"
        },
        "type_name": {
          "type": "string"
        },
        "begin_date_year": {
          "type": "date",
          "format": "year"
        },
        "country_name": {
          "type": "string",
          "analyzer": "myStandardAnalyzer"
        },
        "gender": {
          "type": "string",
          "analyzer": "myBasicAnalyzer"
        },
        "rating": {
          "type": "object",
          "properties": {
            "score": {
              "type": "integer"
            },
            "count": {
              "type": "integer"
            }
          }
        }
      }
    }
  }
}
```

## Unit tests

Before running the batch on the MusicBrainz database, the
[`TestMusicAlbumJob`](https://github.com/arey/musicbrainz-elasticsearch/blob/master/src/test/java/com/javaetmoi/elasticsearch/musicbrainz/batch/TestMusicAlbumJob.java) unit test allowed me to put the code to the test.
The schema structure of the MusicBrainz database is reproduced in an in-memory **[H2](http://www.h2database.com)** database.
It is populated with the **U2 discography**.
To do so, the open source library **[DbSetup](http://dbsetup.ninja-squad.com/)** was
[called upon once again](/en/2013/09/dbsetup-an-alternative-to-dbunit/ "DbSetup, an alternative to DbUnit").
An embedded Elasticsearch instance is started by the test. The batch is executed.
The test simply checks that the number of indexed documents matches the number of U2 albums.
In addition, executing a search query would have made it possible to validate the mapping.

## Running the batch

As its name suggests, the
[`IndexBatchMain`](https://github.com/arey/musicbrainz-elasticsearch/blob/master/src/main/java/com/javaetmoi/elasticsearch/musicbrainz/batch/IndexBatchMain.java) class
provides the `main` method used to run the batch from the command line. A few steps are enough:

1. Start an Elasticsearch server
1. Start the MusicBrainz database or the VM hosting it
1. git clone https://github.com/arey/musicbrainz-elasticsearch.git
1. Customize the es-musicbrainz-batch.properties file if needed
1. mvn install
1. mvn exec:java

A few minutes later, some **265,169 albums are indexed**.

## Demo

To make use of the newly created index, nothing beats a small HTML 5 interface.
To that end, [Lucian Precup](https://twitter.com/lucianprecup) allowed me to adapt a page he had developed for the workshop
[Construisons un moteur de recherche](http://agenda2013.scrumday.fr/event/149) (Let's build a search engine) held during the Scrum Day 2013.
Built with **AngularJS**, jQuery and Bootstrap, this page provides a full-text search box, offers autosuggestion and displays the search results
page by page. A few Angular filters and directives were added, for example to handle the ratings given by music lovers.
The screenshot below gives an idea of what it looks like:

[![Workshop demo screenshot](2013-11-search-gui-screenshot.png)](2013-11-search-gui-screenshot.png)  
Deployed on OVH, the Angular application is available at **[http://musicsearch.javaetmoi.com/](http://musicsearch.javaetmoi.com/)**

### Search queries

The search used for **autosuggestion** relies on a `query_string` that analyzes the album name, the artist name and the release date of the album.
For the names, it uses 2 fields: the one for exact search (e.g. artist.name) and the one for "starts with" search (e.g. artist.name.start).
**Highlighting** is enabled on all 3 criteria.  
The gist [7436834](https://gist.github.com/arey/7436834) provides the equivalent curl command:

```sh
curl -XPOST 'http://es.javaetmoi.com/musicalbum/album/_search?pretty' -d '
{
  "fields": [
    "artist.name",
    "id",
    "name",
    "year.string"
  ],
  "query": {
    "query_string": {
      "fields": [
        "name",
        "name.start",
        "year.string",
        "artist.name",
        "artist.name.start"
      ],
      "query": "U2",
      "use_dis_max": false,
      "auto_generate_phrase_queries": true,
      "default_operator": "OR"
    }
  },
  "highlight": {
    "number_of_fragments": 0,
    "pre_tags": [
      "<b>"
    ],
    "post_tags": [
      "</b>"
    ],
    "fields": {
      "artist.name": {},
      "name": {},
      "year.string": {}
    }
  }
}'
```

Here is an extract from the result returned by Elasticsearch:

```json
{
  "took" : 13,
  "timed_out" : false,
  "_shards" : { "total" : 1,  "successful" : 1,  "failed" : 0  },
  "hits" : {
    "total" : 22,
    "max_score" : 9.11103,
    "hits" : [ {
      "_index" : "musicalbum",
      "_type" : "album",
      "_id" : "c6b36664-7e60-3b3e-a24d-d096c67a11e9",
      "_score" : 9.11103,
      "fields" : {
        "id" : "c6b36664-7e60-3b3e-a24d-d096c67a11e9",
        "artist.name" : "U2",
        "name" : "War"
      },
      "highlight" : {
        "artist.name" : [ "U2" ]
      }
    }, …
```

The **full-text** search, on the other hand, uses the `fuzzy_like_this` query type, which allows an approximate search on the album name,
the artist name and the release date of the album.
Three **facets** of different types are used to display the distribution of the number of results by artist type (`terms facet`),
by rating (`histogram facet`) and by decade (`range facet`).  
The gist [7436893](https://gist.github.com/arey/7436893) shows the equivalent curl command:

```sh
curl -XPOST 'http://es.javaetmoi.com/musicalbum/album/_search?pretty' -d '
{
  "from": 0,
  "size": 10,
  "query": {
    "bool": {
      "must": [
        {
          "fuzzy_like_this": {
            "fields": [
              "name",
              "artist.name",
              "year.string"
            ],
            "like_text": "U2 war",
            "min_similarity": 0.7,
            "prefix_length": 1
          }
        }
      ]
    }
  },
  "facets": {
    "artist_type": {
      "terms": {
        "field": "artist.type_id"
      }
    },
    "album_rating": {
      "histogram": {
        "key_field": "rating.score",
        "interval": 20
      }
    },
    "album_year": {
      "range": {
        "field": "year",
        "ranges": [
          { "to": 1970},
          {  "from": 1970, "to": 1980},
          {  "from": 1980, "to": 1990},
          {  "from": 1990, "to": 2000},
          {  "from": 2000, "to": 2010},
          {  "from": 2010 }
        ]
      }
    }
  }
}'
```

Here is an extract from the result returned by Elasticsearch:

```json
{
  "took" : 57,
  "timed_out" : false,
  "_shards" : { "total" : 1, "successful" : 1, "failed" : 0 },
  "hits" : {
    "total" : 539,
    "max_score" : 5.985128,
    "hits" : [ {
      "_index" : "musicalbum",
      "_type" : "album",
      "_id" : "c6b36664-7e60-3b3e-a24d-d096c67a11e9",
      "_score" : 5.985128, "_source" : {"id":"c6b36664-7e60-3b3e-a24d-d096c67a11e9","name":"War","year":1983,"tags":["rock","album rock","alternative pop/rock","classic pop and rock","pop/rock"],"rating":{"score":79,"count":9},"artist":{"name":"U2","id":"a3cb23fc-acd3-4ce0-8f36-1e5aa6a18432","type_id":2,"type_name":"Group","begin_date_year":"1976","country_name":"Ireland","rating":{"score":87,"count":21}}}
    }, ... ]
  },
  "facets" : {
    "artist_type" : {
      "_type" : "terms",
      "missing" : 6, "total" : 533, "other" : 0,
      "terms" : [ {
        "term" : 2,
        "count" : 407
      }, {
        "term" : 1,
        "count" : 120
      }, {
        "term" : 3,
        "count" : 6
      } ]
    },... ]
    }
  }
}
```

### In the Cloud with OpenShift

While looking for a hosting provider where I could install my index online, I came across the post
[Searching with ElasticSearch on OpenShift](https://www.openshift.com/blogs/searching-with-elasticsearch-on-openshift)
by Marek Jelen, **OpenShift** evangelist.
It was an opportunity to discover **Red Hat's Cloud** offering, and without getting my credit card out.
Indeed, OpenShift offers 3 gears limited to 512 MB of RAM and 1 GB of disk space. With a 160 MB index, that was more than enough.  
[![Elasticsearch and Nginx on OpenShift](2013-11-musicbrainz-openshift.png)](2013-11-musicbrainz-openshift.png)

The explanations in the post are clear. Starting from the **_Do-It-Yourself 0.1_** cartridge, which contains a plain Linux distribution,
Elasticsearch is installed in the usual way.
Predefined system variables must be used to specify the IP address (OPENSHIFT\_DIY\_IP), the HTTP port (OPENSHIFT\_DIY\_PORT)
and the installation directory (OPENSHIFT\_DATA\_DIR).  
If you wish, you can install the [eshead](http://mobz.github.io/elasticsearch-head/)
and [bigdesk](https://github.com/lukas-vlcek/bigdesk/) plugins.

To solve the _BindException\[Address already in use\]_ exception when Elasticsearch starts, I followed the recommendations posted in a comment by ewindsor.

Once Elasticsearch is started, only the HTTP port is accessible from the Internet. This is the port used by the search UI.
The port used by the Elasticsearch TCP client, on the other hand, is not accessible.
The indexing batch, which runs locally, therefore cannot feed the Elasticsearch cluster directly.
For the sake of simplicity, I just uploaded my local index (data\\musicbrainz directory) to the OpenShift server over SFTP.  
One Elasticsearch restart later, the index is visible in Eshead:

![musicbrainz index seen in Eshead](2013-11-musicbrainz-eshead.png)

The [Jetty plugin](https://github.com/sonian/elasticsearch-jetty) for Elasticsearch
and the [Nginx cartridge](http://cartreflect-claytondev.rhcloud.com/reflect?github=gsterjov/openshift-nginx-cart#nginx) for OpenShift
make it possible to **secure** access to the Elasticsearch server, by allowing a reverse proxy with HTTP basic authentication to be configured.

Finally, OpenShift lets you associate a **domain name** with a gear. The domain name es.javaetmoi.com thus points to the Nginx server.

The Angular application [http://musicsearch.javaetmoi.com/](http://musicsearch.javaetmoi.com/) calls the Elasticsearch REST API
exposed at the URL http://es.javaetmoi.com/musicalbum/album/_search

### Conclusion

This post has allowed us to cover, from end to end, **putting online an application based on Elasticsearch**:
from indexing the data with a batch to [browsing it in your web browser](http://musicsearch.javaetmoi.com/).  
In less than an hour, the Elasticsearch index was online on OpenShift, Red Hat's PaaS / IaaS.
The availability of an OpenShift cartridge for Elasticsearch would speed up its deployment.
Note that my Elasticsearch cluster is made up of a single node.
I did not check whether it was possible to install an Elasticsearch cluster on several servers.

As you will have noticed, the musicalbum index created by the batch is frozen.
To go further, it would have been interesting to automate its **regular update**.
The MusicBrainz database is able to [synchronize itself](http://musicbrainz.org/doc/Live_Data_Feed) every hour with the main database.
It would therefore be possible to rebuild the index periodically by using, for example, an alias mechanism so as not to interrupt the search service.
The replicated database and the batch could have been installed on a 3rd OpenShift gear.
The communication between the batch and the Elasticsearch server would then remain to be sorted out.
Red Hat must have provided a way to open a port between 2 gears.
Failing that, a Java client using the REST indexing API would make it possible to work around the blocking of the port
used for Elasticsearch's TCP communication.
