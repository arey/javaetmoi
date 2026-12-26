---
author: Antoine Rey
categories:
  - maven
date: "2012-12-15T09:08:10+00:00"
toc: true
thumbnail: cloudbees-github-jenkins.png
usePageBundles: true
summary: |-
  Following [a question](https://github.com/arey/maven-config-github-cloudbees/issues/1) I was recently asked on Github,
  I realized that what I had set up for my personal needs could be of interest to other developers.

  In this post, I am therefore going to explain how to create **your own software factory**.
  Deployed across **GitHub** and the **DEV@Cloud** offering from **CloudBees**, it features the most classic building blocks:
  SCM, continuous integration, binary repository, bug tracker, wiki ...
  The benefit: on every commit pushed to GitHub, your **code** is **compiled**, unit **tested** and then **deployed**
  to a **public maven repository** dedicated to Snapshots.
  You will also be able to perform **maven releases** locally from your development machine;
  the artifacts built will be made available in a dedicated maven repository.
  Any developer will be free to reference either of these repositories and use your code.

  As a bonus, if you develop open source projects, you won't even have to get your credit card out.

  ![cloudbees-github-jenkins](/2012/12/ma-petite-usine-logicielle-github-cloudbees/cloudbees-github-jenkins.png)
tags:
  - buildhive
  - cloudbees
  - git
  - github
  - jenkins
  - maven
title: My little software factory
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2012/12/my-little-software-factory-with-github-and-cloudbees/

---
Following [a question](https://github.com/arey/maven-config-github-cloudbees/issues/1) I was recently asked on Github,
I realized that what I had set up for my personal needs could be of interest to other developers.

In this post, I am therefore going to explain how to create **your own software factory**.
Deployed across **GitHub** and the **DEV@Cloud** offering from **CloudBees**, it features the most classic building blocks:
SCM, continuous integration, binary repository, bug tracker, wiki ...
The benefit: on every commit pushed to GitHub, your **code** is **compiled**, unit **tested** and then **deployed**
to a **public maven repository** dedicated to Snapshots.
You will also be able to perform **maven releases** locally from your development machine;
the artifacts built will be made available in a dedicated maven repository.
Any developer will be free to reference either of these repositories and use your code.

As a bonus, if you develop open source projects, you won't even have to get your credit card out.
[![cloudbees-github-jenkins](cloudbees-github-jenkins.png)](cloudbees-github-jenkins.png)

## Components of the development factory

The table below lists the different building blocks of the development factory along with the reasons that led me to choose them.

| Software factory building block | Tool | Platform | Reasons |
| --- | --- | --- | --- |
| Source Code Management (SCM) | Git | GitHub | To use the full power of Git, held back until then by the use of the git-svn bridge at work. |
| Build tool | Maven | Dev machine<br>+ Cloudbees | The inescapable maven. But this could have been an opportunity to try out Gradle. |
| Continuous Integration | Jenkins | CloudBees | The irony: probably the one I knew the least, compared to Continuum, Bamboo and TeamCity. |
| Binary repository | Maven Repository | Cloudbees | CloudBees basic offering is sufficient.<br>Access through webdav |
| Documentation space | Wiki | GitHub | Pages versioned with Git<br>MarkDown syntax<br>The CloudBees XWiki could have been an alternative |
| BugTracker | Web browser | GitHub | Personal OSS projects not active enough to qualify for a Jira (or even a JRebel license) |

To give you an idea of the result, I invite you to take a look at the different URLs:

- Jenkins DEV@Cloud: [https://javaetmoi.ci.cloudbees.com](https://javaetmoi.ci.cloudbees.com/)
- Maven repository: [https://repository-javaetmoi.forge.cloudbees.com/](https://repository-javaetmoi.forge.cloudbees.com/)
- Github account: [https://github.com/arey](https://github.com/arey)

## Prerequisites

2 prerequisites are needed to deploy such a development factory:

1. Have a [GitHub account](https://github.com/signup/) and a repository containing an already mavenized java project
1. Have access to the [CloudBees build platform](http://www.cloudbees.com/dev.cb),
   either by subscribing to one of the [free or paid offerings](http://www.cloudbees.com/platform/pricing/devcloud.cb),
   or by signing up for the [Free FOSS Program](http://www.cloudbees.com/foss/foss-dev.cb)

## Maven configuration

To be able to integrate a mavenized project into the development factory, you first need to complete its maven configuration to take into account:

- The **source code manager**, so that maven has read / write access to the remote git repository (hosted here on GitHub),
  which is needed for example to tag and perform maven releases.
- The **maven repositories** for **releases** and **snapshots**, which are used by Jenkins or the maven release plugin to deploy an artifact,
  and by maven to download artifacts.
- The configuration of the **maven wagon-webdav extension**, used when deploying an artifact to the CloudBees maven repo over the webdav protocol.
- The **credentials** for write access to the **webdav**, again used during the deployment phase of an artifact.

All this configuration is detailed in a previous post entitled
[Release Maven sous Windows d'un projet GitHub déployé sur CloudBees](/2012/04/release-maven-windows-github-deploy-cloudbees/)
(Maven release on Windows of a GitHub project deployed on CloudBees).
In particular, you will find out how to configure the different maven tags across 2 files:

- `pom.xml`: `<scm>`, `<distributionManagement>`, `<repositories>` and `<extensions>`
- `settings.xml`: `<servers>`

As proof of its usefulness, the [maven-config-github-cloudbees](https://github.com/arey/maven-config-github-cloudbees/) github project
behind that article was forked by [Ryan Campbell](http://www.cloudbees.com/company-team.cb)
and is now offered in GitHub's [Cloudbees Community](https://github.com/cloudbees).

Once the pom.xml is committed to GitHub with the rest of the source code, the corresponding Jenkins build can be configured.

## Jenkins configuration

From the Jenkins administration console, check that the [`Jenkins GIT plugin`](https://wiki.jenkins-ci.org/display/JENKINS/Git+Plugin) is installed,
then install the [`GitHub plugin`](https://wiki.jenkins-ci.org/display/JENKINS/Github+Plugin).

In the _CloudBees DEV@Cloud Authorization_ section, configure the URL of the path to the Github repository that will be used by the GitHub plugin:

[![cloudbees-build-authorization](cloudbees-build-authorization.png)](/2012/12/ma-petite-usine-logicielle-github-cloudbees/cloudbees-build-authorization/)

In the _Gestion de code source_ (Source Code Management) section of the Jenkins build, select the _Git Repositories_ option
then fill in the _Repository URL_.
The syntax to use is the following: `https://github.com/<username>/<repository name>.git`
Example: https://github.com/arey/hibernate-hydrate.git
[![cloudbees-build-git](cloudbees-build-git.png)](/2012/12/ma-petite-usine-logicielle-github-cloudbees/cloudbees-build-git/)

For Jenkins to start the build when it receives a hook from GitHub, tick the _Build when a change is pushed to GitHub_ box in the panel below:
[![cloudbees-jenkins-build-trigger](cloudbees-jenkins-build-trigger.png)](/2012/12/ma-petite-usine-logicielle-github-cloudbees/cloudbees-jenkins-build-trigger/)

The maven version, the path to the root pom.xml and the goal to execute can be configured in the _Build_ section:
[![cloudbees-jenkins-maven](cloudbees-jenkins-maven.png)](/2012/12/ma-petite-usine-logicielle-github-cloudbees/cloudbees-jenkins-maven/)
When no goal is specified, Jenkins runs an `install`.

At the end of the build, we tell Jenkins to deploy the artifacts to the CloudBees Snapshots repository:
[![cloudbees-jenkins-deploy](cloudbees-jenkins-deploy.png)](/2012/12/ma-petite-usine-logicielle-github-cloudbees/cloudbees-jenkins-deploy/)

To make the most of the Jenkins GitHub plugin and let Jenkins configure the hooks in GitHub,
you can enter your login / password in the GitHub Web Hook box, accessible from the
_Administration Jenkins > Configurer le Système_ (Manage Jenkins > Configure System) menu.
[![cloudbees-jenkins-github-web-hook](cloudbees-jenkins-github-web-hook.png)](/2012/12/ma-petite-usine-logicielle-github-cloudbees/cloudbees-jenkins-github-web-hook/)

The last step in setting up our development factory: configuring GitHub.

## GitHub configuration

For Jenkins to be notified on every push to GitHub and thus restart the maven build configured earlier, you need to **configure a web Hook** in GitHub.
The _WebHook URL_ must reference your CloudBees software forge.
Syntax: **`https://<cloudbees username>.ci.cloudbees.com/github-webhook/`**
Example: https://javaetmoi.ci.cloudbees.com/github-webhook/
[![github-webhook-cloudbees](github-webhook-cloudbees.png)](/2012/12/ma-petite-usine-logicielle-github-cloudbees/github-webhook-cloudbees/)
This configuration should not be necessary if you use the GitHub Jenkins plugin. It takes care of adding the WebHooks for you.

For CloudBees to have the permissions needed to access all your GitHub repositories,
its **public key** must be added in the _SSH Keys_ section accessible through the GitHub administration menu:
[![github-ssh-keys](githun-ssh-keys.png)](/2012/12/ma-petite-usine-logicielle-github-cloudbees/githun-ssh-keys/)

In principle, if I haven't forgotten to mention anything in this guide, everything is ready.
And to check that your development factory is up and running, you can choose between:

1. pushing a change to your GitHub repository
1. or simulating a hook from GitHub.

## Conclusion

Having followed CloudBees since its launch more than 2 years ago, I was lucky enough to benefit
from the free Free and Open-Source Software offering in early 2012.
After spending a little time at the start setting up my factory, I am now fully satisfied with it and would be ready to try it out at work.

Having used only a tiny part of the services offered by CloudBees, I still have many discoveries ahead of me:
using the Jenkins release plugin, testing SauceLabs, or even deploying a web application on the RUN@CloudBees platform.

Launched a few months after my debut on DEV@cloud, CloudBees offers the **[BuildHive](http://wiki.cloudbees.com/bin/view/DEV/BuildHive)** product
to developers who use GitHub and want to set up continuous integration on their project.
Not only is this product free, but it also considerably simplifies the configuration of your build,
on both the Jenkins and the GitHub side, thanks to the OAuth protocol.
**Everything is automated**.
I signed up and created [my first build](https://buildhive.cloudbees.com/job/arey/job/hibernate-hydrate/) in barely 2 minutes.
A hook on **pull requests** even makes it possible to start a build to validate the submitted code.
Nevertheless, there are still a few limitations compared to the solution I have presented to you:
no maven repository, no way to install Jenkins plugins ... It's up to you to decide which one suits you!
