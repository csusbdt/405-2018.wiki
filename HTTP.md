## Overview

The purpose of this assignment is to become more familiar with TCP sockets
and the Hypertext Transport Protocol (HTTP).

## Assignment folder

Create a folder named _http_ in your repository for work on this assignment.
When you are done the assignment, this folder should contain the following files.

* server.js
* google_client.js
* localhost_client.js

## Reading

* TCP
* HTTP

## Exercise 1

Write a program named _google_client.js_ that makes a TCP connection to port 80 of the host at _csusb.edu_.
After establishing a connection, the program sends the following message and then disconnects.

~~~
GET / HTTP/1.1
Host: csusb.edu

~~~

Make sure each header line is terminated by a character return, line feed sequence 
(byte values 13 and 10, respectively).

After sending this message, print the response message that you receive from the remote host.


## Exercise 2

Copy example.js from the [[Hello]] assignment and name it _server.js_ in the tcp folder.

Write a program named _localhost_client.js_ that connects to a socket on the localhost,
submits the following HTTP request message and then prints the response message that it receives from the server.

~~~
GET / HTTP/1.1
Host: localhost

~~~

