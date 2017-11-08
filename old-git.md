## Overview

In this course you will maintain your work in a Git repository.
The instructor will create a remote Git repository for you.
You will clone this repository and maintain your course assignments in it.
The instructor will evaluate the work you submit through this remote repository.

The purpose of this assignment is for you to set up Git in your development environment and
learn how to use it.

In order for your instructor to set up a private remote repository for you,
you need to send to your instructor the public key that your Git client
program uses when connecting to remote hosts.
After you send this, your instructor will create an empty
remote repository for you to clone.

Your instructor will also send you a username to
connect to this repository.
After you receive the username, you will be able
to clone the remote repository and use this to submit your work.

The command you will use to clone your repository will
look something like the following, with _username_
replaced by the username your instructor emails to you.

    git clone username@web2.ias.csusb.edu:201.git

Each time you complete an assignment,
you should commit your work into a local repository
and then push changes to the remote repository.

You can also push changes to your source code at any point
prior to completion of your work.
This lets your remote repository serve as a backup
of your work.  It also allows you to easily work from
multiple computers by synchronizing your local repositories with
your remote repository.

## Install Git

If you are working on a lab computer, git is already installed,
so there is nothing to install
(but you will need to configure as explained below.

To install Git on Mac OS X and Windows, download the Git installer
from [the Git website](http://git-scm.com/) and install.

> __IMPORTANT: if you are working under Windows, then you should run 
the commands described in this document using the Git Bash shell
and not the command prompt that is built into Windows.__

Under OS X and Linux, you should run git commands in a normal terminal window.

## Find or generate an SSH public-private key pair

Look in your home folder for a hidden folder named _.ssh._
Make sure that the tool you are using displays hidden folders.
Under OS X and Linux, the following command will show the contents
of your home directory including the hidden files and folders.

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

## If you are working under Linux ...

If you are working under Linux, then run
_ssh-add_ to load your keys into the SSH agent.

    ssh-add

You normally only need to do this once on your system.

## If you are working under OS X ...

If you are using Xcode, you may need to disable source control 
so that Xcode doesn't interfere with the repository.
To disable source control in Xcode, do the following.

- Open Xcode
- From the menu, select Xcode ... Preferences ...
- Select the Source Control tab.
- Make sure Enable Source Control is unchecked.

## Send your public key to the instructor

Send a copy of the contents of _.ssh/id_rsa.pub_ to the isntructor.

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

Copy your public key and paste it into and email that you send to the instructor.
Include your name in the email.

## PROBLEM: Agent admitted failure to sign using the key

If you are working under Linux and receive the message
_Agent admitted failure to sign using the key_, then try running
ssh-add to load your keys into the SSH agent.

    ssh-add

## Multiple computers

If you want to interact with git from more than one machine,
you need to give your instructor the public key for each computer
you plan to work from.

If you use multiple computers,
adhere to the following 2 rules
to avoid synchronization problems.

- When you start a work session, pull from your remote repository.
- When you end a work session, push to your remote repository.

## Configure Git with your name and email

Before committing your work to your remote repository,
run the following commands to set your name and email.
Use your real name so your instructor can recognize you more easily.

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

Run these commands immediately;
you do not need to wait for your remote repository to be created.

You only need to do the above once for each computer you work on.

## Learn Git

In addition to setting up Git on your system,
you will also need to learn how to use it.
While you are waiting for your instructor to create your repository,
you should complete the
[TryGit](http://try.github.io/levels/1/challenges/1) tutorial.
After this, familiarize yourself with
[the documentation for Git](http://git-scm.com/doc)
and [the Git book](http://git-scm.com/book).
After reading a few chapters of the Git book, carefully read 
[Chapter 9 on Git Internals](http://git-scm.com/book/en/Git-Internals).
The Git Internals chapter provides essential concepts
and details needed to fully understand Git.
