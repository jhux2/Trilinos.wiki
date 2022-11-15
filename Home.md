Welcome to the Trilinos Developer Website!

If you're a user, a good place to start is the Trilinos [README](https://github.com/trilinos/Trilinos#documentation) or the [Trilinos Project Homepage](https://trilinos.github.io/).

**NOTICE:** Pull-request testing is now required.  This means direct push access has been eliminated and all submissions must be through pull requests. The Pull-Request testing process and how to control it is detailed in [Pull-Request Testing](Pull-Request-Testing-Interface), and usage of a pull-request workflow is detailed at ['feature'/'develop'/'master' workflow](VC-%7C-'develop'-'master'-workflow).

**WARNING:** If you don't seem to be getting all of your notification emails from GitHub for updated Issues, etc., then have a look at the [GitHub Notification](GitHub-Notifications) page to see what you can do about that.

<!-- start -->

# Trilinos Status Table

*NOTE* - The metrics in the table below are a snapshot of the Pull Requests state as of 12:00pm (noon) for each row.  Links provide the current state of that search, which may differ from the 12:00pm (noon) search. 


|   Date   |    PR Status     |                                                               Number of PRs Merged                                                               |                                                                        Number of Failed PRs                                                                         |                                                                    Number of PRs Waiting for Build & Test                                                                     |Total Number of Open PRs|    MM Status     |                                                        Number of Successful Master Merges                                                        |                                 Ticket #                                  |
|----------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------:|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
|2022-11-15|:warning:|[2](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-14T12%3A00%3A00-07%3A00..2022-11-15T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-14T12%3A00%3A00-07%3A00..2022-11-15T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[36](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      62|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-11T12%3A00%3A00-07%3A00..2022-11-15T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-476](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-476), [PR#11109-Pinned Issue](https://github.com/trilinos/Trilinos/issues/11109)|
|2022-11-14|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-13T12%3A00%3A00-07%3A00..2022-11-14T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-13T12%3A00%3A00-07%3A00..2022-11-14T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[38](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      62|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-11T12%3A00%3A00-07%3A00..2022-11-14T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-476](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-476), [PR#11109-Pinned Issue](https://github.com/trilinos/Trilinos/issues/11109)|
|2022-11-10|:warning:|[3](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-09T12%3A00%3A00-07%3A00..2022-11-10T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-09T12%3A00%3A00-07%3A00..2022-11-10T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[38](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      69|:warning:      |[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-04T12%3A00%3A00-07%3A00..2022-11-10T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-502](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-502), [PR#11249 - Pinned Issue](https://github.com/trilinos/Trilinos/issues/11249)|
|2022-11-09|:warning:|[3](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-08T12%3A00%3A00-07%3A00..2022-11-09T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-08T12%3A00%3A00-07%3A00..2022-11-09T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[36](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      68|:x:      |[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-04T12%3A00%3A00-07%3A00..2022-11-09T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-502](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-502), [PR#11249 - Pinned Issue](https://github.com/trilinos/Trilinos/issues/11249)|
|2022-11-08|:warning:|[3](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-07T12%3A00%3A00-07%3A00..2022-11-08T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-07T12%3A00%3A00-07%3A00..2022-11-08T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[35](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      67|:x:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-04T12%3A00%3A00-07%3A00..2022-11-08T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-502](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-502), [PR#11249 - Pinned Issue](https://github.com/trilinos/Trilinos/issues/11249)|
|2022-11-07|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-06T12%3A00%3A00-07%3A00..2022-11-07T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-06T12%3A00%3A00-07%3A00..2022-11-07T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[38](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      68|:x:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-03T12%3A00%3A00-07%3A00..2022-11-07T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-496](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-496), [PR#11234 Pinned Issue](https://github.com/trilinos/Trilinos/issues/11234)|
|2022-11-03|:warning:|[5](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-02T12%3A00%3A00-07%3A00..2022-11-03T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-02T12%3A00%3A00-07%3A00..2022-11-03T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[33](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      62|:x:      |[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-10-28T12%3A00%3A00-07%3A00..2022-11-03T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-494](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-494), [PR#11213-Pinned](https://github.com/trilinos/Trilinos/issues/11213)|
|2022-11-02|:x:      |[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-11-01T12%3A00%3A00-07%3A00..2022-11-02T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-11-01T12%3A00%3A00-07%3A00..2022-11-02T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[35](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+status%3Apending+-label%3A%22AT%3A+WIP%22+)|                      64|:x:      |[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-10-28T12%3A00%3A00-07%3A00..2022-11-02T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-494](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-494), [PR#11213-Pinned](https://github.com/trilinos/Trilinos/issues/11213)|
|2022-11-01|:x:      |[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-10-31T12%3A00%3A00-07%3A00..2022-11-01T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-10-31T12%3A00%3A00-07%3A00..2022-11-01T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[53](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-10-31T12%3A00%3A00-07%3A00..2022-11-01T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                      61|:x:      |[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-10-28T12%3A00%3A00-07%3A00..2022-11-01T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-494](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-494), [PR#11213-Pinned](https://github.com/trilinos/Trilinos/issues/11213)|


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
