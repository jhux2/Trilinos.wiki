# Pull Request Testing

Changes to the Trilinos develop branch must be made through [Pull Requests](Submitting-a-Trilinos-Pull-Request). Prior to applying changes to the develop branch, the Trilinos Project supports a pull request testing feature. Pull request testing checks a small number of builds to support basic stability and provide developers with confidence that their changes are not breaking key configurations. Pull request testing is not comprehensive, and is not meant to guarantee broad portability. Also, pull request testing is only supported for pull requests submitted against the <b>develop</b> branch of Trilinos. Pull requests to all other branches are ignored.

The Autotester tool that drives pull request testing for Trilinos is scheduled to run every 20 minutes, and does so unless another pull request being tested blocks it from doing so, in which case, the tester will run again after the current test run has completed. The tool has limited ability to run in parallel. Prior to being tested, a pull request must pass ***pre-test inspection***. This inspection can be satisfied by either 

* the pull request submitter being a member of the Trilinos GitHub organization

or

* a member of the Trilinos GitHub organization approving the pull request

There is also a ***pre-merge inspection***. This inspection can only be satisfied through a member of the Trilinos GitHub organization approving the pull request (with no other members requesting changes), or through special exception.

The Autotester schedules Jenkins jobs to confirm the submitted code will configure, build, and test using broad but fairly vanilla configurations and implements the ***Pull Request Autotester*** inspection.  All builds set standard to C++14. The current set of builds performed on each pull request includes:

* GCC 8.3.0 with openmpi-1.10.1 and pthreads
  * Complex double support
  * Warnings as errors flag set
  * OpenMP = ON
  * Tpetra INTA Serial = ON
  * Build Shared Libs = OFF
  * C++17
* GCC 7.2.0 Serial (no MPI) and pthreads
  * Fortran disabled
  * Complex double support
  * Warnings as errors flag set
* GCC 7.2.0 Debug with openmpi-1.10.1 and pthreads
  * Complex double support
  * Warnings as errors flag set
* Intel 17.0.1 with MPICH 3.2 and pthreads
  * `Tpetra_INST_INT_INT=ON` set
  * SuperLU_Dist enabled
* CUDA 9.2
  * Some packages and tests disabled
* Clang 10.0.0
  * Some tests disabled

Note that these are meant to assure that the basic work of other developers can continue, not to replace the fuller SQA cycle represented by the nightly dashboard and release process.

When the three status tests listed above (pre-test inspection, autotester inspection, and pre-merge inspection) all pass, and GitHub indicates that the merge can be done without conflict, the merge button will turn green as an indicator the PR is ready to be merged.  Note that having the `AT:WIP` label set will stop the autotester from proceeding to this check.

## Understanding and controlling what the autotester does

* **Turn off testing** - Add the `AT:WIP` (Work In Progress) label to the PR. No testing will occur until it is removed.
* **Retest** - Add the `AT:RETEST` label to the PR. The autotester will remove this label when it schedules the next build and test.
* **Automerge when testing completes** - Add the `AT:AUTOMERGE` label to the PR. Once all required checks have passed, the autotester will merge the PR without further user intervention.

* **Prevent stale PRs from being merged** - If testing passed, but it has been at least 6 days since the PR was tested, the autotester will apply the `AT:STALE` label to the PR. This will prevent the PR from being merged until the PR is tested again. Apply the `AT:RETEST` to request that a stale PR be retested.

## Finding the errors from an autotest build

