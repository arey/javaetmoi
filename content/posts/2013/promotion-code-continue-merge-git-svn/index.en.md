---
author: Antoine Rey
categories:
  - experience-report
date: "2013-03-19T19:48:16+00:00"
toc: true
thumbnail: /logo/logo-git.png
usePageBundles: true
summary: |-
  As part of a major **technical migration project** on an **application**, I had the opportunity to practice
  what I would call **continuous code promotion**.

  To put things in context, this project lasted more than 6 months. Between the beginning and the end of the migration,
  the application was delivered to production several times, each time including many functional changes.
  So we had to organize ourselves to migrate the application without slowing down the rest of the team.
  As the technical changes cut across far too much of the application, the [Feature Toggle](http://martinfowler.com/bliki/FeatureToggle.html) strategy
  could not be applied. We therefore turned to a technique similar to the [Feature Branch](http://martinfowler.com/bliki/FeatureBranch.html),
  our technical migration being nothing more than a feature like any other. Logically, a branch dedicated to the migration was created.

  Our strategy was to **regularly merge the code from the development branch into this branch**.
  Once the migration was complete, the migration branch was in turn merged into the development branch.

  ![Continuous promotion workflow from the trunk to the branch](/2013/03/promotion-code-continue-merge-git-svn/2013-03-promotion-continue-avec-git-svn.png)
tags:
  - git
  - svn
title: Continuous code promotion with git-svn
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/03/continuous-code-promotion-with-git-svn/

---
As part of a major **technical migration project** on an **application**, I had the opportunity to practice
what I would call **continuous code promotion**.
![Git logo:right](/logo/logo-git.png)
To put things in context, this project lasted more than 6 months. Between the beginning and the end of the migration,
the application was delivered to production several times, each time including many functional changes.
So we had to organize ourselves to migrate the application without slowing down the rest of the team.
As the technical changes cut across far too much of the application, the [Feature Toggle](http://martinfowler.com/bliki/FeatureToggle.html) strategy
could not be applied. We therefore turned to a technique similar to the [Feature Branch](http://martinfowler.com/bliki/FeatureBranch.html),
our technical migration being nothing more than a feature like any other. Logically, a branch dedicated to the migration was created.

Our strategy was to **regularly merge the code from the development branch into this branch**.
Once the migration was complete, the migration branch was in turn merged into the development branch.

[![Continuous promotion workflow from the trunk to the branch](2013-03-promotion-continue-avec-git-svn.png)](2013-03-promotion-continue-avec-git-svn.png)

## Git svn to the rescue

As is still the case in many companies, SVN is the only versioning tool offered in the software factory.
The continuous integration platform relies on it and, being installed on a production infrastructure, the SVN repos have the advantage of being archived daily.
This is where the **[git-svn bridge](http://git-scm.com/book/fr/Git-et-les-autres-syst%C3%A8mes-Git-et-Subversion)** comes in,
putting the **power** and **ease of merging provided by Git** within reach of SVN users.
Git-svn indeed makes it possible to keep the svn branch up to date with the trunk.
This ease comes at a price: increased vigilance and great **rigor** when performing **command line operations**.
Indeed, one moment of inattention and you can find yourself committing the code of the migration branch to the SVN `trunk`.
That is why, throughout the migration, the procedure presented above was scrupulously followed.

## Procedure

The following instructions make it possible to bring the developments committed to the SVN `trunk` into the SVN migration branch.
The example illustrating these instructions concerns a Java application.
Maven is the build tool used to compile, run the unit tests and thus check the state of the merge.
The 2 Git branches involved are associated with the following SVN branches:

1. `master` (git) => `trunk` (svn)
1. `local-feature-migration` (local git branch) => `feature-migration` (remote svn branch)

We assume that, since the previous merge operation, commits may or may not have taken place in the trunk.
Likewise, changes may or may not have been committed and pushed to the migration branch.

Before starting, make sure that all changes are committed to the SVN repo and that the continuous integration is green, both on the trunk and on the branch.

Finally, this merge operation should preferably be carried out from the same local git repo, as it holds the history of the merges performed previously.
Keep in mind that, once committed to SVN, the common ancestor commit between the trunk and the branch is lost.
Even with git-svn, another developer would not be able to retrieve it.

**1. Point master at the trunk**

```sh
git checkout master
git svn rebase
```

**2\. Check out the local branch (not the remote one)**

```sh
git checkout local-feature-migration
```

With the git-svn bridge, merges only work in one direction.
You must therefore make sure you are on the branch on which you want to create the merge commit.

**3\. Merge master into the local branch**

```sh
git merge --no-ff master
```

Note: the `--no-ff` (no fast-forward) option is very important: it forces git to create a so-called "merge" commit.
When the branch or master has not moved, this prevents the `HEAD` reference of the `local-feature-migration` branch from being moved
to point to the last commit of the master branch.
In short, this makes it possible to keep 2 separate branches, as in SVN.
The disastrous consequence of forgetting it is that an `svn dcommit` of the `local-feature-migration` branch could be performed on the `trunk`.

**4\. Resolve any conflicts**

```sh
git mergetool
git rebase --continue
```

Use your favorite merge tool, for example kdiff3 or TortoiseMerge.

**5\. Run the Maven build**

```sh
mvn clean install
```

Makes sure that the code compiles and that the unit tests pass.

**6\. Commit to SVN**

```sh
git svn dcommit
```

At the risk of corrupting your git repo, be careful not to run `git svn rebase` between the `merge` and the `svn dcommit`.

Cloning an existing SVN repo, creating a Git branch and linking it to a remote SVN branch are explained
in the [git-svn documentation](http://git-scm.com/book/fr/Git-et-les-autres-syst%C3%A8mes-Git-et-Subversion).

## Benefits

Here is a non-exhaustive list of the benefits brought by this way of working:

1. Carrying over commits as you go makes it possible to resolve any merge problems as early as possible.
   You avoid the "tunnel effect" (a long stretch with no visibility).
   Conflicts are resolved faster because the changes are still fresh in the minds of the developers (of both the trunk and the branch).
1. This strategy makes it possible to deploy the 2 versions of the application in dual-run, without any loss of functionality
   since they are functionally identical (apart from the technical migration). This makes it easier to compare behaviors and to switch over.

## Conclusion

After a few tries, the frequency we settled on for these merge operations was once a week.
In the end, it was not one application but ten that were migrated using this strategy. In total, 2 million lines of code were promoted this way.
Of course, this process can be applied with technologies other than Maven and Java.
