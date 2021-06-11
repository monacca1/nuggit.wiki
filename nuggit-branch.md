---
date: 2021-04-03
section: 1p
title: NUGGIT_BRANCH
---

\

# SYNOPSIS

List or create branches.

To create a branch, ngt branch BRANCH_NAME

To list branches, ngt branch. Note the output of ngt status with
optional -a and -d flags will also display the currently checked out
branches along with additional details.

To list all branches, ngt branch -a

To delete a branch, ngt branch -d BRANCH_NAME. See below for additional
options.

NOTE: The -r syntax for deleting remote repositories in Nuggit differs
from native git. In git this command requires specifying a branch in the
form \'origin/branch\' and only removes them locally. Nuggit does not
require the prefix, and removes them locally and remotely.

\--help

:   Display an abbreviated help menu

\--man

:   Display detailed documentation.

-d \| \--delete

:   Delete specified branch from the root repository, and all
    submodules, providing that said branch has been merged. Equivalent
    to git branch -d, deleting the specified branch name only if it has
    been merged into HEAD. This version will apply said change to all
    submodules.

-D \| \--delete-force

:   This flag forces deletion of the branch regardless of merged state.
    Usage is otherwise the same as -d above and mirrors git branch -D

-r \| remote

:   Apply operation to the remote (server) branch. This flag currently
    applies only branch deletion operations, and is explicitly
    documented below as \'-rd\' and \'-rD\'. Typical usage is: ngt
    branch -rd branch or ngt branch -rD branch. Note: Unlike the native
    git branch command, no \'origin\' prefix is required here.

-rd

:   This will delete the specified branch from the remote origin for the
    root repository, and all submodules, providing that said branch has
    been merged into HEAD \[as known to local system\]. Precede this
    commmand with a ngt fetch to ensure local knowledge is up to date
    with the current state of the origin to improve accuracy of this
    check. This check is meant to supplement server-side hooks/settings
    to help minimize user errors, but does not replace the utility of
    additional server-side checks.

-rD

:   Delete specified branch from the remote origin for the root
    repository, and all submodules, unconditionally.

\--all \| -a

:   List all known branches, not just those that exist locally. Remote
    branches are typically prefixed with remotes/origin/. This is
    equivalent to the same option to git branch.

\--merged \| \--no-merged

:   Filter branch listing by merged or not merged state. If neither
    option is specified, then all matching branches will be displayed.
    This may be combined with the -a option, and is equivalent to the
    same option in git branch. NOTE: If the \'\--no-merged\' option is
    specified, checks for submodule branches matching root will be
    skipped.
