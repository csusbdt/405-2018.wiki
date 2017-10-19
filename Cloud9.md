## Introduction

In this course, you will create a single [Cloud9](https://c9.io/) workspace named _cse405_ and use it for all your assignments.  The purpose of this assignment is to get started with this process by creating a workspace and sharing it with the instructor and teaching assistant.

## Create workspace

Your instructor will use your email to send you an invitation to join the _csusb_ team on Cloud9.  The email will have the word _support_ in the subject line.  When you receive this email, follow the link to create a free [Cloud9](http://c9.io/) account. Then do the following.

* Create a new workspace outside of the _csusb_ team with these options:
   * Select the team to "Don't set a team for this workspace."
   * Workspace name: cse405
   * Template: Blank
   * Access: Private
* Open the new workspace you created.
* Click _Share_ in the top right corner.
* Under the _Invite People_ box, invite csusbdt with _RW_ access.  Ask your TA for his or her Cloud 9 id and invite him or her.

You will do all your work in this workspace for the remainder of the course.

## Test environment

__TODO: replace with node.js server__

Create a file named _index.html_ in the workspace.  Add some HTML content to the file. Make sure you save the file when you are done.

In the bottom pane of the Cloud9 window, open a terminal window if one is not already open.  Issue the following command to start the Apache2 webserver.

~~~
apache2 -k start
~~~

In the terminal window, enter the following command to find out the URL of your website.

~~~
echo $C9_HOSTNAME
~~~

Copy the url and use in a new browser tab to visit your website.  Verify that you can view the Web page you created (index.html).

## Submission

Send the instructor an email with a link to your workspace.  Include your name in the email and the text _Cloud9 Assignment_ in the subject line your email.
