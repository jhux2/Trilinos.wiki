Welcome to the Trilinos Developer Website!

**If you're a user, a good place to start is the Trilinos [README](https://github.com/trilinos/Trilinos#documentation) or the [Trilinos Project Homepage](https://trilinos.github.io/).**

**NOTICE:** Pull-request testing is now required.  This means direct push access has been eliminated and all submissions must be through pull requests. The Pull-Request testing process and how to control it is detailed in [Pull-Request Testing](Pull-Request-Testing-Interface), and usage of a pull-request workflow is detailed at ['feature'/'develop'/'master' workflow](VC-%7C-'develop'-'master'-workflow).

**WARNING:** If you don't seem to be getting all of your notification emails from GitHub for updated Issues, etc., then have a look at the [GitHub Notification](GitHub-Notifications) page to see what you can do about that.

<!-- start -->

# Trilinos Status Table

*NOTE* - The metrics in the table below are a snapshot of the Pull Requests state as of 12:00pm (noon) for each row.  Links provide the current state of that search, which may differ from the 12:00pm (noon) search. 


|   Date   |    PR Status     |                                                               Number of PRs Merged                                                               |                                                                        Number of Failed PRs                                                                         |                                                                    Number of PRs Waiting for Build & Test                                                                     |Total Number of Open PRs|    MM Status     |                                                        Number of Successful Master Merges                                                        |                                 Ticket #                                  |
|----------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------:|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
|2022-12-07|:white_check_mark:|[5](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-12-06T12%3A00%3A00-07%3A00..2022-12-07T12%3A00%3A00-07%3A00+base%3Adevelop)|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-12-06T12%3A00%3A00-07%3A00..2022-12-07T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[20](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      61|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-12-02T12%3A00%3A00-07%3A00..2022-12-07T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-518](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-518), [Pinned GitHub-Isuue #11351](https://github.com/trilinos/Trilinos/issues/11351), [TrilFrame-523](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-523), [TrilFrame-524](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-524)|
|2022-12-06|:warning:|[4](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-12-05T12%3A00%3A00-07%3A00..2022-12-06T12%3A00%3A00-07%3A00+base%3Adevelop)|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-12-05T12%3A00%3A00-07%3A00..2022-12-06T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[22](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      63|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-12-02T12%3A00%3A00-07%3A00..2022-12-06T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-518](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-518), [Pinned GitHub-Isuue #11351](https://github.com/trilinos/Trilinos/issues/11351)|
|2022-12-05|:warning:|[52](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-12-04T12%3A00%3A00-07%3A00..2022-12-05T12%3A00%3A00-07%3A00+base%3Adevelop)|[8](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-12-04T12%3A00%3A00-07%3A00..2022-12-05T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[24](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      65|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-12-02T12%3A00%3A00-07%3A00..2022-12-05T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-518](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-518), [Pinned GitHub-Isuue #11351](https://github.com/trilinos/Trilinos/issues/11351)|
|2022-12-01|:warning:|[5](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-30T12%3A00%3A00-07%3A00..2022-12-01T12%3A00%3A00-07%3A00+base%3Adevelop)|[2](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-30T12%3A00%3A00-07%3A00..2022-12-01T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[19](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      54|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-25T12%3A00%3A00-07%3A00..2022-12-01T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-476](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-476), [PR#11109-Pinned Issue](https://github.com/trilinos/Trilinos/issues/11109)|
|2022-11-30|:warning:|[2](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-29T12%3A00%3A00-07%3A00..2022-11-30T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-29T12%3A00%3A00-07%3A00..2022-11-30T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[21](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      56|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-25T12%3A00%3A00-07%3A00..2022-11-30T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-476](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-476), [PR#11109-Pinned Issue](https://github.com/trilinos/Trilinos/issues/11109)|
|2022-11-29|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-28T12%3A00%3A00-07%3A00..2022-11-29T12%3A00%3A00-07%3A00+base%3Adevelop)|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-28T12%3A00%3A00-07%3A00..2022-11-29T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[24](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      58|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-25T12%3A00%3A00-07%3A00..2022-11-29T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-476](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-476), [PR#11109-Pinned Issue](https://github.com/trilinos/Trilinos/issues/11109)|
|2022-11-28|:warning:|[4](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-27T12%3A00%3A00-07%3A00..2022-11-28T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-27T12%3A00%3A00-07%3A00..2022-11-28T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[21](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      57|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-25T12%3A00%3A00-07%3A00..2022-11-28T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-476](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-476), [PR#11109-Pinned Issue](https://github.com/trilinos/Trilinos/issues/11109)|
|2022-11-23|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-22T12%3A00%3A00-07%3A00..2022-11-23T12%3A00%3A00-07%3A00+base%3Adevelop)|[2](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-22T12%3A00%3A00-07%3A00..2022-11-23T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[21](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      58|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-18T12%3A00%3A00-07%3A00..2022-11-23T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-476](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-476), [PR#11109-Pinned Issue](https://github.com/trilinos/Trilinos/issues/11109)|

<!-- space -->

<!-- end -->

## Related sites for Trilinos:

[Trilinos Home Page](https://trilinos.github.io/)
* Software description, downloads, doxygen, etc.
* If you are a new user, this is a great place to start!  (See [also](https://github.com/trilinos/Trilinos#documentation).)

[Trilinos Repository](https://github.com/trilinos/Trilinos)
* Site for the Trilinos git repository to handle open/general issues.
* Developer's wiki.

[Trilinos Developers Site](https://github.com/trilinos/Trilinos/wiki)
* Site for information that Trilinos developers need to know.

## Related Sandia sites for Trilinos (access limited to Sandia staff):

[Sandia Trilinos Help Desk](https://trilinos-help.sandia.gov)
* Primary site to submit questions and requests.
* Link to the [SRN Trilinos Help Desk](https://sems-atlassian-srn.sandia.gov/servicedesk/customer/portal/10).

[Sandia Trilinos Portal](https://sems-atlassian-son.sandia.gov/confluence/display/trilinos/Trilinos+Portal)
* Primary site containing Sandia specific information related to Trilinos.
* Link to the [SRN Trilinos Portal](https://snl-wiki.sandia.gov/display/TRIL/Trilinos+Portal)

[Sandia Trilinos Strategy Planning](https://sems-atlassian-son.sandia.gov/jira/projects/TRILINOS/summary)
* Sandia Jira site for Trilinos strategy epics and tasks.
