Before getting started using git with Trilinos (or any other project that uses git), one should perform a basic setup of git (see [How to Do Version Control with Git in Your CSE Project](https://ideas-productivity.org/wordpress/wp-content/uploads/2016/12/IDEAS-VCHowToVersionControlwithGit-V0.2.pdf), an [IDEAS Productivity "How To" Document](https://ideas-productivity.org/resources/howtos/)):

<a name="minimal_git_settings"/>

**1) Set up minimal Git settings for your account**, including “user.name,” “user.email,” “color.ui,” “push.default,” and “rerere.enabled”:

_Note that if you are working on multiple projects with different Git settings, you can omit the `--global` flag from the following commands to keep them local to Trilinos_

```
git config --global user.name "First M. Last"
git config --global user.email "youremail@someurl.com"
git config --global color.ui true          # Use color in git output to terminal
git config --global push.default tracking  # or 'simple' with git 2.0+
git config --global rerere.enabled 1       # auto resolve of same conflicts on rebase!
```
For example, set up a shell script like [git-config-bartlettra.sh](https://github.com/trilinos/Trilinos/blob/develop/sampleScripts/git-profiles/git-config-bartlettra.sh) and run it on every new machine to set consistent git settings. The first two settings are required. The last three are recommended.

<a name="install_git_helper_scripts"/>

**2) Install Git helper scripts locally** for the Git shell prompt [git-prompt.sh](https://raw.github.com/git/git/master/contrib/completion/git-prompt.sh) and Git tab completion [git-completion.bash](https://raw.github.com/git/git/master/contrib/completion/git-completion.bash), and add them to your shell, for example, setting the following in your `~/.bash_profile` file:

```
source ~/git-prompt.sh
source ~/git-completion.bash
PS1='[\u@\h \W$(__git_ps1 " (%s)")]\$ '
```

These scripts make using git easier, but are not required.

**3) [Pull request workflow for developers](https://github.com/trilinos/Trilinos/wiki/Pull-Request-Workflow)**

(also see [feature-branch/develop/master workflow](VC-%7C-'develop'-'master'-workflow))
