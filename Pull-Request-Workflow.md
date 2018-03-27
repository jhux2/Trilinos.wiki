The standard [GitHub pull request process](https://help.github.com/articles/creating-a-pull-request-from-a-fork/) can be used to submit a Trilinos pull request. The [Trilinos Pull Request Testing page](https://github.com/trilinos/Trilinos/wiki/Pull-Request-Testing-Interface) describes what a developer can expect when submitting a pull request and a few special labels that can be applied to pull requests to achieve desired behavior. 

There are multiple effective workflows that can be used to submit Pull Requests. The workflow described below assumes that a developer simply wants to make some changes to the Trilinos/develop branch and is not already working on a topic or other branch.

<details><summary>1. Fork Setup (one time only)</summary>

<p>

Create a personal fork of Trilinos on GitHub. Go to [the Trilinos repository page on GitHub](https://github.com/trilinos/Trilinos) and click on "Fork" near the upper right corner of the screen.
</p>
</details>

<details><summary>2. Cloning the fork and setting the remotes (one time only)</summary>

<p>

* git clone git@github.com:<your_github_username>/Trilinos.git Trilinos.fork 
* cd Trilinos.fork/ 
* git remote add upstream git@github.com:trilinos/Trilinos 
</p>
</details>

<details><summary>3. Update fork from main repository</summary>

<p>

* git fetch upstream
* git checkout develop
* git pull upstream develop
* git push

("develop" in the above commands can be replaced with the name of another branch to update that branch.)
</p>
</details>

<details><summary>4. Branch ...</summary>

<p>

under construction

</p>
</details>

<details><summary>5. ...</summary>

<p>

</p>
</details>