# GIT RESTORE/REVERT/RESET commands
In this practical, i have explained about 3 major commands of git.

## 1. GIT RESTORE:
This command is used to recover files or undo changes on local machine that haven't been commited yet.

Command: `git restore --staged <filename>`
* This command will undo the changes from staging area to current area.
* To undo/restore all the files in staging area back to current area.

Command: `git restore --staged .`
## 2.  GIT REVERT:
This command is used to revert the changes which is already commited. Meaning recovering changes from commit area to current area. 

Command: `git revert <commit-id>`

* git revert command to do not delete the current version-B to recover the previous version-A. It creates the exact replica of previous version-A as a new version-C making both version A and C exact same.
* git revert command is good for pulic or shared branches(like master) beacause it doesn't "rewrite" history it just adds to it.

## 3.  GIT RESET:
This is a powerful command which move your branch pointer backward. It has 2 modes depending on how much undo you want to do.

#### 1. git reset --soft
Command: `git reset --soft <commit-id>` 
Your HEAD moves back to the mentioned commit. You work is preserved and stays in the staging area.

#### 2. git reset --hard
Command: `git reset --hard <commit-id>`
Everything is completely wiped clean back to that commit. Your work in the staging area and working directory is permanently deleted.

## To get commit id's:
Command: ` git log --oneline` 
***

*Last updated: March 2026*
