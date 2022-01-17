# Overview

This feature will only work when SonarLint connected to SonarQube or SonarCloud server.
When SonarLint connected to SonarQube or SonarCloud server it downloads issues analyzed on server side.
Branch awareness feature allows to SonarLint consider currently checked out branch and sync with most adequate analyzed branch on server.

Sonarlint shows the name of branch that used as reference for issues synchronization. It's the part of UI in status bar highlighted with red color. 
On the picture below checked out git branch is "current_branch" and analyzed branch on SonarQube server side is "branch_to_analyze".
![Branches UI example](images/branch_awareness/UI example.png "Branches UI example")

# How SonarLint decide what branch to use for sync.

1. If branch that is currently checked out locally was analyzed on server - SonarLint will pick this  branch for synchronization.
Most common example - you always have master/main branch analyzed on server, so if you will check out this branch locally - reference branch will be the same. Important detail: branches with same names considered same branches.
2. If current branch was not analyzed, sonarlint will try to climb up on git tree checking if parent branch was analyzed, or grandparent all the way up to master. This case is illustrated on picture above: "branch_to_analyze" analyzed on server, and it's parent branch for "current_branch".
3. All other cases will lead to explicit defaulting to master branch (with displaying it on UI) or implicit defaulting to master (without displaying Sonarlint branch UI at all). Second will happen in case of errors related to local git repo access.

# How to check what branches analyzed on server

In project overview click on highlighted dropdown, and you will see list of analyzed branches and pull requests (example for SonarQube).
![Branches in SonarQube](images/branch_awareness/branches_on_SQ.png "Branches in SonarQube")

# PR analysis synchronization

Currently, this feature does not support synchronization with PR analysis.

