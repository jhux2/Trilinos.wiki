Welcome to the Trilinos Developer Website!

If you're a user, a good place to start is the Trilinos [README](https://github.com/trilinos/Trilinos#documentation) or the [Trilinos Project Homepage](https://trilinos.github.io/).

**NOTICE:** Pull-request testing is now required.  This means direct push access has been eliminated and all submissions must be through pull requests. The Pull-Request testing process and how to control it is detailed in [Pull-Request Testing](Pull-Request-Testing-Interface), and usage of a pull-request workflow is detailed at ['feature'/'develop'/'master' workflow](VC-%7C-'develop'-'master'-workflow).

**WARNING:** If you don't seem to be getting all of your notification emails from GitHub for updated Issues, etc., then have a look at the [GitHub Notification](GitHub-Notifications) page to see what you can do about that.

<!-- start -->

# Trilinos Status Table

*NOTE* - The metrics in the table below are a snapshot of the Pull Requests state as of 12:00pm (noon) for each row.  Links provide the current state of that search, which may differ from the 12:00pm (noon) search. 


|   Date   |    PR Status     |                                                               Number of PRs Merged                                                               |                                                                        Number of Failed PRs                                                                         |                                                                    Number of PRs Waiting for Build & Test                                                                     |Total Numbr of Open PRs|    MM Status     |                                                        Number of Successful Master Merges                                                        |                                 Jira Ticket #                                  |
|----------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------:|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
|2022-09-22|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-21T12%3A00%3A00-07%3A00..2022-09-22T12%3A00%3A00-07%3A00+base%3Adevelop)|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-09-21T12%3A00%3A00-07%3A00..2022-09-22T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[10](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-09-21T12%3A00%3A00-07%3A00..2022-09-22T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                     61|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-21T12%3A00%3A00-07%3A00..2022-09-22T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-459](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-459)|
|2022-09-21|:white_check_mark:|[3](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-20T12%3A00%3A00-07%3A00..2022-09-21T12%3A00%3A00-07%3A00+base%3Adevelop)|[2](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-09-20T12%3A00%3A00-07%3A00..2022-09-21T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[4](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-09-20T12%3A00%3A00-07%3A00..2022-09-21T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                     55|:white_check_mark:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-20T12%3A00%3A00-07%3A00..2022-09-21T12%3A00%3A00-07%3A00+base%3Amaster+)|[ ]( )|
|2022-09-20|:white_check_mark:|[5](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-19T12%3A00%3A00-07%3A00..2022-09-20T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-09-19T12%3A00%3A00-07%3A00..2022-09-20T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[4](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-09-19T12%3A00%3A00-07%3A00..2022-09-20T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                     57|:white_check_mark:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-19T12%3A00%3A00-07%3A00..2022-09-20T12%3A00%3A00-07%3A00+base%3Amaster+)|[ ]()|
|2022-09-19|:warning:|[5](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-19T12%3A00%3A00-07%3A00..2022-09-20T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-09-19T12%3A00%3A00-07%3A00..2022-09-20T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-09-19T12%3A00%3A00-07%3A00..2022-09-20T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                     58|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-19T12%3A00%3A00-07%3A00..2022-09-20T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-432](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-432)|
|2022-09-15|:white_check_mark:|[8](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-14T12%3A00%3A00-07%3A00..2022-09-15T12%3A00%3A00-07%3A00+base%3Adevelop)|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-09-14T12%3A00%3A00-07%3A00..2022-09-15T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[7](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-09-14T12%3A00%3A00-07%3A00..2022-09-15T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                     65|:white_check_mark:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-14T12%3A00%3A00-07%3A00..2022-09-15T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-452](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-452)|
|2022-09-14|:white_check_mark:|[6](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-13T12%3A00%3A00-07%3A00..2022-09-14T12%3A00%3A00-07%3A00+base%3Adevelop)|[4](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-09-13T12%3A00%3A00-07%3A00..2022-09-14T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[8](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-09-13T12%3A00%3A00-07%3A00..2022-09-14T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                     72|:white_check_mark:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-13T12%3A00%3A00-07%3A00..2022-09-14T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-452](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-452)|
|2022-09-13|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-12T12%3A00%3A00-07%3A00..2022-09-13T12%3A00%3A00-07%3A00+base%3Adevelop)|[6](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-09-12T12%3A00%3A00-07%3A00..2022-09-13T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[9](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-09-12T12%3A00%3A00-07%3A00..2022-09-13T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                     76|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-12T12%3A00%3A00-07%3A00..2022-09-13T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-452](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-452)|
|2022-09-12|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-11T12%3A00%3A00-07%3A00..2022-09-12T12%3A00%3A00-07%3A00+base%3Adevelop)|[5](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-09-11T12%3A00%3A00-07%3A00..2022-09-12T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[8](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-09-11T12%3A00%3A00-07%3A00..2022-09-12T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                     74|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-11T12%3A00%3A00-07%3A00..2022-09-12T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-452](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-452)|
|2022-09-09|:warning:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-08T12%3A00%3A00-07%3A00..2022-09-09T12%3A00%3A00-07%3A00+base%3Adevelop)|[6](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+updated%3A2022-09-08T12%3A00%3A00-07%3A00..2022-09-09T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Afailure+)|[4](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+updated%3A2022-09-08T12%3A00%3A00-07%3A00..2022-09-09T12%3A00%3A00-07%3A00+base%3Adevelop+status%3Apending+)|                     72|:warning:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2022-09-08T12%3A00%3A00-07%3A00..2022-09-09T12%3A00%3A00-07%3A00+base%3Amaster+)|[TrilFrame-452](https://sems-atlassian-son.sandia.gov/jira/browse/TRILFRAME-452)|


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
