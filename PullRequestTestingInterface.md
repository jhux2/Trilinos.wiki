# Pull Request Testing

Any new pull request to trilinos/develop on GitHub will be accumulated by the autotester tool within 20 minutes. The tool then looks to see if the PR has been inspected. The PR is deemed to be inspected if the requestor is in it's whitelist and the PR came from that developers fork or if the PR has been reviewed as "approved" by someone in it's whitelist.

Once the inspection is met, the autotester schedules Jenkins jobs to confirm the submitted code will configure, build, and test using broad but fairly vanilla configurations.  A working group is currently discussing the nature of these builds, but they are currently:

* GCC 4.8.4 with openmpi-1.6.5 and pthreads
* GCC 4.9.3 with openmpi-1.6.5 and pthreads

Note that these are meant to assure that the basic work of other developers can continue, not to replace the fuller SQA cycle represented by the nightly dashboard and release process.

When those builds pass, the autotester will check to see if a review was requested and approved and if GitHub indicates that the merge can be done without conflict.  If so it will turn the merge button green as an indicator the PR is ready.  Note that having the AT:WIP label set will stop the autotester from proceeding to this check.

## Controlling What the autotester does.

* Turn off testing - Add the AT:WIP (Work In Progress) label to the PR. No testing will occur until it is removed.
* Retest - Add the AT:RETEST label to the PR. The autotester will remove this when it schedules the next build and test.
* Automerge when testing completes - Not yet active.

## Finding the errors from an autotest build

The Jenkins builds from the autotester report to the CDash page at https://testing-vm.sandia.gov/cdash/index.php?project=Trilinos. The simplest query I have found is to look at the build name which contains [PR-](https://testing-vm.sandia.gov/cdash/index.php?project=Trilinos&filtercount=1&showfilters=1&field1=buildname&compare1=63&value1=PR-). Note that the PR- will be followed by the PR number from GitHub, but that the report you are looking for may not be on the current date. A full query can be constructed using the PR number and all dates before today similar to "https://testing-vm.sandia.gov/cdash/index.php?project=Trilinos&filtercombine=and&filtercombine=and&filtercombine=and&filtercombine=and&filtercombine=and&filtercombine=and&filtercount=2&showfilters=1&filtercombine=and&field1=buildname&compare1=63&value1=PR-2447&field2=buildstarttime&compare2=84&value2=NOW" - just replace the 2447 with your PR number.