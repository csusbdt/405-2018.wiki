## Overview

<a href="http://nodejs.org/">Node.js</a> is a Javascript-based framework for building network applications such as Web applications.
<a href="http://c9.io/">Cloud9</a> is an execution environment that supports Web application development using Node.js as well as other frameworks.
This course will show you how to build Web applications with Node.js using Cloud9 as a platform.
The purpose of this assignment is to get started with this process by creating a workspace and sharing it with the instructor and teaching assistant.

## Create workspace

You will create a single [Cloud9](https://c9.io/) workspace named _cse405_ and use it for all your assignments.

Your instructor will use your email to send you an invitation to join the _csusb_ team on Cloud9.  The email will have the word _support_ in the subject line.  When you receive this email, follow the link to create a free Cloud9 account. Then do the following.

* Create a new workspace with the following options:
   * Team: _Don't set a team for this workspace._
   * Workspace name: _cse405_
   * Template: _Blank_
   * Access: _Private_
* Open the new workspace you created.
* Click _Share_ in the top right corner.
   * Under the _Invite People_ box, invite __csusbdt__ with RW access.
   * Ask your TA for his or her Cloud 9 id and invite him or her.

You will do all your work in this workspace for the remainder of the course.

<h2>Assignment folder</h2>

<p>
In your workspace, create a folder named <em>hello</em> to store the results of your work on this assignment.
When you are finished with this assignment, this folder should contain the following file.
</p>

<ul>
<li>hello.js</li>
</ul>

<h2>Read</h2>

<p>
Read <a href="http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol">Wikipedia's entry on HTTP</a>. 
</p>

> Having a thorough knowledge of HTTP is essential for most software developers and system administrators.

<p>
Become familiar with the <a href="http://nodejs.org/documentation/">Nodejs documentation</a>.
</p>

<h2>Create and test your first server</h2>

<p>
Read <a href="http://nodejs.org/api/synopsis.html">the Synopsis page</a>
and do the experiment described in it.
</p>

You should use Cloud 9 environment variables for port number and IP address as follows.

* For port number, use __process.env.PORT__
* For IP Address, use __process.env.IP__

Change the message in hello.js from <em>Hello World</em> 
to <em>Goodbye World</em> and then test your modifications.

