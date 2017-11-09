## Overview

The purpose of this assignment is to learn about Javascript's prototypal inheritance mechanism. The focus will be on using inheritance in client-side code that interacts with the document object model (DOM).

## Assignment folder

Create a folder named _proto_ to hold the results of your work on this assignment. When you are finished with this assignment, this folder should contain the following file.

    app.html

## Reading

Read [Prototypal inheritance](http://javascript.info/tutorial/inheritance) and [Understanding JavaScript Prototypes](http://javascriptweblog.wordpress.com/2010/06/07/understanding-javascript-prototypes/).

## Example

Study the following code.

~~~~
<html>

<head>
  <meta charset="UTF-8">
  <title>Screen Constructor</title>
  <style>
    #login, #menu {
      display: none
    }
  </style>

</head>

<body>

<div id="loading">
  Loading ...
</div>

<div id="login">
  Username: <input id="login-username-box" type="text" size="20" /> <br>
  Password: <input id="login-password-box" type="password" size="20" /> <br>
  <button id="login-submit-btn">Login</button>
</div>

<div id="menu">
  <p>This is the menu screen. 
     Normally, there would be a menu of choices.
     But this is a stub, so you can only logout from here.
  </p>
  <button id="menu-logout-btn">Logout</button>
</div>

<script>
// Create one global object to hold all application data and logic.
var app = {};

// Define an array to store screen references.
app.screens = {};

// Start the definition of the Screen constructor.
app.Screen = function(name) {
  this.name = name;
};

// Define a "static" variable to refer to the currently active screen.
app.currentScreen = null;

// Define a function that Screen instances inherit.
app.Screen.prototype.getDiv = function() {
  return document.getElementById(this.name);
};

// Define another function that Screen instances inherit.
app.Screen.prototype.show = function() {
  if (app.currentScreen) app.currentScreen.getDiv().style.display = 'none';
  this.getDiv().style.display = 'block';
  app.currentScreen = this;
};

// At this point, definition of the Screen constructor is done.

// Create the screen instances.
app.screens.loading = new app.Screen('loading');
app.screens.login = new app.Screen('login');
app.screens.menu = new app.Screen('menu');

// Initialize the currentScreen variable.
app.currentScreen = app.screens.loading;

// Set a click event handler for the login button in the login screen.
document.getElementById('login-submit-btn').onclick = function() {
  document.getElementById('login-username-box').value = "";
  document.getElementById('login-password-box').value = "";
  app.screens.loading.show();
  
  // Replace the following artificial delay with code that sends 
  // a login message by ajax.
  setTimeout(function() { app.screens.menu.show(); }, 2000);
}

// Set a click event handler for the logout button in the menu screen.
document.getElementById('menu-logout-btn').onclick = function() {
  // Add code to send a logout message by ajax.
  app.screens.login.show();
};

// Use a timeout to simulate loading application data.
setTimeout(function() { app.screens.login.show() }, 2000);
</script>

</body>
</html>
~~~~

Place the above code in a file named app.html. Load the file in your browser and observe its behavior.

## Add a Game Play Screen

Define an additional screen in app.html named gameplay.

Add a "Play Game" button to the menu screen. When the user clicks the play game button, transition to the game play screen. Simulate a slow transition to the game play screen by displaying the loading screen for 2 seconds.

Include an "Exit" button in the gameplay screen. When the user clicks the exit button, transition directly to the menu screen without passing through the loading screen.

## Add a Hide Method

The example Screen constructor has two methods that instances inherit: `getDiv` and `show`. Add a third method named `hide` that when called sets the display attribute of the screen div to none.

Use the above method to simplify the show method as follows.

~~~
app.Screen.prototype.show = function() {
  if (app.currentScreen) app.currentScreen.hide();  // revised code
  this.getDiv().style.display = 'block';
  app.currentScreen = this;
};
~~~

## Submission

Commit your work into your local repository and push to your remote repository.

Send the instructor and TA an email with your name and the URL of your remote repository. Put the text _Prototypes Assignment_ in the subject line of this email.
