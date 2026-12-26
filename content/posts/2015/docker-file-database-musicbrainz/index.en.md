---
author: Antoine Rey
categories:
  - experience-report
date: "2015-11-02T06:12:35+00:00"
toc: true
thumbnail: docker-logo.jpg
usePageBundles: true
summary: |-
  When you are working on your own on a demo based on a new technology, you often need test data. Either you build it by hand,
  or you fetch some from the Internet. The [Open Data](https://en.wikipedia.org/wiki/Open_data) movement and the APIs provided by
  the big names of the Web make it possible to retrieve data in real time. At conferences, many live demos use the Twitter or GitHub APIs.
  This data is generally formatted in JSON. A network connection is then required.

  For a series of articles on Elasticsearch and AngularJS, I needed to index data **offline**.
  Looking for a **source of music data**, I opted for [**MusicBrainz**](https://musicbrainz.org/) which, like IMDb for movies,
  is an open platform that collects metadata about artists, their albums and their songs, then makes it available to the public.
  This platform consists of a relational database and a web interface for searching, browsing the data and helping to enrich the database.
  [Last.fm](http://blog.last.fm/2011/11/24/the-brainz-are-back-in-town),
  [The Guardian](http://www.theguardian.com/open-platform/blog/linked-data-open-platform)
  and even the [BBC](http://www.bbc.co.uk/music/brainz/) interface with MusicBrainz.

  In the article [Elasticize the MusicBrainz database on OpenShift](http://javaetmoi.com/en/2013/11/elasticize-the-musicbrainz-database-on-openshift/),
  I suggested 2 methods for installing the database: getting a VM or a dump of the PostgreSQL database.
  In both cases, the installation procedure required human intervention.
  This post offers you a 3rd one: automating the installation of the database with [**Docker**](https://www.docker.com/).
  After **a few command lines** and a little **patience** while the PostgreSQL dump is being imported,
  you will be able to connect locally to the music database, filled with up-to-date data.
tags:
  - docker
  - postgresql
title: Dockerfile for the MusicBrainz database
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/11/dockerfile-for-the-musicbrainz-database/

---
![docker-logo:right](docker-logo.jpg)When you are working on your own on a demo based on a new technology, you often need test data.
Either you build it by hand, or you fetch some from the Internet. The [Open Data](https://en.wikipedia.org/wiki/Open_data) movement
and the APIs provided by the big names of the Web make it possible to retrieve data in real time.
At conferences, many live demos use the Twitter or GitHub APIs. This data is generally formatted in JSON.
A network connection is then required.

For a series of articles on Elasticsearch and AngularJS, I needed to index data **offline**.
Looking for a **source of music data**, I opted for [**MusicBrainz**](https://musicbrainz.org/) which, like IMDb for movies,
is an open platform that collects metadata about artists, their albums and their songs, then makes it available to the public.
This platform consists of a relational database and a web interface for searching, browsing the data and helping to enrich the database.
[Last.fm](http://blog.last.fm/2011/11/24/the-brainz-are-back-in-town),
[The Guardian](http://www.theguardian.com/open-platform/blog/linked-data-open-platform)
and even the [BBC](http://www.bbc.co.uk/music/brainz/) interface with MusicBrainz.

![musicbrainz-logo:left](musicbrainz-logo.svg)
In the article [Elasticize the MusicBrainz database on OpenShift](/en/2013/11/elasticize-the-musicbrainz-database-on-openshift/),
I suggested 2 methods for installing the database: getting a VM or a dump of the PostgreSQL database.
In both cases, the installation procedure required human intervention.
This post offers you a 3rd one: automating the installation of the database with [**Docker**](https://www.docker.com/).
After **a few command lines** and a little **patience** while the PostgreSQL dump is being imported,
you will be able to connect locally to the music database, filled with up-to-date data.

## The arey/musicbrainz-database image

Based on the [official postgres image](https://hub.docker.com/_/postgres/),
the [**arey/musicbrainz-database Docker image**](https://hub.docker.com/r/arey/musicbrainz-database) installs the PostgreSQL 9.4 database
along with all the libraries the MusicBrainz database needs to run (e.g. postgresql-server-dev-9.4, postgresql-musicbrainz-unaccent).

This image comes with the [create-database.sh](https://github.com/arey/musicbrainz-database/blob/master/create-database.sh) shell script,
used to create the data structure and import the dump of the MusicBrainz database. It breaks down into the following steps:

1. Creates the `musicbrainz` schema
1. Creates the tables from the DDL scripts available on the MusicBrainz GitHub
1. Downloads the database dump
1. Imports the dump after downloading it from ftp.musicbrainz.org
1. Adds the indexes and primary keys

The [source code of the arey/musicbrainz-database image is available on GitHub](https://github.com/arey/musicbrainz-database).

## Command lines

Two command lines are all it takes to get a populated database that can be accessed from any SQL client:

```sh
docker run -t -d -p 5432:5432 --name musicbrainz-database -e POSTGRES_USER=musicbrainz -e POSTGRES_PASSWORD=musicbrainz arey/musicbrainz-database

docker run -it --link musicbrainz-database:postgresql -e POSTGRES_USER=musicbrainz -e POSTGRES_PASSWORD=musicbrainz --rm arey/musicbrainz-database /create-database.sh
```

To test the database installation, run the following SQL query, which counts the number of artists listed:

```sh
docker run -it --link musicbrainz-database:postgresql --rm arey/musicbrainz-database sh -c 'exec psql -h postgresql -d musicbrainz -U musicbrainz -a -c "SELECT COUNT(*) FROM artist"'
```

When the `psql` client asks for a password, enter 'musicbrainz'. You will get the following output:

```default
Password for user musicbrainz:
SELECT COUNT(*) FROM artist
 count
--------
 995899
(1 row)
```

From a Java application, the JDBC connection string to use is the following: jdbc:postgresql://localhost:5432/musicbrainz
The login and password are identical: musicbrainz / musicbrainz
Windows or Mac OS X users running boot2docker need to replace `localhost` with the IP address given by the `boot2docker ip` command.

## Under the hood

Before building my own Docker image, I studied the existing Docker images, such as
[rickatnight11/docker\_musicbrainz](https://github.com/rickatnight11/docker_musicbrainz)
and [jsturgis/musicbrainz-docker](https://github.com/jsturgis/musicbrainz-docker).
They install a complete MusicBrainz server, front end included. I wanted a lighter image focused on the PostgreSQL database.
That said, I would be lying if I claimed I hadn't drawn inspiration from them.
Below you will find the Dockerfile and the database creation script.

**Dockerfile**

```dockerfile
FROM postgres:9.4

RUN apt-get update

RUN DEBIAN_FRONTEND=noninteractive apt-get -y -q install git-core build-essential libxml2-dev libpq-dev libexpat1-dev libdb-dev libicu-dev postgresql-server-dev-9.4 wget

RUN git clone https://github.com/metabrainz/postgresql-musicbrainz-unaccent.git && git clone https://github.com/metabrainz/postgresql-musicbrainz-collate.git

RUN cd postgresql-musicbrainz-unaccent && make && make install && cd ../postgresql-musicbrainz-collate && make && make install && cd ../

RUN echo "listen_addresses='*'" >> /var/lib/postgresql/data/postgresql.conf

ADD create-database.sh /create-database.sh
```

 **create-database.sh shell script**

```sh
#!/bin/bash

cd /tmp

echo "Creating Musicbrainz database structure"

echo "postgresql:5432:musicbrainz:$POSTGRES_USER:$POSTGRES_PASSWORD"  > ~/.pgpass
chmod 0600 ~/.pgpass

psql -h postgresql -d musicbrainz -U $POSTGRES_USER -a -c "CREATE SCHEMA musicbrainz"

wget https://raw.githubusercontent.com/metabrainz/musicbrainz-server/master/admin/sql/Extensions.sql
psql -h postgresql -d musicbrainz -U $POSTGRES_USER -a -f Extensions.sql
rm Extensions.sql

wget https://raw.githubusercontent.com/metabrainz/musicbrainz-server/master/admin/sql/CreateTables.sql
psql -h postgresql -d musicbrainz -U $POSTGRES_USER -a -f CreateTables.sql
rm CreateTables.sql

echo "Downloading last Musicbrainz dump"
wget -nd -nH -P /tmp http://ftp.musicbrainz.org/pub/musicbrainz/data/fullexport/LATEST
LATEST="$(cat /tmp/LATEST)"
wget -nd -nH -P /tmp http://ftp.musicbrainz.org/pub/musicbrainz/data/fullexport/$LATEST/mbdump-derived.tar.bz2
wget -nd -nH -P /tmp http://ftp.musicbrainz.org/pub/musicbrainz/data/fullexport/$LATEST/mbdump.tar.bz2

echo "Uncompressing Musicbrainz dump"
tar xjf /tmp/mbdump-derived.tar.bz2
rm mbdump-derived.tar.bz2
tar xjf /tmp/mbdump.tar.bz2
rm mbdump.tar.bz2

for f in mbdump/*
do
 tablename="${f:7}"
 echo "Importing $tablename table"
 echo "psql -h postgresql -d musicbrainz -U $POSTGRES_USER -a -c COPY $tablename FROM '/tmp/$f'"
 chmod a+rX /tmp/$f
 psql -h postgresql -d musicbrainz -U $POSTGRES_USER -a -c "\COPY $tablename FROM '/tmp/$f'"
done

rm -rf mbdump

echo "Creating Indexes and Primary Keys"

wget https://raw.githubusercontent.com/metabrainz/musicbrainz-server/master/admin/sql/CreatePrimaryKeys.sql
psql -h postgresql -d musicbrainz -U $POSTGRES_USER -a -f CreatePrimaryKeys.sql
rm CreatePrimaryKeys.sql

wget https://raw.githubusercontent.com/metabrainz/musicbrainz-server/master/admin/sql/CreateIndexes.sql
psql -h postgresql -d musicbrainz -U $POSTGRES_USER -a -f CreateIndexes.sql
rm CreateIndexes.sql
```

## Conclusion

The shell script that creates the database took me more effort than the Dockerfile.
Independent of any external script apart from the MusicBrainz SQL scripts, it should remain stable over time.
The image, on the other hand, will have to evolve over time, for example when upgrading PostgreSQL.

The [arey/musicbrainz-database](https://hub.docker.com/r/arey/musicbrainz-database) image can be used with **docker-compose.**
This is now the case in the [musicbrainz-elasticsearch](https://github.com/arey/musicbrainz-elasticsearch/tree/master/docker) project,
which uses it to start the MusicBrainz database and an Elasticsearch cluster.
