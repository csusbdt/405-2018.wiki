## 🔍 Overview
When we create Node.js applications, it's important to learn how an application acts as a TCP or Transport Control Protocol server. In this lab, you will learn how to use the net module to create a TCP server in a Node application, taking advantage of the built-in core module called _[the net module](https://nodejs.org/api/net.html)_.

## 📝 Assignment
Using _[the net module](https://nodejs.org/api/net.html)_ implement a simple chat application with TCP/IP, which has the following functionality.
* Inform every chatroom member when any new member joins.
* Once a member types a message and hits enter, broadcast the message to all chatroom members except sender.
* Inform every chatroom member when any member drops.

## 📖 Instructions
You need to create a single file _server.js_ which can handle all the above events.

### 💡 Hints

⏳ Take time to study these API methods. These methods are sufficient to implement a simple chat application.  Look at the following documentation links in particular.

* 💻 [CreateServer](https://nodejs.org/api/net.html#net_net_createserver_options_connectionlistener)
* ⚡️ [Socket Events](https://nodejs.org/api/net.html#net_class_net_socket)
e.g. _data, end_ etc.

Use a Javascript object as a dictionary to store connected members. Add and remove members using socket events accordingly.

Create a broadcast function with input parameters `sender` and `message`.  When invoked, the function sends the message to all clients except the sender.
