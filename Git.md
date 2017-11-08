# TODO

* Provide id for gitLab, github and bitbucket.
* Have students create folder and push.

## Overview

In this course you will maintain your work in a remote Git repository
that the instructor and teaching assistant (TA) can access but is otherwise private.
The instructor or TA will evaluate the work you submit through this remote repository.
The purpose of this assignment is to get started with this process.

Each time you complete an assignment,
you should commit your work into a local repository,
push changes to the remote repository, then send an email to the instructor and TA
with the URL of your remote repository.

In addition to pushing changes into your remote repository at the end of an assignment,
you can also push changes at any point prior to completion of your work.
This lets your remote repository serve as a backup of your work.
It also allows you to easily work from multiple computers by synchronizing 
your local repositories with your remote repository.

## Install Git

If you are working on a lab computer, git is already installed
but you will need to configure it as explained below.

To install Git on Mac OS X and Windows, download the Git installer
from [the Git website](http://git-scm.com/) and install.
To install Git on Linux, use your package manager or whatever
process you prefer to install Git.

> __IMPORTANT: if you are working under Windows, then you should run 
the commands described in this document using the Git Bash shell
and not the command prompt that is built into Windows.__

Under OS X and Linux, you should run git commands in a normal terminal window.

## Find or generate an SSH public-private key pair

Git uses ssh to authenticate and encrypt interactions with the remote repository.
For this reason, you may need to do some configuration in order to get git working correctly
in your environment.

Look in your home folder for a hidden folder named _.ssh._
Make sure that the tool you are using displays hidden folders.
Under OS X and Linux, the following command will show the contents
of your home directory including the hidden files and folders.
This command will also work in Git Bash on Windows.

    ls -a ~

The _ls_ command lists the contents of a folder (also called a directory).
The _-a_ argument means list all the contents, including the hidden
files and folders.  The tilda character '~' refers to your home folder.

If you do not find a .ssh folder, then run the following command
to generate a public-private key pair, which will also create the
.ssh folder to contain them.
__Do NOT enter a passphrase__ for this command;
just press enter when asked for one (which it does several times).
Also, _accept the default file name and location_.
Replace "Your name" with your name.

    ssh-keygen -t rsa -C "Your name"

After running this command, a folder named <em>.ssh</em> should exist
and contain public and private key files.
You can display the contents of the public key file with the <em>cat</em> command
as follows.

    cat ~/.ssh/id_rsa.pub

Your private key is stored in the following location.

    ~/.ssh/id_rsa

You can distribute your public key, but keep your private key secret.
Other systems will use your public key to create a
cryptographic challenge that only the holder of the private key can solve.
This is called asymmetric key encryption and is the foundation for
secure communication on the Internet.

If you do have a .ssh folder, but it does not contain file id_rsa.pub,
then you should run the ssh-keygen command given above to generate
a public-private key pair.

__If you are working under Linux ...__

If you are working under Linux, then run
_ssh-add_ to load your keys into the SSH agent.

    ssh-add

You normally only need to do this once on your system.

__If you are working under OS X ...__

If you are using Xcode, you may need to disable source control 
so that Xcode doesn't interfere with the repository.
To disable source control in Xcode, do the following.

- Open Xcode
- From the menu, select Xcode ... Preferences ...
- Select the Source Control tab.
- Make sure Enable Source Control is unchecked.

## Configure Git with your name and email

Before committing your work to your remote repository,
run the following commands to set your name and email.
Use your real name so we can recognize you more easily.

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

Run these commands immediately;
you do not need to wait for your remote repository to be created.

You only need to do the above once for each computer you work on.

## Create private remote repository

To create a remote repository, you will need an account with a service provider
such as GitLab, Bitbucket or GitHub.
You can not create a private repository with GitHub unless you pay a fee.
To avoid this fee, you can chose between Bitbucket, GitLab or other service provider
with free accounts.

> __Idea:__ setup a Git server on a Raspberry Pi in your home
and configure your router to channel port 22 connects to it.

After creating an account,
follow instructions to create and use a repository for this course.

## Configure Git service provider with your public key

You need to associate your ssh public key to your account with the Git service provider.
The service provider will use this public key to authenticate you 
when you issue Git commands that interact with the remote repository.
The public key can be found in _~/.ssh/id_rsa.pub_.

Under OS X and Linux, you can see the contents of the public key file
by using the cat command as follows.

    cat ~/.ssh/id_rsa.pub

Under OS X, you can copy the contents of id_ras.pub into the clipboard as follows.

    cat ~/.ssh/id_rsa.pub | pbcopy

Under Windows, you can copy the contents of the public key file
with the following command.

    clip < id_rsa.pub

The file will look something like the following.

````
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDymdGr+QUAhvClI/7c8+ulzSxEH783b9tatMlB4ou53YgOTYrsJEN2rLilpgPeM6pxHt3EtD5aVO8boklZmzpwy/eDHSq8Dxzdhv+lxzv8KmRm8wX7vkBgezrQHoBcjWDyiztH/2MoE5uL42yT3goGPBXsbx/rq0QrwUxnzqNMjJ0R2HsWqF5VV/t0G0mJfgZVuCVBokSMmmuKof1KtUk+R0zTlxCMUhc7EMWf39gVXc6+JWJJqthV71VY8mX4y0CSsNa0/ILMIlyUV7kd4OLPi7qwjAlA292tsh+n3McaQAwWIuKJmO6gIq5rAvDsiIXbKQGaoVd4Sb6ABUuMgVo9 turner@turner-retina.home
````

Use your service provider's website to associate your public key with your account.

## PROBLEM: Agent admitted failure to sign using the key

If you are working under Linux and receive the message
_Agent admitted failure to sign using the key_, then try running
ssh-add to load your keys into the SSH agent.

    ssh-add

## Multiple computers

If you want to interact with git from more than one machine,
you need to associate with your account the ssh public keys key for each computer
you plan to work from.

If you use multiple computers,
adhere to the following 2 rules
to avoid synchronization problems.

- When you start a work session, pull from your remote repository.
- When you end a work session, push to your remote repository.

## Learn Git

In addition to setting up Git on your system,
you will also need to learn how to use it.
You can either go through a tutorial or read the 
[documentation for Git](http://git-scm.com/doc)
or the [Git book](http://git-scm.com/book).

[TryGit](http://try.github.io/levels/1/challenges/1) is an example of a free Git tutorial.

Also, I found that [Chapter 9 on Git Internals](http://git-scm.com/book/en/Git-Internals)
provides essential concepts and details needed to fully understand Git.

## How to submit this assignment

In your repository, you should maintain a separate folder for each assignment.
For this assignment, name this folder __git__ and put a text file in it that 
includes the phrase "Hello, World!"  Name the file README.txt.

Add and commit your changes to your local repository and then push changes to your remote repository.

Send an email to the instructor and teaching assistant with __405 Git Assignment__ in the subject line.
In the email, include your name and the clone command needed to retrieve your remote repository.
Here is an example of what a Git clone command looks like:

~~~
git clone git@gitlab.com:csusbdt/405.git
~~~

The above command creates a folder named _405_ and populates it with project files
that match your last commit.  Also in the _405_ folder will be a subfolder named _.git_,
which contains a local version of the repository.
