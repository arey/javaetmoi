---
author: Antoine Rey
categories:
  - maven
date: "2016-11-08T16:22:45+00:00"
toc: true
thumbnail: docker-logo.png
featureImageAlt: "docker-logo"
usePageBundles: true
summary: |-
  In the past, I published 2 Docker images on the **Docker Hub** registry, Docker's equivalent of the Maven Central Repository:
  a [MySQL client](https://hub.docker.com/r/arey/mysql-client/)
  and [a MusicBrainz PostgreSQL database](https://hub.docker.com/r/arey/musicbrainz-database/).
  These images were built and then published automatically from a GitHub repository containing a Dockerfile and, optionally, a Shell script.

  More recently, I wanted to provide a **Docker image of the**
  [**Spring Petclinic application based on Angular 1 and Spring Boot.**](https://github.com/spring-petclinic/spring-petclinic-angular1)
  This post explains:

  1. How the Docker image was built
  2. And how to use it to try out Petclinic

tags:
  - docker
  - maven
  - spring-boot
title: Docker image for Spring Boot Petclinic
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2016/11/docker-image-for-spring-boot-petclinic/

---
![docker-logo:right](docker-logo.png)In the past, I published 2 Docker images on the **Docker Hub** registry,
Docker's equivalent of the Maven Central Repository: a [MySQL client](https://hub.docker.com/r/arey/mysql-client/)
and [a MusicBrainz PostgreSQL database](https://hub.docker.com/r/arey/musicbrainz-database/).
These images were built and then published automatically from a GitHub repository containing a Dockerfile and, optionally, a Shell script.

More recently, I wanted to provide a **Docker image of the**
[**Spring Petclinic application based on Angular 1 and Spring Boot.**](https://github.com/spring-petclinic/spring-petclinic-angular1)
This post explains:

1. How the Docker image was built
2. And how to use it to try out Petclinic

## Automating the build

To use the **automated build mechanism** offered by Docker Hub, a 1st solution would have been to download the Petclinic JAR
from a public Maven repo. However, it is not available there (yet?).
A 2nd solution would have been to have Docker build the JAR. The image would have required Git and Maven.
To keep the image at a reasonable size, the local Maven repo and the Git repo would have had to be deleted after building the JAR.
This was not the most optimal solution.

The solution I finally chose is not based on the mechanism offered by Docker Hub but on the
[**docker-maven-plugin**](https://github.com/spotify/docker-maven-plugin), a **Maven plugin** developed by the **Spotify** team.

![Screenshot of the Spring Petclinic AngularJS application](screenshot-spring-petclinic-angularjs.png)

## Configuring the docker-maven-plugin

Available on the `spring.io` platform, the [Starting Guide Spring Boot With Docker](https://spring.io/guides/gs/spring-boot-docker/)
explains step by step how to create a Docker image of a Spring Boot application.

For Petclinic, the configuration of the `docker-maven-plugin` was adapted to make it easier to publish the image on Docker Hub.
Here is an excerpt from the [pom.xml](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/f715431541c88bc548798bce0bbb5b677d68483c/springboot-petclinic-server/pom.xml)
of the `springboot-petclinic-server` module:

```xhtml
<plugin>
    <groupId>com.spotify</groupId>
    <artifactId>docker-maven-plugin</artifactId>
    <version>0.4.13</version>
    <configuration>
        <imageName>${docker.image.prefix}/springboot-petclinic</imageName>
        <dockerDirectory>src/main/docker</dockerDirectory>
        <resources>
            <resource>
                <targetPath>/</targetPath>
                <directory>${project.build.directory}</directory>
                <include>${project.build.finalName}.jar</include>
            </resource>
        </resources>
        <forceTags>true</forceTags>
        <imageTags>
            <imageTag>${project.version}</imageTag>
            <imageTag>latest</imageTag>
        </imageTags>
        <useConfigFile>true</useConfigFile>
    </configuration>
</plugin>
```

The plugin is configured to use the **Maven version** to **tag** the Docker image.

The `useConfigFile` element tells the plugin to look up the Docker registry authentication settings in the Docker configuration file.
On my Mac, this `config.json` configuration file is located in the `~/.docker` directory:

```js
{
        "auths": {
                "https://index.docker.io/v1/": {
                        "auth": "xxxxxxxxxx=="
                }
        }
}
```

Finally, the `docker.image.prefix` property points to my personal Docker Hub account:

```xhtml
<properties>
    <docker.image.prefix>arey</docker.image.prefix>
</properties>
```

## Dockerfile

For simple images, the **docker-maven-plugin lets you do without a Dockerfile altogether**:
the base image, the image name and the entry point are configured directly in the `pom.xml`.
It is then up to the plugin to generate the Dockerfile.

For Petclinic, I preferred to use a Dockerfile. A few specific, optional directives were added.
Moreover, a `Dockerfile` has the advantage of being usable outside Maven.
The `dockerDirectory` property references the directory containing the `Dockerfile`.

To be operational, the SpringBoot Petclinic Docker image requires:

1. a **Linux image**,
1. a Java 7 or 8 **JVM**
1. and the **Spring Petclinic** **JAR**.

The [Docker image based on OpenJDK](https://hub.docker.com/_/openjdk/) covers the first 2 needs.
The version based on the [Alpine Linux](https://alpinelinux.org/) project makes it possible to use a very small base image (about 5 MB).

In the end, here is the SpringBoot Petclinic
[Dockerfile](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/f715431541c88bc548798bce0bbb5b677d68483c/springboot-petclinic-server/src/main/docker/Dockerfile):

```sh
FROM openjdk:alpine
MAINTAINER Antoine Rey <antoine.rey@free.fr>
# Spring Boot application creates working directories for Tomcat by default
VOLUME /tmp
ADD petclinic.jar petclinic.jar
RUN sh -c 'touch /petclinic.jar'
# To reduce Tomcat startup time we added a system property pointing to "/dev/urandom" as a source of entropy.
ENTRYPOINT ["java","-Djava.security.egd=file:/dev/./urandom","-jar","/petclinic.jar"]
```

The use of the `/tmp` directory, `touch` and `urandom` is a rather advanced topic, detailed in the
[Starting Guide Spring Boot With Docker](https://spring.io/guides/gs/spring-boot-docker/). Please refer to it.

## Building the Docker image

Building the Docker image takes **a single Maven command**:

```sh
mvn docker:build
```

You need to **start Docker** beforehand. Otherwise, you will get an error message similar to this one:

```sh
[INFO] Building image arey/springboot-petclinic
nov. 04, 2016 8:47:21 AM org.apache.http.impl.execchain.RetryExec execute
INFOS: I/O exception (java.io.IOException) caught when processing request to {}->unix://localhost:80: No such file or directory
…
[ERROR] Failed to execute goal com.spotify:docker-maven-plugin:0.4.13:build (default-cli) on project springboot-petclinic-server: Exception caught: java.util.concurrent.ExecutionException: com.spotify.docker.client.shaded.javax.ws.rs.ProcessingException: java.io.IOException: No such file or directory
```

Technically, the Maven plugin talks to Docker through a [Java Docker client](https://github.com/spotify/docker-client),
also developed by Spotify. They communicate using REST / JSON.

Once the `mvn docker:build` command has been executed, the image build steps appear in the Maven logs:

```sh
[INFO] --- docker-maven-plugin:0.4.13:build (default-cli) @ springboot-petclinic-server ---
[INFO] Copying /Users/arey/dev/github/spring-petclinic/springboot-petclinic-server/target/petclinic.jar -> /Users/arey/dev/github/spring-petclinic/springboot-petclinic-server/target/docker/petclinic.jar
[INFO] Copying src/main/docker/Dockerfile -> /Users/arey/dev/github/spring-petclinic/springboot-petclinic-server/target/docker/Dockerfile
[INFO] Building image arey/springboot-petclinic
Step 1 : FROM openjdk:alpine
 ---> f1da3c7976d0
Step 2 : MAINTAINER Antoine Rey <antoine.rey@free.fr>
 ---> Using cache
 ---> 321262ba62a5
Step 3 : VOLUME /tmp
 ---> Using cache
 ---> 7de28ccfef3f
Step 4 : ADD petclinic.jar petclinic.jar
 ---> 2af817fea936
Removing intermediate container 939a70038030
Step 5 : RUN sh -c 'touch /petclinic.jar'
 ---> Running in e90cff88f24c
 ---> e95aaed6515b
Removing intermediate container e90cff88f24c
Step 6 : ENTRYPOINT java -Djava.security.egd=file:/dev/./urandom -jar /petclinic.jar
 ---> Running in 7d03e1941841
 ---> 3b9b33ffb62b
Removing intermediate container 7d03e1941841
Successfully built 3b9b33ffb62b
[INFO] Built arey/springboot-petclinic
[INFO] Tagging arey/springboot-petclinic with 1.4.1
[INFO] Tagging arey/springboot-petclinic with latest
```

The **arey/springboot-petclinic Docker image** is built and available locally.

To try creating the Spring Boot Petclinic Docker image yourself, run the following commands:

```sh
git clone https://github.com/spring-petclinic/spring-petclinic-angular1
cd spring-petclinic-angular1
mvn clean install
cd spring-petclinic-server
mvn docker:build
```

## Publishing the Docker image

Publishing the Docker image built with Maven to the public Docker Hub registry is child's play.
After setting the `docker.image.prefix` property in the `pom.xml` and the `~/.docker/config.json` configuration file,
run the following Maven command line:

```sh
mvn docker:build -DpushImageTag
```

## Starting Spring Boot Petclinic

**Starting the** **arey/springboot-petclinic** **Docker image**, whether available on Docker Hub or built locally, is done from the command line:

```sh
docker run -e "SPRING_PROFILES_ACTIVE=prod" -p 8080:8080 -t --name springboot-petclinic arey/springboot-petclinic
```

The web application is then available at the URL http://DOCKER\_HOST:8080/

The prod Spring profile enables caching and versioning of static resources (see
[`application-prod.properties`](https://github.com/spring-petclinic/spring-petclinic-angular1/blob/f715431541c88bc548798bce0bbb5b677d68483c/springboot-petclinic-server/src/main/resources/application-prod.properties)).

To stop the container, use the command:

```sh
docker stop springboot-petclinic
```

## Conclusion

Packaging a Spring Boot application as a Docker image can be fully automated with Maven (but also with Gradle).
Then publish this image on Docker Hub, and any Internet user will be able to try out your application
without having to install a single tool (apart from Docker).

As for Petclinic, the next step could be to deploy this image on a public Cloud. To be continued...

Resources:

1. [Docker container for the Spring Boot Petclinic application](https://hub.docker.com/r/arey/springboot-petclinic/)
1. [Starting Guide Spring Boot With Docker](https://spring.io/guides/gs/spring-boot-docker/)
1. [Official Docker image for Java based on OpenJDK](https://hub.docker.com/_/openjdk/)
1. [docker-maven-plugin documentation](https://github.com/spotify/docker-maven-plugin)
1. [Angular JS version](https://github.com/spring-petclinic/spring-petclinic-angularjs)
   [of the SpringBoot Petclinic application](https://github.com/spring-petclinic/spring-petclinic-angular1)
1. [Java client for Docker](https://github.com/spotify/docker-client)
