---
author: Antoine Rey
categories:
  - maven
date: "2016-09-06T15:58:15+00:00"
thumbnail: /logo/logo-git.png
usePageBundles: true
summary: |-
  Using **Maven** to perform releases together with **git-flow** can prove laborious.
  When you work with branches (whatever the SCM), good practice dictates that each branch should have its own version number.
  To avoid naming collisions, this practice becomes essential when you use a continuous integration server to publish the built artifacts to a Maven repo.
  Once a branch has been created from another one, each branch lives its own life. Maven releases can be performed on either side.
  Things get tense when you have to carry the commits of one branch over to another.
  **Merge conflicts on the Maven version number then inevitably appear**.
  When your multi-module application has 15 pom.xml files, that means 15 conflicts to handle manually.
  It is indeed risky to blindly keep the version of the local or remote pom.xml,
  because other changes (and real conflicts) can occur in other sections of the pom.xml.

  As a case study, let's take the example of the helloworld Git repo: ![merge1](/2016/09/merge-git-et-release-maven/merge1.png)
tags:
  - git
  - maven
title: Reconciling Git merge and Maven release
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2016/09/reconciling-git-merge-and-maven-release/

---
Using **Maven** to perform releases together with **git-flow** can prove laborious.
When you work with branches (whatever the SCM), good practice dictates that each branch should have its own version number.
To avoid naming collisions, this practice becomes essential when you use a continuous integration server to publish the built artifacts to a Maven repo.
Once a branch has been created from another one, each branch lives its own life. Maven releases can be performed on either side.
Things get tense when you have to carry the commits of one branch over to another.
**Merge conflicts on the Maven version number then inevitably appear**.
When your multi-module application has 15 `pom.xml` files, that means 15 conflicts to handle manually.
It is indeed risky to blindly keep the version of the local or remote `pom.xml`,
because other changes (and real conflicts) can occur in other sections of the `pom.xml`.

As a case study, let's take the example of the helloworld Git repo: ![merge1](merge1.png)

A HelloWorld application built with Maven was released with Maven as version 1.0.0 on the **develop** branch.
The next version set on develop is `1.1.0-SNAPSHOT`.
A **release/1.0.x** maintenance branch was then created from the tag pointing to the commit `[maven-release-plugin] prepare release helloworld-1.0.0`.
A spelling mistake was fixed. To ship it to production quickly, a version 1.0.1 was released with Maven.
This fix must now be carried over to the develop branch. In the meantime, 2 commits have been made on it, one of which touches the `pom.xml`.
**Which solution should we adopt to carry it over?**

A first solution is to **cherry-pick** the `Fix spelling` commit.
As a reminder, cherry-pick lets you carry over the differences between branches commit by commit.
The risk is forgetting a commit. And this solution can become laborious if many commits separate the 2 branches.

A second solution is to **merge** the `release/1.0.x` branch into the develop branch.
The conflict on the `pom.xml` version number mentioned in the introduction then appears:

```sh
git merge release/1.0.x
Auto-merging src/main/java/com/compagny/HelloWorld.java
Auto-merging pom.xml
CONFLICT (content): Merge conflict in pom.xml
Automatic merge failed; fix conflicts and then commit the result.

git diff
diff --cc pom.xml
index b43c671,01257f6..0000000
--- a/pom.xml
+++ b/pom.xml
@@@ -6,9 -6,9 +6,13 @@@

      <groupId>com.mycompagny</groupId>
      <artifactId>helloworld</artifactId>
++<<<<<<< HEAD
 +    <version>1.1.0-SNAPSHOT</version>
++=======
+     <version>1.0.2-SNAPSHOT</version>
++>>>>>>> release/1.0.x

 -    <description>Hello World application</description>
 +    <description>Git merge demonstration</description>
```

The conflict must be resolved manually: the `1.1.0-SNAPSHOT` version of the develop branch is the one to keep.

One way to avoid resolving this kind of conflict is to **provide a script that Git will use to merge 2 pom.xml files**.
This is precisely the purpose of the merge driver [`mergepom.py`](https://github.com/ralfth/pom-merge-driver/blob/master/mergepom.py),
written in **Python**, which you can get from the [**pom-merge-driver**](https://github.com/ralfth/pom-merge-driver) GitHub repo.
Using this script on **Linux** and **Mac** is described in the [`README.md`](https://github.com/ralfth/pom-merge-driver/blob/master/README.md).
On **Windows**, a few adaptations are needed:

- [Download and install Python (the portable version is enough)](https://www.python.org/downloads/)
- In the `mergepom.py` script, remove the header line `#! /usr/bin/env python`
- In the `.gitconfig` file, add the path to `python.exe`:

```properties
[merge "pommerge"]
        name = A custom merge driver for Maven's pom.xml
        driver = '/C/dev/python/python.exe' C:/dev/git/mergepom.py %O %A %B
```

To leave the other developers free to use this script or not, I added the `attributes` file to the `.git/info` directory of my local repo:

```default
pom.xml merge=pommerge
```

Note: alternatively, you can add this line to the `.gitattributes` file located in the root directory of the Git repo.
All the application's developers then benefit from it.

Let's run the merge command again. This time, the script detects a conflict on the `pom.xml` version number
and decides to keep the one from the current branch, namely `1.1.0-SNAPSHOT`:

```sh
git merge release/1.0.x
Merging pom version 1.0.2-SNAPSHOT into develop. Keeping version 1.1.0-SNAPSHOT
Auto-merging src/main/java/com/compagny/HelloWorld.java
Auto-merging pom.xml
Merge made by the 'recursive' strategy.
 pom.xml                                    | 2 +-
 src/main/java/com/compagny/HelloWorld.java | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)
```

![merge2](merge2.png)

The Python script respects the git-flow workflow.
As a result, merges of release and hotfix branches into master keep the version number of those branches.

I hope the existence of this Git merge driver will simplify your merges as it did mine.
Since it only supports pom.xml files encoded in UTF-8, I opened a [feature request](https://github.com/ralfth/pom-merge-driver/issues/2).
In the meantime, you can change the encoding hard-coded in the script or, even better, submit a pull request.

Finally, note that other Git merge drivers exist. [pomutils](https://github.com/cecom/pomutils) is written in Java.
If you have tried any of them, feel free to leave feedback.
