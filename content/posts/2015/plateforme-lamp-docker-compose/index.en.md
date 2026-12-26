---
author: Antoine Rey
categories:
  - experience-report
date: "2015-07-15T05:31:19+00:00"
toc: true
thumbnail: docker-logo.jpg
usePageBundles: true
summary: |-
  To prepare for the technical migration of a website, I needed to rebuild an environment identical to production.

  Hosted on a Linux server, this site is powered by Apache 2.2, PHP 5.6 and MySQL 5.5.
  It was the perfect opportunity to discover **Docker**.
  The first step is to break this LAMP stack down into Docker **containers**, each with its own responsibility.
  Here are the 3 containers I identified:

  1. **site**: Apache and PHP container on which the site's PHP pages are deployed
  2. **database**: MySQL container hosting the database used by the PHP pages
  3. **phpmyadmin**: container dedicated to the phpMyAdmin database administration tool

  To orchestrate container startup, manage their configuration and define their interactions,
  using [**Docker Compose**](https://docs.docker.com/compose/) seemed the obvious choice.

  In this post, you will find the corresponding docker-compose file, a Dockerfile customizing the official php:5.6-apache image,
  and the command lines that start the containers on MacOSX and populate the database from an SQL script.
tags:
  - apache
  - docker
  - lamp
  - mysql
  - php
title: LAMP stack with Docker Compose
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/07/lamp-stack-with-docker-compose/

---
[![docker-logo:right](docker-logo.jpg)](docker-logo.jpg)
To prepare for the technical migration of a website, I needed to rebuild an environment identical to production.

Hosted on a Linux server, this site is powered by Apache 2.2, PHP 5.6 and MySQL 5.5.
It was the perfect opportunity to discover **Docker**.
The first step is to break this LAMP stack down into Docker **containers**, each with its own responsibility.
Here are the 3 containers I identified:

1. **site**: Apache and PHP container on which the site's PHP pages are deployed
1. **database**: MySQL container hosting the database used by the PHP pages
1. **phpmyadmin**: container dedicated to the phpMyAdmin database administration tool

To orchestrate container startup, manage their configuration and define their interactions,
using [**Docker Compose**](https://docs.docker.com/compose/) seemed the obvious choice.

In this post, you will find the corresponding docker-compose file, a Dockerfile customizing the official php:5.6-apache image,
and the command lines that start the containers on MacOSX and populate the database from an SQL script.

## Docker Compose configuration

The docker-compose.yml file describes in YAML the 3 containers presented in the introduction:

```yaml
site:
  build: site
  ports :
   - "80:80"
  volumes:
   - /Users/arey/dev/mysite/www:/var/www/html/
  links:
   - database
phpmyadmin:
   image: corbinu/docker-phpmyadmin
   ports :
    - "8080:80"
   environment:
    - MYSQL_USERNAME=root
    - MYSQL_PASSWORD=password
   links:
    - database:mysql
database:
  image: mysql:5.5
  ports:
   - "3306:3306"
  environment:
     - MYSQL_ROOT_PASSWORD=password
     - MYSQL_DATABASE=mysite
     - MYSQL_USER=mysite
     - MYSQL_PASSWORD=password
```

Some explanations:

- The **site** container is created from a Dockerfile that we will look at later.
  Apache's port 80 is exposed to the host on port 80.
  The _/Users/arey/dev/mysite/www_ directory containing the PHP pages is mounted in the _/var/www/html/_ directory,
  which is Apache's home directory.
  Finally, this container depends on the database container.
- The **database** container uses the official [**mysql:5.5**](https://registry.hub.docker.com/_/mysql/) image.
  MySQL's default port 3306 is exposed to the other containers and to the host.
  The **mysite** database is created when the container starts.
  The credentials of the administrator and of one user are configured.

- The **phpmyadmin** container uses the
  [**corbinu/docker-phpmyadmin**](https://registry.hub.docker.com/u/corbinu/docker-phpmyadmin/dockerfile/) image.
  It connects to the database container using the credentials defined in the **database** container.
  The phpMyAdmin UI is accessible from a browser on port 8080.

## Dockerfile

Created in the **`site` subdirectory**, the following Dockerfile builds a custom Docker image from the official **php:5.6-apache** image:

```dockerfile
FROM php:5.6-apache

# Install PDO MySQL driver
# See https://github.com/docker-library/php/issues/62
RUN docker-php-ext-install pdo pdo_mysql mysql
RUN docker-php-ext-install pdo mysqli

# Workaround for write permission on write to MacOS X volumes
# See https://github.com/boot2docker/boot2docker/pull/534
RUN usermod -u 1000 www-data

# Enable Apache mod_rewrite
RUN a2enmod rewrite
```

The comments are self-explanatory.
Note that this image ships with Apache 2.4 and not 2.2: the [access rules](https://httpd.apache.org/docs/upgrading.html)
in the `.htaccess` files have to be adapted (`Require all granted` instead of `Order` / `Allow`).
As for the `mysql` extension, [deprecated since PHP 5.5](https://www.php.net/manual/en/book.mysql.php),
it is only installed for existing code: prefer `mysqli` or `pdo_mysql`.
If needed, the RUN a2enmod command lets you enable other Apache modules.

## Starting the containers

On MacOSX, using Docker requires the [Boot2Docker](http://boot2docker.io/) VM.
Installing [VirtualBox](https://www.virtualbox.org/) is a prerequisite for using boot2docker.

The [Homebrew](http://brew.sh/) package manager lets you install Docker, boot2docker and Docker Compose in a few lines:

```sh
brew install boot2docker
brew install docker
brew install docker-compose
```

The **boot2docker init** command downloads and installs the `boot2docker-vm` VM.
And the commands below start the VM and get its IP address.

```sh
boot2docker start
$(boot2docker shellinit 2> /dev/null)
boot2docker ip
```

Downloading the images, building the _site_ image and starting the 3 containers takes only 2 command lines:

```sh
docker-compose build
docker-compose up
```

Once started, phpMyAdmin is accessible from your host at
[http://192.168.59.104:8080/index.php](http://192.168.59.104:8080/index.php) (use the IP address obtained earlier)

## Loading the database

The website cannot work with an **empty database**.
The last step is therefore to **load the MySQL database from an export of the production database**.
One solution is to use phpMyAdmin.
Another is to install a MySQL client.
A third is to use a Docker container equipped with a MySQL client:

```sh
docker run -v /Users/arey/dev/mysite/sql:/sql --link mysite_database_1:mysql -it arey/mysql-client -h mysql -ppassword -D mysite -e "source /sql/export.sql"
```

Some explanations:

- The _/Users/arey/dev/mysite/sql_ directory contains the _export.sql_ script
- `mysite_database_1` is the name assigned to the Docker container by docker-compose
- The [arey/mysql-client](https://registry.hub.docker.com/u/arey/mysql-client/) image is published on Docker Hub.
  I created it specifically for this kind of need. Its [source code](https://github.com/arey/mysql-client) is on GitHub.

## Conclusion

With 2 text files and about ten command lines, you will have an operational LAMP stack.
This proves very handy for testing upgrades of the database, the CMS or even PHP.
It can also be used during the development phase.

Once my migration project was finished, I archived these 2 files in a private git repo on BitBucket,
then deleted the downloaded images, freeing up that much space on my SSD.

References:

- [Conteneurisation d'un LAMP avec Docker](http://blog.lecacheur.com/2015/04/22/conteneurisation-dun-lamp-avec-docker/)
  (Containerizing a LAMP stack with Docker)
- [Official Docker Compose documentation](https://docs.docker.com/compose/)
