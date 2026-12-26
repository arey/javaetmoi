---
author: Antoine Rey
categories:
  - maven
date: "2012-04-12T19:42:24+00:00"
toc: true
thumbnail: logo_github.png
usePageBundles: true
summary: |-
  Being used to maven releases with SVN, I ran into a few difficulties when performing the first release
  of the [Hibernate Hydrate](https://github.com/arey/hibernate-hydrate) \[1\] project,
  hosted on GitHub and introduced in a [previous post](http://javaetmoi.com/2012/03/hibernate-dites-adieu-aux-lazy-initialization-exception/).

  As a reminder, during a release, the maven plugin accesses the source code manager to commit the changes made to the `pom.xml` files and to create a tag.
  It then deploys the artifacts to the remote maven repo.

  My technical constraints were as follows:

  - Development platform: **Windows** 7, JDK 6, **mSysGit**
  - Java source code **mavenized** and hosted on **GitHub**
  - The maven repo to which the maven artifacts are to be deployed is hosted by **CloudBees**
    and accessible through the [Webdav](http://en.wikipedia.org/wiki/WebDAV) protocol \[2\]

  The answers provided by this post are:

  1. **Maven configuration for GitHub**
  2. **SSH passphrase problem specific to Windows**
  3. **Maven configuration of the CloudBees repo**
tags:
  - cloudbees
  - git
  - github
  - maven
title: Maven release on Windows of a GitHub project deployed on CloudBees
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2012/04/maven-release-on-windows-of-a-github-project-deployed-on-cloudbees/

---
[![logo_github:right](logo_github.png)](logo_github.png) Being used to maven releases with SVN, I ran into a few difficulties when performing the first release
of the [Hibernate Hydrate](https://github.com/arey/hibernate-hydrate) \[1\] project,
hosted on GitHub and introduced in a [previous post](/2012/03/hibernate-dites-adieu-aux-lazy-initialization-exception/).

As a reminder, during a release, the maven plugin accesses the source code manager to commit the changes made to the `pom.xml` files and to create a tag.
It then deploys the artifacts to the remote maven repo.

My technical constraints were as follows:

- Development platform: **Windows** 7, JDK 6, **mSysGit**
- Java source code **mavenized** and hosted on **GitHub**
- The maven repo to which the maven artifacts are to be deployed is hosted by **CloudBees**
  and accessible through the [Webdav](http://en.wikipedia.org/wiki/WebDAV) protocol \[2\]

The answers provided by this post are:

1. **Maven configuration for GitHub**
1. **SSH passphrase problem specific to Windows**
1. **Maven configuration of the CloudBees repo**

## Maven configuration for GitHub

To allow maven to access your GitHub repo in read and write mode, you must first configure the `<scm>` tag of your `pom.xml` as follows:

```xml
<scm>
<url>https://github.com/arey/maven-config-github-cloudbees</url>
<connection>scm:git:ssh://git@github.com/arey/maven-config-github-cloudbees.git</connection>
<developerConnection>scm:git:ssh://git@github.com/arey/maven-config-github-cloudbees.git</developerConnection>
</scm>
```

Write access to a GitHub repo requires the use of the **SSH** protocol.
The URL complies with what is specified in the [maven reference documentation](http://maven.apache.org/scm/git.html) \[3\]:

```sh
scm:git:ssh://server_name[:port]/path_to_repository
```

Note that the syntax differs slightly from the SSH path displayed on GitHub:
**/arey** and not **:arey**, the **: character** being used to specify the connection port.

[![GitHub SSH URL](github-ssh-url.png)](github-ssh-url.png)

To test the maven configuration, you can for example use the scm plugin to **create a tag**. This is the plugin used by the release plugin.

```sh
mvn org.apache.maven.plugins:maven-scm-plugin:1.6:tag -Dtag=test -Dbasedir=.
```

You should get the following logs:

```default
[INFO] --- maven-scm-plugin:1.6:tag (default-cli) @ maven-config-github-cloudbees ---
[INFO] Final Tag Name: 'test'
[INFO] Executing: cmd.exe /X /C "git tag -F D:\tmp\maven-scm-1264232534.commit test"
[INFO] Working directory: D:\dev\workspaces\WS_GitHub\maven-config-github-cloudbees
[INFO] Executing: cmd.exe /X /C "git push ssh://git@github.com/arey/maven-config-github-cloudbees.git test"
[INFO] Working directory: D:\dev\workspaces\WS_GitHub\maven-config-github-cloudbees
```

1 minute. 2 minutes. The plugin stops there, as if stuck. CPU usage is at 0%. Look no further: you are on Windows.

## SSH problem specific to Windows

Internally, the scm plugin executes git command lines.
On Windows, the git command line is executed by the cmd.exe command interpreter in non-interactive mode.
However, when you manually try to push your changes to GitHub from a git bash or a command line with git in the path,
Git systematically asks you for your passphrase:

```shell
git push
Enter passphrase for key '/c/Users/Antoine/.ssh/id_rsa':
```

There is the explanation: **during a tag** or a **push**, **the scm plugin is stuck** because it is waiting for your passphrase.
And yet, it never asks you to enter it. You find yourself stuck.

One of the solutions to this problem is to answer the question: _"How do I get Windows to remember my passphrase?"_
Stackoverflow.com gives you [the answer](http://stackoverflow.com/questions/370030/why-git-cant-remember-my-passphrase-under-windows) \[4\].

In short, you are going to ask git to use PuTTY to communicate with GitHub over SSH.
The Pageant SSH authentication agent will be used to keep your Github private key in memory,
so that you can authenticate without having to retype your passphrase every time. Here is the procedure:

1. Download then unzip the **putty.zip** archive, freely downloadable from the
   [Putty website](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) \[5\].
1. Use [`PuTTYGen.exe`](http://marc.terrier.free.fr/docputty/Chapter8.html#pubkey-puttygen) \[6\] to **convert**
   **your GitHub RSA key**, generated with open SSH, to the PuTTY format (.ppk).
1. Run [`pageant.exe`](http://marc.terrier.free.fr/docputty/Chapter9.html#pageant) \[7\], add the key in PuTTY format and enter the passphrase
   [![Configuring the Git SSH environment variables with PuTTY and Plink](variables-environnement-git-ssh-plink.png)](variables-environnement-git-ssh-plink.png)
1. Declare the **GIT\_SSH** environment variable, specifying the **path to
   [plink.exe](http://marc.terrier.free.fr/docputty/Chapter7.html#plink)** \[8\], a command-line connection tool used to automate connections.

To test the configuration, open a new command window and execute the following command:

```shell
C:\Software\Dev\Putty>plink.exe git@github.com
Using username "git".
Server refused to allocate pty
Hi arey! You've successfully authenticated, but GitHub does not provide shell access.
```

The creation of a tag by the maven scm plugin should now succeed.

## Configuring the Cloudbees repositories

Before you can perform a release, you still need to configure the maven repositories of your CloudBees forge.
This is relatively ordinary maven configuration.

During the deployment phase of an artifact, 2 repositories are needed, one to deploy releases and the other to deploy snapshots:

```xml
<distributionManagement>
    <downloadUrl>https://github.com/arey/maven-config-github-cloudbee</downloadUrl>
    <repository>
      <id>javaetmoi-cloudbees-release</id>
      <name>javaetmoi-cloudbees-release</name>
      <url>dav:https://repository-javaetmoi.forge.cloudbees.com/release/</url>
    </repository>
    <snapshotRepository>
      <id>javaetmoi-cloudbees-snapshot</id>
      <name>javaetmoi-cloudbees-snapshot</name>
      <url>dav:https://repository-javaetmoi.forge.cloudbees.com/snapshot/</url>
    </snapshotRepository>
 </distributionManagement>
```

Point to watch: CloudBees repositories are only accessible in write mode through the WebDAV protocol.
The repository URLs must therefore be prefixed with **dav:**

The wagon-webdav maven extension is required for maven to be able to interpret the dav: prefix. Add it to the `<build>` tag of your configuration:

```xml
<extensions>
    <extension>
        <groupId>org.apache.maven.wagon</groupId>
        <artifactId>wagon-webdav</artifactId>
        <version>1.0-beta-2</version>
    </extension>
</extensions>
```

So that maven can access these repositories to download snapshots and releases, you need to declare them,
either in the `pom.xml` of your project, or in the global or user-local `settings.xml` file (which is a much better practice):

```xml
<repositories>
    <repository>
      <id>javaetmoi-cloudbees-release</id>
      <name>javaetmoi-cloudbees-release</name>
      <url>https://repository-javaetmoi.forge.cloudbees.com/release/</url>
      <releases>
        <enabled>true</enabled>
      </releases>
      <snapshots>
        <enabled>false</enabled>
      </snapshots>
    </repository>
    <repository>
      <id>javaetmoi-cloudbees-snapshot</id>
      <name>javaetmoi-cloudbees-snapshot</name>
      <url>https://repository-javaetmoi.forge.cloudbees.com/snapshot/</url>
      <releases>
        <enabled>false</enabled>
      </releases>
      <snapshots>
        <enabled>true</enabled>
      </snapshots>
    </repository>
  </repositories>
```

During a remote deployment (e.g. mvn deploy), maven must have the connection settings needed to write to either of the repositories.
Configure them in the global or user-local setting.xml file:

```xhtml
<servers>
    <server>
      <id>javaetmoi-cloudbees-snapshot</id>
      <username>javaetmoi</username>
      <password>CloudBees password</password>
    </server>
    <server>
      <id>javaetmoi-cloudbees-release</id>
      <username>javaetmoi</username>
      <password>CloudBees password </password>
</server>
```

 [![Configuring the CloudBees WebDAV repository with the username for the Maven deployment](github-webdav-username.png)](github-webdav-username.png)

Be careful: although the password is the one you use to log in to your CloudBees account, the **username** is not your email address,
but the one specified in the CloudBees forge, as shown in the accompanying screenshot.

To pin its version, the maven release plugin can also be declared in your pom.xml:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-release-plugin</artifactId>
    <version>2.2.2</version>
</plugin>
```

That's it, the whole configuration is in place. Your turn to play:

```default
mvn release:prepare release:perform
```

## Conclusion

In order to have a skeleton at hand for a future project, I started **a GitHub project gathering all the necessary maven configuration:
[https://github.com/arey/maven-config-github-cloudbees](https://github.com/arey/maven-config-github-cloudbees)** \[9\].
From there you can download the complete **pom.xml** and **settings.xml** described in this article.
This project has inspired others, since the code has been forked by the [CloudBees-Community](https://github.com/CloudBees-community) \[10\] on Github.

To no longer need to configure PuTTY, one way of improving the release plugin would be to be able to rely on a full-java Git provider,
based for example on [**JGit**](http://eclipse.org/jgit/) \[11\] (the project used by the Eclipse EGit plugin).
Initiated by Olivier Lamy, the [maven-scm-provider-jgit project](http://code.google.com/a/apache-extras.org/p/maven-scm-provider-jgit) \[12\]
unfortunately seems to have stopped before jgit moved under the umbrella of the Eclipse foundation. Contributors, take note!!

References:

1. [Hibernate Hydrate project](https://github.com/arey/hibernate-hydrate) hosted on Github
1. [Definition of the WebDAV protocol](http://en.wikipedia.org/wiki/WebDAV) on Wikipedia
1. [Apache Maven SCM Git Implementation](http://maven.apache.org/scm/git.html) in the maven reference documentation
1. [Why git can't remember my passphrase under Windows](http://stackoverflow.com/questions/370030/why-git-cant-remember-my-passphrase-under-windows)
   on stackoverflow.com
1. [PuTTY download](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
1. [PuTTYgen user manual](http://marc.terrier.free.fr/docputty/Chapter8.html#pubkey-puttygen)
1. [Pageant user manual](http://marc.terrier.free.fr/docputty/Chapter9.html#pageant)
1. [plink user manual](http://marc.terrier.free.fr/docputty/Chapter7.html#plink)
1. [Maven Config project for GitHub & CloudBees](https://github.com/arey/maven-config-github-cloudbees) hosted on GitHub
1. [CloudBees community](https://github.com/CloudBees-community) on GitHub
1. [Official website of the JGit project](http://eclipse.org/jgit/) hosted on Eclipse.org
1. [Official website of the maven-scm-provider-jgit project](http://code.google.com/a/apache-extras.org/p/maven-scm-provider-jgit) hosted on Google Code
