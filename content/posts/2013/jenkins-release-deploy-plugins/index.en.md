---
author: Antoine Rey
categories:
  - maven
date: "2013-07-16T16:37:26+00:00"
toc: true
thumbnail: /logo/logo-jenkins.svg
usePageBundles: true
summary: |-
  At Devoxx France, when Axel Fontaine extols the virtues of **Continuous Delivery** and Ludovic Cinquin states that
  **Facebook is deployed to production twice a day**, admit it: doesn't that make you dream a little?
  While waiting to work one day in organizations that have understood that **frequent** and **automated deliveries** make it possible to gain
  in reliability and agility and to grow their business, you have no other choice than to make the established processes
  of the places you work in your own, and to improve them at your level.

  In the large companies I have worked for, the **DevOps** movement advocating such processes had not broken through yet.
  A few **tools** are indeed in place. But even so, the **project team** (the _MOE_ in French companies: those who build the application)
  and **operations** are 2 clearly **separate** **teams**.
  Operations can itself be split in 2: production and integration (non-production). This is precisely the context of this article.
  It shows how to use a **continuous integration server** to release and then **deploy an application** to the authorized environments.

  ![jenkins-build-history](/2013/07/jenkins-release-deploy-plugins/jenkins-build-history.png)
tags:
  - devops
  - jenkins
  - maven
  - plugin
title: Orchestrate your deployments with Jenkins
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/07/orchestrate-your-deployments-with-jenkins/

---
[![jenkins-build-history](jenkins-build-history.png)](jenkins-build-history.png) At Devoxx France, when Axel Fontaine extols the virtues
of **Continuous Delivery** and Ludovic Cinquin states that **Facebook is deployed to production twice a day**, admit it:
doesn't that make you dream a little?
While waiting to work one day in organizations that have understood that **frequent** and **automated deliveries** make it possible to gain
in reliability and agility and to grow their business, you have no other choice than to make the established processes
of the places you work in your own, and to improve them at your level.

![Jenkins logo:right](/logo/logo-jenkins.svg)In the large companies I have worked for, the **DevOps** movement advocating such processes
had not broken through yet. A few **tools** are indeed in place.
But even so, the **project team** (the _MOE_ in French companies: those who build the application) and **operations** are 2 clearly **separate** **teams**.
Operations can itself be split in 2: production and integration (non-production). This is precisely the context of this article.
It shows how to use a **continuous integration server** to release and then **deploy an application** to the authorized environments.

## Background

Let's take a concrete example that will serve as the thread of this post.
Suppose that operations provides the project team with **shell scripts** to deliver their application to the integration server
and to prepare a package that will be used for deliveries to the following environments.
The **delivery package** includes:

1. The **application binary or binaries**: **EAR**, WAR or even JAR for batches
1. The **application configuration for each environment**

These files make up the deliverables. One could imagine adding SQL scripts to update the database schema and/or the data.

The shell scripts copy the binaries and the configuration to the application server, restart the application server,
then check the state of the application once it has started.
In XML or .properties format, the configuration files are placed in the server's **classpath** so that the application can access them.

In our example, the project team has full control over the integration environment. It can deploy its application there at will.
At any time (e.g. at the end of an iteration or a sprint), it can decide to create the package that will allow the business side
(the _MOA_ in French companies: those who order the application) to run acceptance tests on the application.
Once dropped into the UAT staging area, the delivery package is deployed to the UAT environment, and this automatically twice a day.
Its installation in pre-production and in production is carried out at the request of the project team by the integration team, then by the production team.

