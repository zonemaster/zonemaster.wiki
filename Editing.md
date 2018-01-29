# Editing (using Github's web editor)

## Purpose

This document describes a workflow for making pull requests to the
Zonemaster repo using only the Github web interface and without using `git`.


## Scope

These instructions assume that you have your own account at Github.


## Overview

This workflow is made up of these steps:

 1. [Create a personal fork]
 2. [Work on a feature branch]
 3. [Make a pull request]
 4. [Get approval]
 5. [Merge changes]

When following these instructions, make the following substitutions:
 * `$GITHUB_USER` - your username at Github


## Create a personal fork

In this step we create a personal fork with a develop branch and a local
clone that is only used for keeping the personal fork up to date.

Go to https://github.com/dotse/zonemaster and fork it.


## Work on a feature branch
 * To create a new feature branch, go to the (first) document you want to edit in the upstream develop branch. Edit the document.
 * To add more commits to a feature branch, go to the document you want to edit in your feature branch. Edit the document.
 * When committing make sure the title and description is helpful to future readers.
 * When creating a new feature branch, also make sure the branch name is helpful to future readers.
 * Try to avoid making conflicting changes to different branches.
   One strategy here is to keep as few open feature branches as possible.
   Another (compatible) strategy is to avoid opening new branches for parts of the repo that are already being work on.


## Make a pull request

Once a feature branch is ready for review, make a pull request to the dotse/zonemaster develop branch.

 1. Make sure the PR targets the dotse/zonemaster develop branch.
 2. Make sure the title is helpful to future readers.
 3. Make sure the description is helpful to future readers, e.g. by including links to relevant issues.


## Get approval

Before a change is merged, it must be reviewed and approval by at least
one Zonemaster team member.


## Merge changes

Only Zonemaster team members can merge changes to the origin repo.


[Create a personal fork]: #create-a-personal-fork
[Work on a feature branch]: #work-on-a-feature-branch
[Make a pull request]: #make-a-pull-request
[Get approval]: #get-approval
[Merge changes]: #merge-changes