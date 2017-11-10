## Overview

The purpose of this assignment is to better understand [events in Node.js](https://nodejs.org/api/events.html).

Events in server-side Node.js are different than events in client-side Web pages, which you also need to learn about, but are not covered in this assignment.

## Assignment folder

Create a directory named _events_ in your repository to hold the work for this assignment. When you complete this assignment, the contents of this folder will be the following.

* test_instanceof.js
* test_domain.js
* main.js

## EventEmitter

In Node.js, objects that emit events are instances of EventEmitter. Node's HTTP server is an example of an event emitter. You can see this from the following code.

~~~~
var http = require('http');
var EventEmitter = require('events').EventEmitter;
var server = http.createServer();
console.log(server instanceof EventEmitter);
~~~~

Place the above code in a file named test_instanceof.js and run it to verify that it prints true. Modify the code so that it follows the pattern presented in the assert assignment. The program should simply print _All tests passed_ when it runs. Use strict equality === in your assert statements.

The next bit of code shows how to register an event listener function with a server object created by http.createServer().

~~~~
function requestListener(req, res) {
  console.log('Handling request for ' + req.url);
  res.end('hello');
}

server.on('request', requestListener);
~~~~

The first argument in the `on` function is the name of an event and the second argument is a reference to a function that is called when the event occurs. In our case, the event we listen for is called _request_, which occurs when a browser makes a TCP connection to the port the server is listening to and sends an HTTP request message.

The request event listener function takes 2 arguments: a request object _req_ and a response object _res_. The request object is used to read the HTTP message data sent by the browser to the server and the response object is used to construct an HTTP response message to send from the server to the browser.

There is one more thing we need to do to get a running server: tell the server to listen to a port. Add the following line to do this.

    server.listen(5000);

Assemble the above code snippets into a complete server. Place the code in a file named _main.js_. Omit the assertion that _server_ is an instance of _EventEmitter_. Run the code and go to [[http://localhost:5000]] with a browser to test.

Your browser may send 2 requests, one for `/` and the other for `/favicon.ico`. Browsers use the favicon image as a graphical icon to represent the site.  This is important for a commercial website; but to keep our examples simple, we will ignore these requests.

Replace your request handling function with the following code.

~~~~
function requestListener(req, res) {
  console.log('Handling request for ' + req.url);
  if (req.url === '/') {
    res.end('hello');
  } else {
    res.writeHead(404);
    res.end('Not found.');
  }
}
~~~~

The above code returns the hello string only for requests for the root resource, which is named by a single slash in the url component of the HTTP request message. For all other requests, the code returns a machine readable status code of 404 and a human readable message in the body of the response message explaining that the resource was _not found_.

Note that the default status code that Node.js will return is 200. That's the reason we didn't specify this when returning the hello string. We could have written the code as follows to be more explicit.

    res.writeHead(200);
    res.end('hello');

## Anonymous functions

In Javascript, functions are objects and are commonly treated as such, especially in the form of callback functions passed into other functions as arguments.

When you read documentation and look at code samples, you will also commonly see unnamed functions used directly in code where they are defined. Because they are defined without a name, they are called anonymous functions.

Anonymous functions are named by the functions that take them as arguments, but these names are local to the called function.

In documentation and articles, you might see the server code presented above written with an anonymous function as follows.

~~~~
server.on('request', function (req, res) {
  console.log('Handling request for ' + req.url);
  if (req.url === '/') {
    res.writeHead(200);
    res.end('hello');
  } else {
    res.writeHead(404);
    res.end('Not found.');
  }
});
~~~~

The definition of the function that was formerly named _requestListener_ is passed directly as an argument to the _on_ function without assigning a name to it.

Modify your code so that your request handler is passed into the _on_ function as an anonymous function.

## Refactor

In main.js, move the 404 response code into a function named replyNotFound.

## Submission

Commit your work into your local repository and push to your remote repository.

Send the instructor and TA an email with your name and the URL of your remote repository. Put the text _Events Assignment_ in the subject line of this email.
