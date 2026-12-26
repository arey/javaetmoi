---
author: Antoine Rey
categories:
  - maven
date: "2014-09-08T04:30:59+00:00"
toc: true
thumbnail: /logo/logo-maven.svg
usePageBundles: true
summary: |-
  When you open source a project, however modest it may be, what could be more natural than wanting to make it easier to use
  for the community of interested developers?
  In the Java world, the best-known repository of Open Source binaries is the **Central Repository**,
  also known as [**Maven Central**](http://central.sonatype.org/).
  Indeed, when building a Java project, [Apache Maven](http://maven.apache.org/) tries by default to locate its dependencies in Maven Central.
  Other build tools such as Gradle and Ant/Ivy also refer to it.
  Managed by Sonatype and based on Nexus, **Maven Central is writable by Open Source developers upon request**.
  As I recently published artifacts to this repo, this post presents the various steps that got me there.

  ![2014-09-publier-sur-maven-central-javaetmoi-search](/2014/09/publier-deployer-releaser-artefact-sur-maven-central/2014-09-publier-sur-maven-central-javaetmoi-search.png)
tags:
  - maven
title: Publish your artifacts to Maven Central
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2014/09/publish-your-artifacts-to-maven-central/

---
![Apache Maven logo:right](/logo/logo-maven.svg)
When you open source a project, however modest it may be, what could be more natural than wanting to make it easier to use
for the community of interested developers?
In the Java world, the best-known repository of Open Source binaries is the **Central Repository**,
also known as [**Maven Central**](http://central.sonatype.org/).
Indeed, when building a Java project, [Apache Maven](http://maven.apache.org/) tries by default to locate its dependencies in Maven Central.
Other build tools such as Gradle and Ant/Ivy also refer to it.
Managed by Sonatype and based on Nexus, **Maven Central is writable by Open Source developers upon request**.
As I recently published artifacts to this repo, this post presents the various steps that got me there.

[![2014-09-publier-sur-maven-central-javaetmoi-search](2014-09-publier-sur-maven-central-javaetmoi-search.png)](2014-09-publier-sur-maven-central-javaetmoi-search.png)

## The limits of a personal repository

2 years ago, [I explained how to set up your own Java software factory in the Cloud using GitHub and Cloudbees](/en/2012/12/my-little-software-factory-with-github-and-cloudbees/).
As a Maven repository, I used the Webdav kindly provided free of charge by Cloudbees.
The main drawback of this hosting is that the artifacts published to this repository are not natively accessible by Maven.
It is indeed necessary to configure the `repositories` tag of the `pom.xml` that needs these artifacts.
In companies, when maven builds systematically go through a maven proxy, things get complicated for the developer. Several choices are available:

1. Reference the Cloudbees repository in their company's maven proxy
1. Deploy the maven artifacts to their company's maven repository
1. Copy/paste the code they are interested in
1. Give up on using the coveted code

Without question, **the availability of artifacts in the Maven Central repository makes their adoption easier.**
It is, in fact, a criterion that [convinced me to adopt DbSetup](/en/2013/09/dbsetup-an-alternative-to-dbunit/ "DbSetup, an alternative to DbUnit").

Another argument, and not the least: unlike a personal repository, **the durability of the Maven Central repository is guaranteed**.

## Requesting access to the OSSRH service

The [maven user manual](http://maven.apache.org/guides/mini/guide-central-repository-upload.html) explains the various solutions
for deploying an artifact to Maven Central.
The simplest way is to go through the [Open-Source Software Repository Hosting](https://oss.sonatype.org/) (**OSSRH**) service offered by Sonatype.
**This service provides a staging area in which "released" artifacts can be published before being promoted and then synchronized to Maven Central**.

The **[OSSRH service guide](http://central.sonatype.org/pages/ossrh-guide.html)** explains the procedure for obtaining the permissions
needed to publish an artifact to the OSSRH Nexus repository.
Access to **[Sonatype's Jira](https://issues.sonatype.org/)** is a prerequisite.
You just have to fill in a [sign-up form](https://issues.sonatype.org/secure/Signup!default.jspa).
The login / password of this Jira will be used to log in to [Sonatype's Nexus](https://oss.sonatype.org/) and to deploy the artifacts to OSSRH.

Access to the Jira also lets you
[open a Jira ticket requesting the creation of a project](https://issues.sonatype.org/secure/CreateIssue.jspa?issuetype=21&pid=10134).
The main piece of information to provide is the maven **groupId** of the artifacts you want to deploy.
The request is reviewed by a Sonatype employee.
For security and trust reasons, [the groupId is verified](http://central.sonatype.org/articles/2014/Feb/27/why-the-wait).

In request [OSSRH-11327](https://issues.sonatype.org/browse/OSSRH-11327), the _com.javaetmoi_ groupId was granted to me.
This allows me to publish artifacts with "sub" groupIds such as _com.javaetmoi.core_.
Less than 24 hours later, [Joel Orlina](http://blog.sonatype.com/author/jorlina/) had processed my request.

[![2014-09-publier-sur-maven-central-javaetmoi-jira](2014-09-publier-sur-maven-central-javaetmoi-jira.png)](2014-09-publier-sur-maven-central-javaetmoi-jira.png)

## Preparing your PGP signature

A prerequisite for publishing an artifact to Maven Central is to sign it using the OpenPGP standard.
Installing GnuPG, generating private / public keys and distributing the public key are described on the page
[Working with PGP signatures](http://central.sonatype.org/pages/working-with-pgp-signatures.html).
The instructions are clear, and installing it on Windows 7 gave me no trouble at all.

In the user's local settings.xml, remember to specify the full path of the _gpg2.exe_ binary:

```xhtml
<profiles>
  <profile>
    <id>ossrh</id>
    <activation>
      <activeByDefault>true</activeByDefault>
    </activation>
    <properties>
      <gpg.executable>C:/Software/Dev/GnuPG/gpg2.exe</gpg.executable>
      <gpg.passphrase>xxxxxx</gpg.passphrase>
    </properties>
  </profile>
</profiles>
```

## Maven configuration

The last step before you can deploy your project's artifacts to Maven Central is to configure your project's POM
(the parent POM for a multi-module project).
The [Apache Maven page of the Central Repository](http://central.sonatype.org/pages/apache-maven.html) explains step by step
which **maven plugins to configure** and which **repository coordinates to declare**.
As an example, please refer to the [pom.xml of the spring-batch-toolkit project](https://github.com/arey/spring-batch-toolkit/blob/v0.1.x/pom.xml).

Do not forget to declare the `ossrh` server in the user's local `settings.xml`.

## Publishing to Maven Central

Deploying a release version of your project to Maven Central can be done in several ways:

1. [Using the Maven Release Plugin](http://central.sonatype.org/pages/apache-maven.html#performing-a-release-deployment-with-the-maven-release-plugin)
1. [Maven's deploy command](http://central.sonatype.org/pages/apache-maven.html#performing-a-release-deployment)
1. [A manual publication using the nexus-staging maven plugin](http://central.sonatype.org/pages/apache-maven.html#nexus-staging-maven-plugin-for-deployment-and-release)

The [Apache Maven page of the Central Repository](http://central.sonatype.org/pages/apache-maven.html) explains the maven commands to run.

For my part, I wanted to publish to Maven Central artifacts that I had already released to my personal Cloudbees repo.
I created a branch from the tag created during the maven release. I then reconfigured the pom.xml as explained above.
The following maven command did the rest: `mvn clean deploy -P release`

Here is an example of the console output you will get if it succeeds:

```batch
....
Uploading: https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/comjavaetmoi-1004/com/javaetmoi/core/javaetmoi-hibernate4-hydrate/2.0/javaetmoi-hibernate4-hydrate-2.0-sources.jar.asc
Uploaded: https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/comjavaetmoi-1004/com/javaetmoi/core/javaetmoi-hibernate4-hydrate/2.0/javaetmoi-hibernate4-hydrate-2.0-sources.jar.asc (499 B at 0.1 KB/sec)
[INFO]  * Upload of locally staged artifacts finished.
[INFO]  * Closing staging repository with ID "comjavaetmoi-1004".
Waiting for operation to complete.......
[INFO] Remote staged 1 repositories, finished with success.
[INFO] Remote staging repositories are being released...
Waiting for operation to complete........
[INFO] Remote staging repositories released.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1:47.675s
[INFO] Finished at: Thu Sep 04 20:41:33 CEST 2014
[INFO] Final Memory: 15M/247M
[INFO] ------------------------------------------------------------------------
```

Before publication to Maven Central, Sonatype's Nexus server performs checks when the nexus-staging-maven-plugin asks it to close the staging repository.
For instance, my first publication was rejected because no developer was mentioned in the _pom.xml_.
The name of the Open Source license chosen for the project is also essential.

For future releases, I will use the Maven Release Plugin directly, as I have done so far on CloudBees.

## Result

Once the publication is complete, you will receive 2 emails in succession:

1. Nexus: Staging Completed
1. Nexus: Promotion Completed

Here is an excerpt from the second email:

```sh
Message from: https://oss.sonatype.org

Description:
com.javaetmoi.core:javaetmoi-hibernate-hydrate:1.0

Deployer properties:
•	"userAgent" = "Nexus-Client/2.7.2-01"
•	"userId" = xxxx
•	"ip" = xxxx
Details:

The following artifacts have been promoted to the "Releases"[id=releases] repository

/com/javaetmoi/core/javaetmoi-hibernate-hydrate/1.0/javaetmoi-hibernate-hydrate-1.0.jar
(SHA1: cd0d87951fc2c5ac5c8bef1ca10cd5c40a5a3e3c)
/com/javaetmoi/core/javaetmoi-hibernate-hydrate/1.0/javaetmoi-hibernate-hydrate-1.0-javadoc.jar
(SHA1: d43dc47450d0acbed4ce21a2e8ff69de06f03fd3)
/com/javaetmoi/core/javaetmoi-hibernate-hydrate/1.0/javaetmoi-hibernate-hydrate-1.0.pom.asc
(SHA1: cbfdc56ff91926164dacd6954782a2b1ade8eef2)
/com/javaetmoi/core/javaetmoi-hibernate-hydrate/1.0/javaetmoi-hibernate-hydrate-1.0.pom
(SHA1: 7336a648dc1deb3f6b223eb121ac2a1c0ef6053b)
/com/javaetmoi/core/javaetmoi-hibernate-hydrate/1.0/javaetmoi-hibernate-hydrate-1.0-javadoc.jar.asc
(SHA1: a91a7f1f2e5603346c43325c7d009008a9d0de18)
/com/javaetmoi/core/javaetmoi-hibernate-hydrate/1.0/javaetmoi-hibernate-hydrate-1.0-sources.jar.asc
(SHA1: 7e014101817772f1b90e5835b2b6b4e45713dcf6)
/com/javaetmoi/core/javaetmoi-hibernate-hydrate/1.0/javaetmoi-hibernate-hydrate-1.0-sources.jar
(SHA1: 45dbc2f47bcd690a00604f9c38be54383a99cc46)
/com/javaetmoi/core/javaetmoi-hibernate-hydrate/1.0/javaetmoi-hibernate-hydrate-1.0.jar.asc
(SHA1: 267be3c43664fa096fd38b77df205c4477c51ad0)
Action performed by Antoine Rey (my email)
```

As soon as you receive this email, the artifact can be downloaded to your local maven repo.
To do so, add the dependency to the pom.xml:

```xhtml
<dependency>
    <groupId>com.javaetmoi.core</groupId>
    <artifactId>javaetmoi-hibernate4-hydrate</artifactId>
    <version>2.0</version>
</dependency>
```

Then run a build: `mvn clean install`

The artifacts are downloaded directly from Maven Central:

```default
Downloading: http://repo.maven.apache.org/maven2/com/javaetmoi/core/javaetmoi-hibernate4-hydrate/2.0/javaetmoi-hibernate4-hydrate-2.0.pom
Downloaded: http://repo.maven.apache.org/maven2/com/javaetmoi/core/javaetmoi-hibernate4-hydrate/2.0/javaetmoi-hibernate4-hydrate-2.0.pom (12 KB at 9.3 KB/sec)
Downloading: http://repo.maven.apache.org/maven2/com/javaetmoi/core/javaetmoi-hibernate4-hydrate/2.0/javaetmoi-hibernate4-hydrate-2.0.jar
Downloaded: http://repo.maven.apache.org/maven2/com/javaetmoi/core/javaetmoi-hibernate4-hydrate/2.0/javaetmoi-hibernate4-hydrate-2.0.jar (11 KB at 25.0 KB/sec)
```

## Conclusion

Publishing a JAR to Maven Central is not that complicated. Nor is it reserved for the best-known projects.
Your groupId must be chosen carefully. If you have a domain name, use it.

To further automate the publication of my releases to Maven Central, I have one last step left:
doing it from [my Jenkins instance on Dev@Cloud](https://javaetmoi.ci.cloudbees.com/).
The [M2 Release](https://wiki.jenkins-ci.org/display/JENKINS/M2+Release+Plugin) and
[Promoted Builds](http://www.technologies-ebusiness.com/solutions/orchestrez-vos-deploiements-avec-jenkins) Jenkins plugins should help me with that.
The most complicated part will probably be installing a private PGP key and keeping it there over time.

References:

- [OSSRH Guide](http://central.sonatype.org/pages/ossrh-guide.html)
- [Sonatype's OSSRH Nexus repository](https://oss.sonatype.org/)
- [Sonatype's Jira](https://issues.sonatype.org/)
- [Apache Maven page of the Central Repository](http://central.sonatype.org/pages/apache-maven.html)
- [PGP signatures](http://central.sonatype.org/pages/working-with-pgp-signatures.html)
- [Apache Maven GPG plugin](http://maven.apache.org/plugins/maven-gpg-plugin/sign-mojo.html)
- [Guide to uploading artifacts to the Maven Central Repository](http://maven.apache.org/guides/mini/guide-central-repository-upload.html)
