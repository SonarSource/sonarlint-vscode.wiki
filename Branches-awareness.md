# Overview

This feature will only work when SonarLint is connected to SonarCloud or to a SonarQube server.

In connected mode, SonarLint synchronize some data from the issues that were found on server side, most importantly the status and resolution.
Branch awareness allows SonarLint to consider the branch currently checked out in the IDE and synchonize with the most adequate analyzed branch on the server.

Sonarlint shows the name of branch that is used as reference for issues synchronization in the IDE's status bar. 
On the picture below, checked out git branch is "current_branch" and analyzed branch on SonarQube server side is "branch_to_analyze".
![Branches UI example](images/branch_awareness/UI_example.png "Branches UI example")

# How SonarLint decide what branch to use for sync.

1. If the branch that is currently checked out locally was analyzed on server, SonarLint will pick this  branch for synchronization.
Most common example - you always have `master`/`main` branch analyzed on server, so if you check out this branch locally, the reference branch will be the same. Important detail: branches with same names are considered same branch.
2. If the current branch was not analyzed, SonarLint will try to climb up on the git tree checking if parent branch was analyzed, or grandparent all the way up to `master`. This case is illustrated on picture above: `branch_to_analyze` was analyzed on server, and it is the parent branch for `current_branch`.
3. All other cases will lead to defaulting to the branch marked as "main" on the server, either explicitly (displaying it on UI) or implicitly (without displaying Sonarlint branch UI at all). The latter can happen in case of errors related to local git repository access.

# How to check what branches are analyzed on server

In the project overview, click on the highlighted drop down list, and you will see list of analyzed branches and pull requests (see screenshot below for SonarQube).
![Branches in SonarQube](images/branch_awareness/branches_on_SQ.png "Branches in SonarQube")

# PR analysis synchronization

Currently, this feature does not support synchronization with analysis of pull requests.