The Jenkins builds from the autotester report to the CDash page under the [Pull Request Group](https://testing-vm.sandia.gov/cdash/index.php?project=Trilinos&filtercombine=and&filtercount=2&showfilters=1&filtercombine=and&field1=groupname&compare1=61&value1=Pull%20Request&field2=buildstarttime&compare2=84&value2=now).  These builds have names of the form `PR-<pr-id>-test-Trilinos_pullrequest_<build-name>-<build-num>`, where `<pr-id>` and `<build-num>` are shown in the PR comments created by the autotester when testing is started and when testing is completed.

Note that the CDash entry you are looking in the [Pull Request Group](https://testing-vm.sandia.gov/cdash/index.php?project=Trilinos&filtercombine=and&filtercount=2&showfilters=1&filtercombine=and&field1=groupname&compare1=61&value1=Pull%20Request) for may not be on the current date. A full query can be constructed using the PR number and all dates before today similar to [this query](https://testing-vm.sandia.gov/cdash/index.php?project=Trilinos&filtercombine=and&filtercombine=and&filtercombine=and&filtercombine=and&filtercombine=and&filtercombine=and&filtercount=2&showfilters=1&filtercombine=and&field1=buildname&compare1=63&value1=PR-99999&field2=buildstarttime&compare2=84&value2=NOW) - just replace the 99999 (the `<pr-id>`) with your PR number.

## Build Options

<p>All builds now set standard to C++14</p>
<table>
  <colgroup>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
    <col/>
  </colgroup>
  <tbody>
    <tr>
      <th>
        <br/>
      </th>
      <th>GCC 7.2.0</th>
      <th>GCC 7.2.0 serial</th>
      <th>GCC 7.2.0 debug</th>
      <th colspan="1">
        <p>GCC 8.3.0</p>
      </th>
      <th>Intel 17.0.1</th>
      <th colspan="1">Intel 19.0.5</th>
      <th>CUDA 9.2.88 *<sup>1</sup>
      </th>
      <th colspan="1">CUDA 10.1.105 *<sup>1</sup>
        <sup>
          <br/>
        </sup>
      </th>
      <th colspan="1">CUDA 10.1.105 UVM OFF*<sup>1</sup>
      </th>
      <th colspan="1">Clang 7.0.1</th>
      <th colspan="1">Clang 9.0.0</th>
      <th colspan="1">Clang 10.0.0</th>
    </tr>
    <tr>
      <td colspan="1">Used for Pull Requests</td>
      <td colspan="1" style="text-align: center;">
        <br/>
      </td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">
        <br/>
      </td>
      <td colspan="1" style="text-align: center;">
        <br/>
      </td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1">X</td>
        <br/>
      </td>
      <td colspan="1" style="text-align: center;">
        <br/>
      </td>
      <td colspan="1" style="text-align: center;">
        <br/>
      </td>
      <td colspan="1" style="text-align: center;">X</td>
    </tr>
    <tr>
      <td colspan="1">Used for develop to master merge builds</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
      <td colspan="1" style="text-align: center;">X</td>
    </tr>
    <tr>
      <td>
        <span style="color: rgb(36,41,46);">MPI_EXEC_PRE_NUMPROCS_FLAGS = --bind to none</span>
      </td>
      <td>
        <span style="color: rgb(36,41,46);">set</span>
      </td>
      <td>
        <span style="color: rgb(36,41,46);">set</span>
      </td>
      <td>
        <span style="color: rgb(36,41,46);">set</span>
      </td>
      <td colspan="1">set</td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">set</td>
      <td colspan="1">set</td>
      <td colspan="1">set</td>
    </tr>
    <tr>
      <td>
        <p>
          <span style="color: rgb(36,41,46);">Complex Double</span>
        </p>
      </td>
      <td>
        <span style="color: rgb(36,41,46);">Enabled</span>
      </td>
      <td>Enabled</td>
      <td>Enabled</td>
      <td colspan="1">Enabled</td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td>
        <p>
          <span style="color: rgb(36,41,46);">Warning as Errors</span>
        </p>
      </td>
      <td>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxGCC7.2.0TestingSettings.cmake#L28">Global</a>
      </td>
      <td>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxGCC7.2.0SerialTestingSettings.cmake#L24">Global</a>
      </td>
      <td>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxGCC7.2.0DebugTestingSettings.cmake#L35">Global</a>
      </td>
      <td colspan="1">
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxGCC8.3.0TestingSettings.cmake#L31">Global</a>
      </td>
      <td>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxIntelTestingSettings.cmake#L81">Partial</a> *<sup>2</sup>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td>FORTRAN</td>
      <td>
        <br/>
      </td>
      <td>Disabled</td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">Tpetra_INST_INT_INT</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">ON</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td>
        <p>OpenMP</p>
      </td>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">ON</td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td>Tpetra INTA Serial</td>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">ON</td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td>
        <span style="color: rgb(36,41,46);">Build Shared Libs</span>
      </td>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">OFF</td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td>
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td colspan="1">UVM</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">OFF</td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
      <td colspan="1">
        <br/>
      </td>
    </tr>
    <tr>
      <td>
        <p>
          <span style="color: rgb(36,41,46);">Tests Disabled<br/>
          </span>
          <sup>
            <span style="color: rgb(36,41,46);">*see full build options below</span>
          </sup>
        </p>
      </td>
      <td>1</td>
      <td>1</td>
      <td>3</td>
      <td colspan="1">1</td>
      <td>
        <span style="color: rgb(36,41,46);">4</span>
      </td>
      <td colspan="1">
        <span style="color: rgb(36,41,46);">4</span>
      </td>
      <td>27</td>
      <td colspan="1">11</td>
      <td colspan="1">See Below</td>
      <td colspan="1">11</td>
      <td colspan="1">11</td>
      <td colspan="1">11</td>
    </tr>
  </tbody>
</table>
<p class="auto-cursor-target">*<sup>1</sup> There are many options necessary for the CUDA builds.<br/>    None are specific to any additional testing beyond CUDA.<br/>    See <a href="https://github.com/trilinos/Trilinos/blob/master/cmake/std/PullRequestLinuxCuda9.2TestingSettings.cmake">f</a>ull setting below for details.</p>
<p class="auto-cursor-target">*<sup>2</sup> Intel WError <span style="color: rgb(36,41,46);">set only for Intrepid2, Pike, &amp; Tempus</span>
</p>
<p class="auto-cursor-target">For <u>full build options</u>, see the settings files directly:</p>
<ul>
  <li class="auto-cursor-target">
    <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxCommonTestingSettings.cmake">Common Settings for parallel builds</a>
    <ul>
      <li>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxGCC7.2.0TestingSettings.cmake">GCC 7.2.0</a>
      </li>
      <li class="auto-cursor-target">
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxGCC7.2.0DebugTestingSettings.cmake">GCC 7.2.0 debug</a>
      </li>
      <li>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxGCC8.3.0TestingSettings.cmake">GCC 8.3.0</a>
      </li>
      <li class="auto-cursor-target">
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxIntelTestingSettings.cmake">Intel 17.0.1</a>
      </li>
      <li>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxCuda9.2TestingSettings.cmake">CUDA 9.2</a>
      </li>
      <li>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxCuda10.1.105TestingSettings.cmake">CUDA 10.1.105</a>
      </li>
      <li>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxCuda10.1.105uvmOffTestingSettings.cmake">CUDA 10.1.105 UVM OFF</a>
      </li>
      <li>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxClang7.0.1TestingSettings.cmake">Clang 7.0.1</a>
      </li>
      <li>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxClang9.0.0TestingSettings.cmake">Clang 9.0.0</a>
      </li>
      <li>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxClang10.0.0TestingSettings.cmake">Clang 10.0.0</a>
      </li>
    </ul>
  </li>
  <li>
    <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxCommonTestingSettingsSERIAL.cmake">Common Settings for serial builds</a>
    <ul>
      <li>
        <a href="https://github.com/trilinos/Trilinos/blob/develop/cmake/std/PullRequestLinuxGCC7.2.0SerialTestingSettings.cmake">GCC 7.2.0 serial</a>
      </li>
    </ul>
  </li>
</ul>
<p>Notes on the PR Testing Interface is also kept on GitHub <a href="https://github.com/trilinos/Trilinos/wiki/Pull-Request-Testing-Interface">here</a>.</p>
