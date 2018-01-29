# Editing (using Github's web editor)

## Purpose

This document describes a workflow for making pull requests to the
Zonemaster repo using the Github web editor and with minimal interaction
with `git`.


## Scope

These instructions assume that you have your own account at Github and
a computer with `git` installed.


## Overview

This workflow is made up of these steps:

 1. [Create a personal fork]
 2. [Sync personal fork]
 3. [Work on a feature branch]
 4. [Make a pull request]
 5. [Get approval]
 6. [Merge changes]

When following these instructions, make the following substitutions:
 * `$GITHUB_USER` - your username at Github
 * `$REPO_ROOT` - the parent directory of your local clone of the zonemaster repo


## Create a personal fork

In this step we create a personal fork with a develop branch and a local
clone that is only used for keeping the personal fork up to date.

1. At https://github.com/dotse/zonemaster:
   1. Fork this repo.

2. On your local machine:
   ```sh
   cd $REPO_ROOT
   git clone --branch develop https://github.com/dotse/zonemaster.git
   cd zonemaster
   git remote add personal git@github.com:$GITHUB_USER/zonemaster.git
   git push --set-upstream personal develop
   ```

3. At https://github.com/$GITHUB_USER/zonemaster:
    1. Go to Settings/Brances.
    2. Set the "default branch" to develop.
    3. Go to Code/Branches.
    4. Delete the "master" branch.

## Sync personal fork

In this step we update our personal develop branch to the latest commit
of the origin develop branch.

On the local machine:
```sh
cd $REPO_ROOT/zonemaster
git pull --force origin develop:develop
git push --force personal develop:develop
```


## Work on a feature branch

 * No work should be committed directly to the develop branch itself.
 * All work should be committed to feature branches.
 * To create a new feature branch, start out from the develop branch
   but when committing, choose to create a "new branch" and name it
   appropriately.
 * When appropriate add more commits to your feature branches. Try to
   avoid making conflicting changes to different branches. One strategy
   here is to keep as few open feature branches as possible.


## Make a pull request

Once a feature branch is ready for review, make a pull request to the dotse/zonemaster develop branch.

 1. Target the dotse/zonemaster develop branch.
 2. Make sure the title is descriptive.
 3. Describe the changes in some detail in the comment area, including
    links to relevant issues in the comment area.


## Get approval

Before a change is merged, it must be reviewed and approval by at least
one Zonemaster team member.


## Merge changes

Only Zonemaster team members can merge changes to the origin repo.


[Create a personal fork]: #create-a-personal-fork
[Sync personal fork]: #sync-personal-fork
[Work on a feature branch]: #work-on-a-feature-branch
[Make a pull request]: #make-a-pull-request
[Get approval]: #get-approval
[Merge changes]: #merge-changes