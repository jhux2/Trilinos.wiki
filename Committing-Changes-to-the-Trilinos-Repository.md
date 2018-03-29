## Committing Changes to Trilinos

As of April 12, 2018, direct commits to the Trilinos GitHub repository are no longer permitted.  We are using a pull request mechanism and requiring code review as part of the process. Pull request and code review (PR/CR) is the project-wide means of getting changes into the Trilinos repository.

### FAQs
- **How do I learn about the Trilinos PR/CR process?** _The PR/CR process is described on this page: https://github.com/trilinos/Trilinos/wiki/Pull-Request-Workflow_
- **How do I get assistance if I am having trouble?** _Create a [GitHub issue](https://github.com/trilinos/Trilinos/issues) and add ```@trilinos/framework``` to your comment text._
- **My team already does code review on a feature branch.  Do we still need to do code review as part of the Trilinos PR?** _Yes. However, the Trilinos CR process can probably be light weight in this situation._
- **My change is very minor.  Do I still need to do code review as part of the Trilinos PR?** _Yes. However, the Trilinos CR process can be light weight in this situation._
- **I submitted my pull request, but it is not being tested. What might be going wrong?** _The most common reason a pull request is not being tested is that it was submitted against a branch other than develop. Other possible reasons include the PR needing a pre-test inspection (for developers who are not part of the Trilinos GitHub organization), or the Autotester tool not having looked at the PR yet due to other running tests._
- **How can I filter autotest emails into a separate folder in Outlook?** _Add a rule testing for   
“ header ‘contains’  ‘X-GitHub-Sender: trilinos-autotester’  “ ._  
