### Introduction

There are several ways to contribute to a project with Git.  Since most of the current collaborators on this project are "newbies" to Git, the purpose of this Wiki is to prevent "wild west" code slinging by setting some guidelines for workflow.  It provides the steps necessary to get up and running with a CFAST repository on your local machine. These are guidelines, not laws, and there are certainly other ways to accomplish the same tasks.  Notes describing how to perform specific tasks using Git are given [here](https://github.com/firemodels/fds/wiki/Git-Notes:-Miscellaneous-Features).

The Git guru is Scott Chacon.  Here is a link to his [Pro Git book](https://git-scm.com/book/en/v2). Chapter 2 on Git basics and chapter 3 on branching are especially useful.  And here is a link to his long [YouTube video Introduction to Git](https://www.youtube.com/watch?v=ZDR433b0HJY).  There is a ton of information here.  The step-by-step instructions below are meant to distill most of this down to a workflow we can all follow.  Let us know if something does not work right.

### Getting Started

#### Install Git on your local machine
Mac and Linux users will likely already have Git installed.  To confirm this, open a terminal and type
```
$ git --version
git version 2.4.0
```
To install Git for Windows go [here](https://git-scm.com/download/win).

#### Install Unix Command line tools on your local machine (Windows only)
In this wiki, I assume you'll be setting your repos up on a Windows machine.  The CFAST scripts depend on a number of Unix commands.  You'll need to install software for (at least) the following Unix commands on your machine:
```
cat.exe
curl.exe
cut.exe
gawk.exe
grep.exe
head.exe
make.exe
sed.exe
tail.exe
wc.exe
```
To install Unix commands for Windows go [here](http://gnuwin32.sourceforge.net). These don't have to be in a particular location, just somewhere in your path so that they are accessible from the command line.

#### Create a GitHub account
If you do not already have one, create a [GitHub](https://github.com/) account.

#### Do some local configuration
You will need to set your Git configuration so that the remote server knows who you are when you are pushing.
```
$ git config --global user.name "John Doe"            # need not be GitHub username
$ git config --global user.email john.doe@example.com # same as GitHub account
$ git config --global color.ui true
```

#### Fork repos from firemodels

Go to the [firemodels](https://github.com/firemodels) organization GitHub page.  For each project you want to work with, fork the corresponding repo(s) over to *your* GitHub account by clicking the fork icon on the upper right.  Note that for CFAST you will need four repos: [cfast](https://github.com/firemodels/cfast), [exp](https://github.com/firemodels/exp), [smv](https://github.com/firemodels/smv), and [bot](https://github.com/firemodels/bot). You will now have copies of the repos in \<username\>/\<repo\> on GitHub.  

#### Clone the forked repos
The repo you will work from is now in your space on GitHub. To get this repo to your computer you need to clone it.  There are a few ways to do this.  For example, see the "Clone to Desktop" and "Download Zip" buttons to the right side of your project page.  Here I will use the command line HTTPS clone in Windows as an example.  Commands on Unix machines will be a bit different.  Note that to clone using HTTPS, you will need to create a personal access token.  Go to your Settings >> Personal access tokens.  You will use this as your password when making your first push.

Note that if you decide to use the SSH clone, you need to have an SSH key enabled for your computer.  Under the personal profile tab on the GitHub page, go to Settings >> SSH keys and follow the instructions. On a Windows-based computer you can use the instructions found on the [Two Factor Authentication Wiki](https://github.com/firemodels/fds/wiki/Two-Factor-Authentication).

**IMPORTANT: Repo names cannot be changed because many relative paths are hardwired into the scripts in the project.** 

Therefore, we recommend you create a directory to put all your forked repositories.  Below I will assume you have created a folder called "FireModels_fork" to hold all the Fire Models repos.

To clone the repo, open a terminal and cd to FireModels_fork. In Windows, I find the Git Command Prompt, created by the Git for Windows install to work best.  In the command window type the following:

```
> git clone https://github.com/yourusername/bot.git bot
...
> cd bot\Scripts
...
setup_repos.bat -c
...
```
Where "yourusername" is your GitHub user name. The "-c" options clones only the repos required for CFAST.

Now, let's see what you've got.  Change directories into your repository directory and list your local branches.
```
> cd cfast
> git branch
* master
```
What this tells you is that your local fds repo has one branch "master" and that this is the branch you are currently on (*).

Now the confusing bit: how does your local master branch stay up-to-date with the firemodels/cfast master branch?  We have to do one more thing: add an upstream tracking branch to pull from.

### Staying up-to-date with the central repo

First, check your remote state. You should see no "upstream" repositories.  The only remote repo you should see is origin.
```
> git remote -v
origin	https:github.com:username/cfast.git (fetch)
origin	https:github.com:usernamecfast.git (push)
```
If you see "upstream" repos in addition to origin, then you need to remove them.
```
> git remote rm <repo-name>
```

Add tracking for firemodels/cfast.  Here we will go ahead and name our "upstream" repo "firemodels".
```
> git remote add firemodels git://github.com/firemodels/cfast.git
> git fetch firemodels
remote: Counting objects: 6, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 6 (delta 4), reused 5 (delta 3), pack-reused 0
Unpacking objects: 100% (6/6), done.
From git://github.com/firemodels/cfast
 * [new branch]      master -> firemodels/master
```

```
$ git remote -v
firemodels	git://github.com/firemodels/cfast.git (fetch)
firemodels	git://github.com/firemodels/cfast.git (push)
origin	git@github.com:rmcdermo/cfast.git (fetch)
origin	git@github.com:rmcdermo/cfast.git (push)
```

Now look at your branches.
```
> git branch -a
* master
  remotes/firemodels/master
  remotes/firemodels/nist-pages
  remotes/origin/HEAD -> origin/development
  remotes/origin/development
```
remotes/firemodels are the branches from the firemodels/fds repo.  remotes/origin are the branches in *your* GitHub repo.  We will see how to merge these later (via pull requests). master is your LOCAL branch.

### Updating your repository

To get all the changes committed by other project members to the central repo, do the following:
```
> git remote update
Fetching origin
Fetching firemodels
> git checkout master              # make sure you are in your master branch
> git diff firemodels/master       # see what is different in your development branch
> git merge firemodels/master      # merge any changes from the central repo
From https://github.com/firemodels/cfast
 * branch            master -> FETCH_HEAD
Already up-to-date.
```
Your LOCAL repo will now have changes made to firemodels/cfast.  However, your GitHub repo will still be behind.  You need to push the changes up to GitHub.
```
$ git push origin master
```

### Summary

Here is the gist of what you need to do:

1. Fork the firemodels/cfast repo
2. Checkout the master branch
3. Setup the remote upstream repo (firemodels)
4. Make changes in your local repo
5. Stage your changes (git add)
6. Commit your changes
7. Push your changes to your GitHub repo (origin)