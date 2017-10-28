## Overview
When we create Node.js applications, it's important to learn how an application acts as a TCP or Transport Control Protocol server. In this lab, you will learn how to use the net module to create a TCP server in a Node application, taking advantage of the built-in core module called _[the net module](https://nodejs.org/api/net.html)_.

## Assignment
Using _[the net module](https://nodejs.org/api/net.html)_ implement a simple chatting application with TCP/IP, which has following events.
* Inform every chatroom member when any new client joins.
* Once member types a message and hits enter then broadcast message to all chatroom members except sender.
* Inform every chatroom member when any member drops.

