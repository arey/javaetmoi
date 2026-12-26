---
author: Antoine Rey
categories:
  - experience-report
date: "2013-08-01T18:13:55+00:00"
toc: true
thumbnail: /logo/logo-git.png
usePageBundles: true
summary: |-
  In the life cycle of an application, it sometimes happens that **one branch takes precedence over another**
  and that the second has to be overwritten by the first.
  Take the example of an application where, by convention, master (or the trunk in SVN) is considered the development branch (focused on the future)
  and where branches are usually reserved for maintenance.
  In certain circumstances (e.g. new development work to start for version N+2, technical migration to carry out...), a branch can take over from master.
  To get back to the original convention, **copying the branch over to master** will eventually become necessary.
  Whether with Git or git-svn, we are going to see how **[Git](http://git-scm.com/)** can help us do this in **a few command lines**.
tags:
  - git
title: Overwrite a branch with another one in Git
# No leading slash: Hugo then adds the /en/ prefix. With a leading slash, a URL shared with the French page would overwrite it.
url: 2013/08/overwrite-a-branch-with-another-one-in-git/

---
![Git SCM logo:right](/logo/logo-git.png) In the life cycle of an application, it sometimes happens that **one branch takes precedence over another**
and that the second has to be overwritten by the first.
Take the example of an application where, by convention, master (or the trunk in SVN) is considered the development branch (focused on the future)
and where branches are usually reserved for maintenance.
In certain circumstances (e.g. new development work to start for version N+2, technical migration to carry out...), a branch can take over from master.
To get back to the original convention, **copying the branch over to master** will eventually become necessary.
Whether with Git or git-svn, we are going to see how **[Git](http://git-scm.com/)** can help us do this in **a few command lines**.

## Setting the scene

The **commit history** below illustrates the explanations that follow:
[![History of the commits made with Git](2013-08-ecraser-branche-avec-git-svn-1.png)](2013-08-ecraser-branche-avec-git-svn-1.png)

This commit history starts with the `master` branch, on which features A and B were committed.
The `maBranche` ("myBranch") branch is then created from the feature B commit.
A first no fast-forward merge is created to bring feature E from `master` into `maBranche`:
the merge commit "_Merge branch 'master' into maBranche_" is created.

From there, the new features F, G and H are developed on `maBranche`.
Feature G would properly solve the problem encountered by the users, but waiting for its development to be finished is not an option:
a workaround to temporarily mitigate the problem is therefore created on `master`.
This `Hotfix` is deployed to production. Being of no interest in the next versions of the application,
**this `Hotfix` must under no circumstances be merged into `maBranche`**.
Once the development of feature H is finished and deployed to production, the team decides to bring the work done on `maBranche` back to `master`.
The **last 2 commits** in the history carry out this operation.

## Commands

Here are the 4 command lines to run to overwrite the branch:

1. Switch to the branch to keep
   `git checkout maBranche`
1. Request a merge with the `ours` **strategy** (careful, this is different from a merge with the `recursive` strategy and the _ours option_),
   which will keep only the content of the current branch.
   Indeed, the `-s ours` option tells Git to merge the source branch into the target branch but without modifying the target branch in any way.
   This strategy is usually used to avoid carrying a commit from a maintenance branch over to master.
   `git merge -s ours master -m "Merge avec stratégie ours"`
1. Switch back to the master branch
   `git checkout master`
1. Request a merge of the `maBranche` branch into `master` while keeping 2 distinct branches
   (a `fast-forward` would otherwise have been performed, since the last commit is none other than our merge from command no. 2).
   `git merge --no-ff maBranche`

Console output of Git command no. 4 on our example:
[![Log of git merge --no-ff maBranche](2013-08-ecraser-branche-avec-git-svn-2.png)](2013-08-ecraser-branche-avec-git-svn-2.png)

As expected, the `Hotfix.txt` file that was added in the `Hotfix` commit is removed from `master`.
If, in another example, the `Hotfix` commit had modified a line of the `FeatureE.txt` file, a `revert` of that modification would then have been performed.

## Conclusion

This article explains how **Git lets you overwrite the content of branch A with branch B** when branch B has taken precedence over branch A
and none of the modifications present in branch A needs to be kept (everything has been merged beforehand, carried over by
[cherry-pick](http://think-like-a-git.net/sections/rebase-from-the-ground-up/cherry-picking-explained.html),
copied by hand or deliberately ignored because it should not be carried over).
Icing on the cake: these operations are **applicable between 2 SVN branches** by means of the
[git-svn bridge](http://git-scm.com/book/fr/Git-et-les-autres-syst%C3%A8mes-Git-et-Subversion).
