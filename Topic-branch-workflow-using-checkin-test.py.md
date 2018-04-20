**UNDER DEVELOPMENT**

**Outline:**

* [Overview](#overview)
* [Topic-branch workflow](#topic-branch-workflow)
* [Summary, Notes and Comments](#summary-notes-and-comments)

## Overview

The process summarized below describes how one can use the [checkin-test-sems.sh](https://github.com/trilinos/Trilinos/wiki/Policies-%7C-Safe-Checkin-Testing) script (and/or any other checkin-test.py wrapper scripts) as part of the Trilinos topic-branch workflow.  Using the checkin-test-sems.sh script can help to avoid initial auto PR testing failures that overburden the auto PR system and slow down the final merge of everyone's PRs.  Also, using the checkin-test-sems.sh script locally will provide faster feedback and make it easy to reproduce failures if they should occur locally.  And the checkin-test.py script can be used to drive extra builds that the [auto PR tester](https://github.com/trilinos/Trilinos/wiki/Pull-Request-Testing-Interface) does not run like full complex builds (using `./checkin-test-sems.sh` and various ATDM builds on different platforms like with using [checkin-test-atdm.sh](https://github.com/trilinos/Trilinos/blob/develop/cmake/std/atdm/README.md#checkin-test-atdmsh)).


## Topic-branch workflow

<details>
<summary>
<b>1) Create a GitHub fork of the main Trilinos repository</b> (one time only)
</summary>

* Create Trilinos fork in your GitHub account `<github-username>`:
  * Click on "Fork" on upper right on the page github.com/trilinos/Trilinos then select your `<github-username>` as the destination
* Make the default branch 'develop' in your fork
* Delete all other existing Trilinos branches in your fork (e.g. 'master', 'trilinos-release-xxx', etc.)
* **NOTE:** One can also delete the 'develop' branch by using a dummy 'dont-use-this-branch' (see [delete-all-branches-in-fork](#delete-all-branches-in-fork) below).

</details>

<details>
<summary>
<b>2) Set up local Trilinos git repo</b> (usually one time per local machine)
</summary>

* Load public SSH key to you GitHub account
* `$ cd <some-base-dir>/`
* `$ git clone -o github -b develop git@github.com:trilinos/Trilinos.git`
* `$ cd Trilinos/`
* `[(develop)]$ git remote add my-github git@github.com:<github-username>/Trilinos.git`
* `[(develop)]$ git fetch my-github`  (Make sure remote set up correctly)
* **NOTE:** When using multiple git repos and more sophisticated workflows, best not to call any git repo remotes `origin`.  Be explicit with `github` and `my-github` (or whatever you want to call these repos so that this is clear to you what they represent).

</details>

<details>
<summary>
<b>3) Set up to use checkin-test-sems.sh</b> (one time per local Trilinos git repo)
</summary>

* `$ cd <some-base-dir>/`
* `$ mkdir CHECKIN/`
* `$ cd CHECKIN/`
* `$ ln -s ../Trilinos/cmake/std/sems/checkin-test-sems.sh .`
* `$ ./checkin-test-sems.sh`  (Generate the `local-checkin-test-defaults.py` file)
* Edit the `local-checkin-test-defaults.py` file for your machine:
  * Set `-j<N>` for your machine
  * Only increase `--ctest-timeout=<seconds>` if you have timeouts on your machine

</details>

<details>
<summary>
<b>4) Create a new topic branch</b> (one time for each new topic branch)
</summary>

```
[       (<brnch>)]$ git fetch github
[       (<brnch>)]$ git checkout -b <topic-branch> github/develop
[(<topic-branch>)]$ git push -u my-github <topic-branch>
```

* **NOTE:** A good name for `<topic-branch>` is `<gitub-issue-id>-<some-descriptive-name>` like `1234-tpetra-fix-global-reduction`.

</details>

<details>
<summary>
<b>5) Add commits to local topic branch</b> (one or more times per topic branch)
</summary>

* `$ git checkout <topic-branch>`
* Edit files, build and run tests locally (e.g. using `checkin-test-sems.sh`), create local commits, iterate ...
* Please create commits that reference the GitHub ID (e.g. `#1234`)
* Please create logically separate commits (see "SEPARATE CHANGES" in [gitworkflows(7)](https://mirrors.edge.kernel.org/pub/software/scm/git/docs/gitworkflows.html) man page)
* **NOTE:**  You can push the updated topic branch to your GitHub fork at any time using `git push` in order to back it up or share it with others.  Just remember that if a PR has already been created for this topic branch then one should add the `AT: WIP` label to avoid excessive or unwanted testing of the branch until later (see below).

</details>

<details>
<summary>
<b>6) Update local topic branch from 'develop'</b> (one or more times per topic branch)
</summary>

```
[       (<brnch>)]$ git checkout <topic-branch>
[(<topic-branch>)]$ git fetch github
[(<topic-branch>)]$ git merge github/develop     # Using a merge, or
[(<topic-branch>)]$ git rebase github/develop    # Using a rebase (See 'git rerere')
```
* NOTE: **Don't** uses `git rebase` if you are sharing this topic branch with other developers.

</details>

<details>
<summary>
<b>7) Cleanup and rebase of local topic branch</b> (usually once per topic branch)
</summary>

* `[       (<brnch>)]$ git checkout <topic-branch>`
* `[(<topic-branch>)]$ git fetch guthub`
* `[(<topic-branch>)]$ git rebase -i github/develop`  (see ???)

</details>

<details>
<summary>
<b>8) Test and force-push cleaned up local topic branch</b> (usually once per topic branch)
</summary>

