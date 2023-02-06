Welcome to the Trilinos Developer Website!

**If you're a user, a good place to start is the Trilinos [README](https://github.com/trilinos/Trilinos#documentation) or the [Trilinos Project Homepage](https://trilinos.github.io/).**

**NOTICE:** Pull-request testing is now required.  This means direct push access has been eliminated and all submissions must be through pull requests. The Pull-Request testing process and how to control it is detailed in [Pull-Request Testing](Pull-Request-Testing-Interface), and usage of a pull-request workflow is detailed at ['feature'/'develop'/'master' workflow](VC-%7C-'develop'-'master'-workflow).

**WARNING:** If you don't seem to be getting all of your notification emails from GitHub for updated Issues, etc., then have a look at the [GitHub Notification](GitHub-Notifications) page to see what you can do about that.

<!-- start -->

# Trilinos Status Table

*NOTE* - The metrics in the table below are a snapshot of the Pull Requests state as of 12:00pm (noon) for each row.  Links provide the current state of that search, which may differ from the 12:00pm (noon) search. 

|   Date   |    PR Status     |                                                        PRs Merged (Past 24 Hrs from 12pm)                                                        |                                              WIP PRs (@ 12pm)                                              |                                                 Review-Required PRs (@ 12pm)                                                 |                                                     Change-Requested PRs (@ 12pm)                                                     |                                                          Review-Approved PRs (@ 12pm)                                                          |                                                             Failed PRs (@ 12pm)                                                              |            Total Open PRs (@ 12pm)             |    MM Status     |                                                      Master Merges (Past 24 hrs from 12pm)                                                       |                                 Jira Ticket #                                  |
|----------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
|2023-02-06|:white_check_mark:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-02-05T12%3A00%3A00-07%3A00..2023-02-06T12%3A00%3A00-07%3A00+base%3Adevelop)|[23](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+label%3A%22AT%3A+WIP%22)|[23](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Arequired+-label%3A%22AT%3A+WIP%22)|[5](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Achanges-requested+-label%3A%22AT%3A+WIP%22)|[1](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+-status%3Afailure+-label%3A%22AT%3A+WIP%22)|[7](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+status%3Afailure+-label%3A%22AT%3A+WIP%22)|[61](https://github.com/trilinos/Trilinos/pulls)|:white_check_mark:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-02-03T12%3A00%3A00-07%3A00..2023-02-06T12%3A00%3A00-07%3A00+base%3Amaster+)|[]()|
|2023-02-02|:x:      |[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-02-01T12%3A00%3A00-07%3A00..2023-02-02T12%3A00%3A00-07%3A00+base%3Adevelop)|[23](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+label%3A%22AT%3A+WIP%22)|[24](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Arequired+-label%3A%22AT%3A+WIP%22)|[5](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Achanges-requested+-label%3A%22AT%3A+WIP%22)|[3](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+-status%3Afailure+-label%3A%22AT%3A+WIP%22)|[7](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+status%3Afailure+-label%3A%22AT%3A+WIP%22)|[64](https://github.com/trilinos/Trilinos/pulls)|:white_check_mark:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-01-27T12%3A00%3A00-07%3A00..2023-02-02T12%3A00%3A00-07%3A00+base%3Amaster+)|[PR-11516](https://github.com/trilinos/Trilinos/pull/11516), [HD-243](https://sems-atlassian-son.sandia.gov/jira/projects/TRILINOSHD/queues/custom/122/TRILINOSHD-243)|
|2023-02-01|:white_check_mark:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-01-31T12%3A00%3A00-07%3A00..2023-02-01T12%3A00%3A00-07%3A00+base%3Adevelop)|[23](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+label%3A%22AT%3A+WIP%22)|[25](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Arequired+-label%3A%22AT%3A+WIP%22)|[5](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Achanges-requested+-label%3A%22AT%3A+WIP%22)|[1](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+-status%3Afailure+-label%3A%22AT%3A+WIP%22)|[5](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+status%3Afailure+-label%3A%22AT%3A+WIP%22)|[61](https://github.com/trilinos/Trilinos/pulls)|:white_check_mark:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-01-27T12%3A00%3A00-07%3A00..2023-02-01T12%3A00%3A00-07%3A00+base%3Amaster+)|[]()|
|2023-01-31|:white_check_mark:|[3](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-01-30T12%3A00%3A00-07%3A00..2023-01-31T12%3A00%3A00-07%3A00+base%3Adevelop)|[23](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+label%3A%22AT%3A+WIP%22)|[24](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Arequired+-label%3A%22AT%3A+WIP%22)|[5](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Achanges-requested+-label%3A%22AT%3A+WIP%22)|[2](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+-status%3Afailure+-label%3A%22AT%3A+WIP%22)|[4](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+status%3Afailure+-label%3A%22AT%3A+WIP%22)|[60](https://github.com/trilinos/Trilinos/pulls)|:white_check_mark:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-01-27T12%3A00%3A00-07%3A00..2023-01-31T12%3A00%3A00-07%3A00+base%3Amaster+)|[]()|
|2023-01-30|:white_check_mark:|[0](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-01-29T12%3A00%3A00-07%3A00..2023-01-30T12%3A00%3A00-07%3A00+base%3Adevelop)|[22](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+label%3A%22AT%3A+WIP%22)|[21](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Arequired+-label%3A%22AT%3A+WIP%22)|[5](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Achanges-requested+-label%3A%22AT%3A+WIP%22)|[3](https://github.com/trilinos/Trilinos/pulls?q=+is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+-status%3Afailure+-label%3A%22AT%3A+WIP%22)|[4](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+is%3Aopen+base%3Adevelop+review%3Aapproved+status%3Afailure+-label%3A%22AT%3A+WIP%22)|[57](https://github.com/trilinos/Trilinos/pulls)|:white_check_mark:|[1](https://github.com/trilinos/Trilinos/pulls?q=is%3Apr+merged%3A2023-01-27T12%3A00%3A00-07%3A00..2023-01-30T12%3A00%3A00-07%3A00+base%3Amaster+)|[]()|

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