In their daily work, the Java developers use [Jenkins](http://jenkins-ci.org/) as their continuous integration platform.
They use it to fetch the code from SVN, compile it, run the unit tests, launch the code quality analysis or run through the functional tests.
One Jenkins build job is configured per branch of the application.

Deliveries to integration are done manually with SFTP and SSH commands.
The binaries are fetched from the [Nexus](http://www.sonatype.org/nexus/) enterprise Maven repository.
Beforehand, the [release plugin for Maven](http://maven.apache.org/maven-release/maven-release-plugin/)
will have made it possible to build the deliverables and publish them to Nexus with the following command:
`mvn perform:prepare perform:release`

Let's now see how Jenkins is going to improve this process and streamline deliveries.

## Releasing from Jenkins

To guarantee the scope of a **version of a deliverable** and the repeatability of its build, the **release process** is encouraged
as soon as a deliverable is likely to be deployed all the way to production.
Among other things, this process checks that the application depends only on immutable artifacts, whose version is frozen.
Simple but tedious, and hungry for hardware resources, this action can be made easier by the Jenkins
[M2 Release plugin](https://wiki.jenkins-ci.org/display/JENKINS/M2+Release+Plugin).

Installing it poses no difficulty. A generic account giving access to the company's SCM can be configured in it so that all projects can then benefit from it.
The Maven release plugin uses this account to fetch the source code, commit version changes in the `pom.xml` files and create a tag.

For a build plan to be releasable from Jenkins, the **Maven release build** box must be checked:
![jenkins-maven-release-build-config](jenkins-maven-release-build-config.png)

If needed, the Maven commands can be supplemented with a particular goal or **Maven profile**, for example to publish
the **sources** and the **Javadoc** to the enterprise Maven repository, or to run **integration tests** in addition to the unit tests.

After a build, Jenkins offers the possibility of **archiving the artifacts that were built** and that are still in its workspace.
This feature is particularly useful during a release. The **deliverables** can thus be **archived** and attached to the build for later use:

![jenkins-archiver-artefacts](jenkins-archiver-artefacts.png)

The selection pattern for the files to archive is based on the **Ant syntax** (e.g. `**/*.ear` to archive all the EAR files of the workspace).
In the previous example, the EAR of the web application, the zip archive containing the binaries of the application's batch
and all the configuration files (.xml, .properties...) are archived at the end of each build.

Once configured, the release process is run on demand with a **single click**.
This action can be performed by the project manager or the person in charge of integration, once they have checked
that all the Jira issues of the version to release are closed and that the code is committed to SVN.

Here is the **procedure** to follow to **trigger the release manually**:

1. Select the Jenkins build corresponding to the branch of the application version to release (example: MyBank-2.0.x or MyBank-trunk)
1. Click on the **Perform Maven Release menu**
   **![jenkins-maven-release-build-launch](jenkins-maven-release-build-launch.png)**
1. Fill in the release form following the **versioning rules** defined for your application
   ![jenkins-release-build](jenkins-release-build.png)
1. Click on the **Schedule Maven Release Build button**
1. The Maven release plugin takes over and performs the following tasks:
   1. Creation of the release tag in SVN
   1. Deployment to Nexus of the artifacts that were built (EAR)
   1. SVN commits updating the version in the pom.xml files
1. If successful, in the build history, the ![jenkins-icon-package](jenkins-icon-package-1.png) icon must appear next to the released build.
   The version of the release (e.g. 3.0.5) is available as a tooltip:
   ![jenkins-package-version](jenkins-package-version.png)
1. Selecting the build lets you view the archived deliverables
   ![jenkins-artefacts](jenkins-artefacts.jpg)
1. This version is ready to be deployed to an application server

## Deploying builds through promotion

The version of the web application released previously is thus now ready to be **deployed** to the **integration environment**
for more thorough testing on the project team's side.
Once the integration sign-off is given, this version can then be deployed to the **UAT** environment
so that the business side can launch its acceptance test campaign.
Once the UAT sign-off is given, this same version will be ready to be **delivered to production**.
This workflow describes the most optimistic scenario, in which the first version of the application contains no defects.
In practice, there will very certainly be several round trips with the development team,
which will lead to several cycles of releasing and redelivering the application.
Here is an already more realistic scenario:

1. _End of the V2 developments of the application_ -> _release of version 2.0.0_ -> _deployment to integration_ -> _bugs reported by the project team_
1. _Fixes_ -> _Release of version 2.0.1_ -> _deployment to integration_ -> _integration sign-off_ -> _deployment to UAT_
   -> _bugs reported by the business side_
1. _Fixes_ -> _Release of version 2.0.2_ -> _deployment to integration_ -> _deployment to UAT_ -> _functional UAT sign-off_
   -> _deployment to pre-production_ -> _technical acceptance sign-off_ -> _deployment to production_

Promoting a version of the application to an environment further up the chain has a name: **build promotion**.
And just like release management, the Jenkins continuous integration server can drive it.
To do so, installing the [Promoted Builds plugin](https://wiki.jenkins-ci.org/display/JENKINS/Promoted+Builds+Plugin) is a prerequisite.
The application's build must then be configured by selecting the **_Promote builds when_** box as many times as there will be possible promotions.
In our example, the promotion to the integration environment will be called "Deploy Integration"
and the promotion to the UAT environment will be named "Deploy UAT".
![jenkins-promotion-integration-criteria](jenkins-promotion-integration-criteria.png)

To tell them apart visually, an icon of a different color can be associated with each promotion
(example: ![jenkins-icon-star-gold](jenkins-icon-star-gold-1.png) for integration and ![jenkins-icon-star-green](jenkins-icon-star-green-1.png) for UAT).
Jenkins is set up so that the promotion is activated manually by the user.
An alternative could have been, for example, to automatically promote a version of an application to integration following the success
of its nightly test builds (e.g. [FitNesse](http://fitnesse.org/), [Selenium](http://docs.seleniumhq.org/)).

When a build is promoted, actions can be triggered sequentially.
Several actions are provided natively by Jenkins. Plugins let you add more. Here are a few examples of possible actions:

- Run a Windows or Linux batch command line
- Send a notification by email or XMPP
- Create a Jira issue
- Launch a Maven command
- Copy artifacts to a server over SSH
- Delete the current Jenkins workspace

In our context, **copying the artifacts over SSH** to the company's deployment server is of particular interest to us.
Provided by the [Publish Over SSH plugin](https://wiki.jenkins-ci.org/display/JENKINS/Publish+Over+SSH+Plugin),
this action also makes it possible to run a series of commands on the remote server once the artifacts have been copied.
The following figure illustrates the configuration for copying an EAR into a dedicated directory of the deployment server,
then running 3 commands to install the EAR, stop the application server and restart it.
![jenkins-promotion-integration-action](jenkins-promotion-integration-action.png)

Upstream of this action, the transfer of the configuration can be configured in the same way.
In the proposed configuration, the EAR and the configuration files are fetched from the artifact archive of the promoted build.
An alternative would be to get the version number of the release and then use the
[REST API of the Nexus server](https://repository.sonatype.org/nexus-core-documentation-plugin/core/docs/index.html) and the `wget` command
to fetch the deliverable, whose `groupId`, `artefactId` and `packaging` are known.
This configuration could rely on the [Jenkins Remote SSH](https://wiki.jenkins-ci.org/display/JENKINS/SSH+plugin) plugin.

Once everything is configured, it is possible to **promote a build** and to **deploy the application to the environment of your choice**,
whether it is the build of a SNAPSHOT version or of a RELEASE.
According to the build history below, build #2451 corresponds to a released version of the application that was deployed to integration.
Build #2455 corresponds to a released version that was deployed to integration and to UAT.

![jenkins-build-history](jenkins-build-history-1.png)
Particularly flexible, build promotion lets you deliver to the same environment versions of applications hosted on different branches
(trunk/master vs maintenance branch).
It also lets you deliver a previous version in one click, for example to check whether or not the defect observed is a regression.

## Conclusion

This article has let us discover a less common use of a continuous integration server.
No longer limited to the development and testing stage, **Jenkins makes it possible to manage the life cycle of an application's releases
as well as their deployment**.

The possibilities offered by Jenkins are varied. In another context, it would be entirely conceivable to replace the manual promotion
with a promotion **triggered automatically** by another build or by a commit in your SCM (Git, SVN).
We could also very well have split our monolithic build into several specialized builds: build job, packaging job, test job and deployment job.
This **build chain** is made possible by [configuring a job pipeline](http://jenkins-le-guide-complet.batmat.cloudbees.net/html/sect-build-pipelines.html).

Finally, deployment to the application server was handled here by simple shell scripts driving the application server's native scripts.
When the company has a tool dedicated to this task, such as
[Serena Release Manager](http://www.serena.com/index.php/fr/products/serena-release-manager/benefits/), using the Jenkins
[Serena Deploy](https://wiki.jenkins-ci.org/display/JENKINS/Serena+Deploy+Plugin) plugin makes it possible to push the EAR and the configuration
to the SRA repository.
Along the same lines, any PaaS provider generally has a Jenkins plugin to deploy an application to the Cloud
([CloudBees](https://wiki.jenkins-ci.org/display/JENKINS/Cloudbees+Deployer+Plugin), [OpenShift](https://github.com/openshift/jenkins-cloud-plugin),
[Heroku](https://github.com/heroku/heroku-jenkins-plugin),
[Cloud Foundry](http://blog.cloudfoundry.com/2011/09/22/rapid-cloud-foundry-deployments-with-maven/)...).
