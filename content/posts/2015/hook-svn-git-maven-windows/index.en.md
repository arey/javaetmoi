---
author: Antoine Rey
categories:
  - maven
date: "2015-01-13T06:29:47+00:00"
toc: true
thumbnail: logo-maven.gif
usePageBundles: true
summary: |-
  Now firmly rooted in developers' daily lives, **continuous integration** platforms make it possible to quickly detect any compilation problem,
  failing tests or even [new issues reported by SonarQube](http://www.sonarqube.org/analysis-vs-preview-vs-incremental-preview-in-sonarqube/).
  The goal set by the team leader is not to break the build and, if that unfortunately happens, to drop everything and fix it.
  On some projects, the forfeit for the developer who broke the build is to bring in the croissants the next day.
  To be sure of keeping your credit card cool,
  **a good practice is to run a maven (or gradle) command line before every commit to the source code manager**.
  However, for some changes that we consider minor, it can be tempting to skip it.
  Today, multi-core PCs and Macs with SSDs can run a build without freezing the development machine.
  So it is more out of overconfidence than because of the waiting time that we sometimes break Jenkins, Bamboo or TeamCity.

  To guard against any oversight, you can make the Maven build run systematically before committing.
  The SVN and Git configuration management tools offer a hook mechanism.
  During the pre-commit phase, we ask the SCM to run a hook script in charge of checking the source code.
  If there is an error, the commit is rejected.
  Writing such scripts is not complicated on Linux because plenty of examples exist. **On Windows**, however, they are rarer.
  **The purpose of this article is therefore to give you examples of pre-commit hook scripts
  and to explain how to configure them in Tortoise SVN and Git.**
tags:
  - git
  - maven
  - svn
title: SVN and Git hooks for Maven on Windows
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2015/01/svn-and-git-hooks-with-maven-on-windows/

---
[![logo-maven:right](logo-maven.gif)](logo-maven.gif)
Now firmly rooted in developers' daily lives, **continuous integration** platforms make it possible to quickly detect any compilation problem,
failing tests or even [new issues reported by SonarQube](http://www.sonarqube.org/analysis-vs-preview-vs-incremental-preview-in-sonarqube/).
The goal set by the team leader is not to break the build and, if that unfortunately happens, to drop everything and fix it.
On some projects, the forfeit for the developer who broke the build is to bring in the croissants the next day.
To be sure of keeping your credit card cool,
**a good practice is to run a maven (or gradle) command line before every commit to the source code manager**.
However, for some changes that we consider minor, it can be tempting to skip it.
Today, multi-core PCs and Macs with SSDs can run a build without freezing the development machine.
So it is more out of overconfidence than because of the waiting time that we sometimes break Jenkins, Bamboo or TeamCity.

To guard against any oversight, you can make the Maven build run systematically before committing.
The SVN and Git configuration management tools offer a hook mechanism.
During the pre-commit phase, we ask the SCM to run a hook script in charge of checking the source code.
If there is an error, the commit is rejected.
Writing such scripts is not complicated on Linux because plenty of examples exist. **On Windows**, however, they are rarer.
**The purpose of this article is therefore to give you examples of pre-commit hook scripts
and to explain how to configure them in Tortoise SVN and Git.**

## SVN hook

 [![logo-svn](logo-svn.png)](logo-svn.png) Two types of hooks exist in Subversion: client hooks and server hooks.
So as not to turn the SVN server into a continuous integration server, we will focus here on client hooks.
The script called by the hook is nothing more than a .bat file.
The sample `pre-commit.bat` script below is located in the same directory as the project's reactor POM.
One prerequisite is that Maven and Java are in the Windows PATH.

```sh
@echo on
if not exist target mkdir target
call mvn clean -f myapp-parent\pom.xml  > target\pre-commit.log
call mvn install sonar:sonar -Dsonar.analysis.mode=preview -Dsonar.issuesReport.html.enable=true -Dsonar.buildbreaker.skip=false -f myapp-parent\pom.xml > target\pre-commit.log
echo Maven error code: %ERROR_CODE%
cmd /C exit /B %ERROR_CODE%
```

So that it can be consulted if the build fails, the console output is redirected to a log file.
Maven's error code is returned to SVN, which knows how to interpret it. Any code other than 0 makes the commit fail.
As the script is run at the root of the source tree, the `-f myapp-parent\pom.xml` parameter tells maven where to find the parent POM
(_flat module_ structure). There is no need to add this parameter when the parent POM is at the root of the project.

**TortoiseSVN** lets you configure a client hook at 2 levels:

1. Globally, for all the SVN repos on the development machine. Each developer must configure TortoiseSVN individually.
   This configuration can be a problem when a developer has to work on several repos and the hook script is not generic enough.
   The previous script will have to be generalized to work with all the projects.
1. Individually, for each SVN repo. Like an `svn:ignore` property, TortoiseSVN recursively adds a **tsvn:precommithook** property
   at the SVN repository level. All developers then benefit from this hook.

Configuration steps for the global mode:

1. From any directory, select the _TortoiseSVN > Settings_ context menu
1. Go to the _Hook Scripts_ menu
1. Fill in the following fields:
   - Hook type: pre-commit
   - Working copy path: path to the application's parent pom
   - Command line to execute: pre-commit.bat
   - Wait for the script to finish: check it (unchecked in the screenshot), otherwise the commit does not wait for the result of the script

**[![2014-12-hook-maven-git-svn-on-windows-svn-hook-global-config](2014-12-hook-maven-git-svn-sous-windows-svn-hook-global-config.jpg)](2014-12-hook-maven-git-svn-sous-windows-svn-hook-global-config.jpg)**
Configuration steps for the local mode:

1. Select the root directory of the SVN project
1. Open the context menu and select the _TortoiseSVN > Properties_ menu
1. Click the _New > Local Hooks_ button (creates a tsvn:precommithook property)
1. Choose the following settings:
   1. Hook Type: Pre-Commit Hook
   1. Command Line to Execute: %REPOROOT+%/myapp-parent/pre-commit.bat
   1. Check the following options:
      1. Wait for the script to finish
      1. Always execute the script
      1. Apply property recursively
1. Commit these changes recursively on all the subdirectories of the SVN project

[![2014-12-hook-maven-git-svn-on-windows-svn-hook-local-properties](2014-12-hook-maven-git-svn-sous-windows-svn-hook-local-properties.png)](2014-12-hook-maven-git-svn-sous-windows-svn-hook-local-properties.png)
Note: client hooks are a feature specific to TortoiseSVN.
As a result, neither the `svn.exe` command-line client nor the Subversive plugin for Eclipse recognizes the `tsvn:precommithook` property.

## Git hook

 [![logo-git](logo-git.jpg)](logo-git.jpg) As Git belongs to the DVCS category, commits are local: there is no server-side pre-commit hook.
The configuration is therefore done at the level of the local Git repository.
Hook scripts must be placed in the `.git\hooks` subdirectory. By default, this directory contains examples suffixed with the `.sample` extension.
Script names follow a convention and match the name of the phase in which the script is run.
So the hook script run before the commit is named `pre-commit`.
On Windows, **Msysgit** is the most popular Git client. As it is based on the [Msys](http://www.mingw.org/wiki/MSYS) utilities,
the script must not be written as a batch script, as is the case with SVN, but in Linux bash.

Here is a sample `pre-commit` shell script:

```sh
#!/bin/sh
echo "Executing pre-commit"
# Set Java and Maven:
export JAVA_HOME="C:/dev/jdk/1.7.0_45"
export MAVEN_OPTS="-Xmx1024m -XX:MaxPermSize=256m"
export MAVEN_HOME="C:/dev/maven/apache-maven-3.2.3"
echo "Running Maven clean install for errors and Sonar for testing if the project fails its quality gate."
# Retrieving current working directory
CWD=`pwd`
MAIN_DIR="$( cd "$( dirname "${BASH_SOURCE[0]}" )" && pwd )"
# Go to main project dir
cd $MAIN_DIR/../../myapp-parent
# Running Maven clean install and Sonar
$MAVEN_HOME/bin/mvn clean install -U sonar:sonar -Dsonar.analysis.mode=preview -Dsonar.issuesReport.html.enable=true -Dsonar.buildbreaker.skip=false
if [ $? -ne 0 ]; then
echo "Error while compiling or testing the code"
# Go back to current working dir
cd $CWD
exit 1
fi
# Go back to current working dir
cd $CWD
exit 0
```

The `cd $MAIN_DIR/../../myapp-parent` command moves to the directory containing the parent POM.
This path should be adapted to the structure of the project.

## Conclusion

Whether with Git or with TortoiseSVN, you can make the call to the `mvn clean install` command (or to any other script) systematic before committing.
This good practice ensures that the code recorded in the source code manager is always stable.
One may therefore question the value of maintaining a continuous integration server.
Back in 2009, David Gageot was already showing that it was possible to set up
[continuous integration without a server](http://blog.javabien.net/2009/12/01/serverless-ci-with-git/).
Even so, continuous integration servers such as Jenkins have more responsibilities today than in the past:
running integration tests, Selenium tests and load tests, packaging, deploying applications to the various environments...
So their days are not numbered!
