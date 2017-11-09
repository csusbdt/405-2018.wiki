## UNDER CONSTRUCTION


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

## Create a tcp-based chat system

First, create tcp-chat-server.js and tcp-chat-client.js.
Students learn about tcp this way.

## Implement a simple request-response protocol over TCP

Second, create tcp-responder.js and tcp-requester.js to show a
system built on a request-response protocol.
The client sends a single request, prints the response and terminates;
the server continues running.
Add a command SET_MESSAGE that the client sends to the server to set the message that the server
sends to connecting clients.
Add another command GET_MESSAGE.

## HTTP client

Write a program named _csusb_client.js_ that makes a TCP connection to port 80 of the host at _csusb.edu_.
After establishing a connection, the program sends the following message and displays the response message.

~~~
GET / HTTP/1.1
Host: csusb.edu

~~~

Make sure each header line is terminated by a carriage return, line feed sequence 
(byte values 13 and 10, respectively).

After sending this message, print the response message that you receive from the remote host.

## Node.js server

Copy example.js from the [[Hello]] assignment and name it _server.js_ in the tcp folder.

Write a program named _localhost_client.js_ that connects to a running instance of example.js, 
submits the following HTTP request message, and then displays the response message that it receives.

~~~
GET / HTTP/1.1
Host: localhost

~~~

## HTTP server

Implement the SET_MESSAGE/GET_MESSAGE system of tcp-responder.js and tcp-requester.js 
but use the HTTP protocol to do this.
This means you need to include HTTP headers with each message.
Name the files _http_server.js_ and _http_client.js_.