* `$ cd <some-base-dir>/CHECKIN/`
* `$ ./checkin-test-sems.sh -a off -p <pkg0>,<pkg1>,... -A -P -F
* NOTES:
  * If not wanting to test downstream (forward) packges, add option `-n` (`--no-enable-fwd-packages`)
  * If wanting to test all packages, change `-a off -p <pkg0>,<pkg1>,...` to `-a on`.

</details>

<details>
<summary>
<b>9) Create Pull Request</b> (only once per topic branch)
</summary>

* Create pull request for `github.com/<github-username>/Trilinos/branches/<topic-branch>` against `github.com/trilinos/Trilinos` branch `develop`:
  * Target the 'develop' branch **not** the default 'master' branch
  * Add `@trilinos/<package>` and other `@mentions` to the comment field for the teams and people who should be aware of this PR.
  * Set the reviewers for the PR
  * Add labels for the packages impacted and other relevant labels, milestones, etc.

</details>

<details>
<summary>
<b>10) Watch for auto PR testing results</b>
</summary>

* Watch for emails about the auto PR tests starting and completing.
* When the "PASSED" or "FAILED" auto PR test email comes in, look at results in [Pull Request CDash Group](???) details about what got tested and the details of any failures.
* Auto PR builds can be reproduced in local machines as described at ???.

</details>

<details>
<summary>
<b>11) Merge the topic branch in the PR</b>
</summary>

* Use the "Merge" or the "Squash" option if there is more than one commit on the topic branch.
* One can use the "rebase and merge" option if there is only one commit on the topic branch.
* Please reference the GitHub 

</details>

## Summary, Notes and Comments

<a name="repo-setup"/>

**[repo-setup]** Note that the setup of the local git repo described here is slightly different from what is described in [Pull Request Workflow](https://github.com/trilinos/Trilinos/wiki/Pull-Request-Workflow).  The setup above, arguably, avoids some common confusion and involves less boiler plate commands than are required by that process.  Otherwise, the workflow described here and the one described in that description are interchangeable.  All that matters in the end is that a topic branch (of any name) gets pushed to your GitHub fork repo and a Pull Request (PR) is created against the 'develop' branch on the main github.com/trilnos/Trilinos gir repo.

<a name="delete-all-branches-in-fork"/>

**[delete-all-branches-in-fork]** When setting your fork of Trilinos, deleting all of existing branches that come in from the main Trilinos git repo will avoid people cloning your fork repo and then accessing stale branches and will avoid you having to update existing branches in that fork for no good reason.  Also note that one can delete the 'develop' branch in the fork repo as well by creating a dummy branch like `dont-use-this-branch` and making that the default branch for the fork.  (You can see an example of this in the GitHub fork https://github.com/bartlettroscoe/Trilinos).

One should not start work on a topic branch until a GitHub issue has been created describing the need for this topic branch.  Note that more than one topic branch can be associated with a single GitHub Issue.  And this GitHub Issue ID (e.g. `#1234`) should be embedded in the topic-branch name and in all of the git commit messages on that topic branch.

A good name for `<topic-branch>` is `<gitub-issue-id>-<some-descriptive-name>` like `1234-tpetra-fix-global-reduction`.

You must have `git rerere` enabled for rebasing to go smoothly.  Otherwise, one will need to manually fix the same conflicts over and over again.  See ???.

To test your local topic branch at any time (no matter the state of the local git repo) use:

```
$ cd <some-base-dir>/CHECKIN/
$ ./checkin-test-sems.sh -a off -p <pkg0>,<pkg1>,... -L
```

Also, other custom checkin-test.py wrapper scripts can be used for local testing as well such as the [checkin-test-atmd.sh](???) script for helping to test with ATDM builds of Trilinos.

Note that you can create the PR for your topic branches at any time after the initial push of your topic branch.  You don't need complete your topic branch before you do this.  But if you create your PR early, you might want to set the label `AT: WIP` to avoid overburdening the auto PR testing system.  Then, once you are ready for a fuller set of tests, remove the `AT: WIP` label and let the auto PR system run these builds.

Note that currently one must explicitly list the packages to be tested using `-a off -p <pkg0>,<pkg1>,...`.  In the future, an argument `--compare-to=github:develop` will be supported that will automatically determine what needs to be tested based on changes in your local topic branch compared to what is in the `github/develop` branch.

Note that the above description really describes a uniquely owned topic branch that only one developer creates and pushes to.  But extending this to a shared topic branch with many developers is also possible as described in the section [add topic branches](???) in the document [Design Patterns for Git Workflows](???).  The only difference from what is described there is that one can use a `checkin-test.py` script to locally test changes and to test and push the updated topic branch.  But when sharing topic branches, one must be very careful not to rebase the topic branch until the final cleanup, unless everyone knows what they are doing with these rebases and work very carefully.  (Only developers with advanced git knowledge and skills should attempt rebasing except for at the very end for the final cleanup and push.)
