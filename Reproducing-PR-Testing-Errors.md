*Important*: AutoTester comments listing Jenkins project names that begin in `Trilinos_PR_` are using GenConfig.

For pull request builds not running GenConfig, please see https://github.com/trilinos/Trilinos/wiki/Legacy-Reproducing-PR-Testing-Errors.

## Steps to reproduce a `Trilinos_PR_*` Pull Request Build

### Gather the necessary information
1. Identify the first build which failed by navigating to the most recent CDash link posted by the AutoTester:
   
![PullRequestComment](./PullRequestComment.png)

2. On CDash, identify the build of interest and navigate to the files uploaded within the build by clicking the tan box:

![PullRequestFiles](./PullRequestFiles.png)

*Important*: If you do not have access to CDash, please ask someone with access to gather the information you need.

3. Download `packageEnables.cmake` and copy it to a suitable machine.

*Note*: there is a hostname listed at "Site: " at the top of the cdash `viewFiles.php` page.

### Set up the build environment
4. ssh to the machine and move `packageEnables.cmake` to `/path/to/Trilinos/build-PR_<NUM>` where `<NUM>` is the PR number from your GitHub PR.
5. Checkout the correct commit of Trilinos:
```
cd /path/to/Trilinos
git checkout <BRANCH>
```
where `<BRANCH>` is the source branch of your GitHub PR.

*Important*: Ensure that your source branch is up-to-date via `git pull`.

6. Fetch GenConfig and ini files

*Important*: Ensure your SSH public key is added to gitlab-ex.sandia.gov and cee-gitlab.sandia.gov before running `get_dependencies.sh`.
```
cd /path/to/Trilinos
module load git
git --version
git version 2.29.0
```

To use SRN ini files in `/path/to/Trilinos/packages/framework/srn-ini-files`:
```
./packages/framework/get_dependencies.sh --srn
```

To use SON ini files in `/path/to/Trilinos/packages/framework/son-ini-files`:
```
./packages/framework/get_dependencies.sh --son
```

To use public ini files in `/path/to/Trilinos/packages/framework/ini-files`:
```
./packages/framework/get_dependencies.sh
```

7. Setup the environment and configuration:
```
cd /path/to/Trilinos/build-PR_<NUM>
source /path/to/Trilinos/packages/framework/GenConfig/gen-config.sh <BUILD_NAME> /path/to/Trilinos
```
where `<BUILD_NAM>` is the build name from the cdash page in step 2 above.

*Important*: If you're encountering a configuration failure, please go to step 11 below.

8. Enable the correct trilinos packages:
```
cmake -C packageEnables.cmake /path/to/Trilinos
```

### Build the binaries and reproduce the test failures
9. Build and test trilinos.

*Important*: If approriate, follow the system instructions (typically in `/opt/*_INTRO`) for acquiring a compute node before running `make` and `ctest`.
```
make NP=<X>
ctest -R <TEST_NAME>
```
where `<X>` is the number of threads and `<TEST_NAME>` is a regular expression capturing the tests you're interested in reproducing.

10. Verify that the test is failing the same way as reported via CDash.

### Update the Trilinos source code
11. Update the Trilinos source code and repeat step 8 (or step 7 if you're encountering a configuration failure) until you're satisfied with the results.
12. Commit your changes and push them to `<BRANCH>` so the AutoTester can confirm that you have fixed the pull request build. (NOTE: Be careful not to commit the submodule changes!  See below.)

### Revert local changes to the GenConfig submodules

**NOTE:** This may put the submodules in the local Trilinos Gits repo into a modified state and ``git status`` may show something like:

```
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
  (commit or discard the untracked or modified content in submodules)
        modified:   packages/framework/GenConfig (modified content)
        modified:   packages/framework/son-ini-files (new commits)
        modified:   packages/framework/srn-ini-files (new commits)

no changes added to commit (use "git add" and/or "git commit -a")
```

One easy way to revert all of these changes in your local Trilinos Git repo after you are finished reproducing a Trilinos build is to run:

```
$ git submodule deinit -f .
$ git submodule update --init --recursive
```

