# Front-End JS Documentation
## Overview
Soirée uses a custom front-end client that loads user data with AJAX requests. Each page consists of a base HTML file and runs JS scripts to load the components into templates to render to the client.

## login.js
Used in login.html. Allows the user to either log in with an existing account or create a new one.

```function checkPassword() {...}```

Used for the "Register" tab for creating an account. The function compares the values of the password and password-confirmation inputs, and will not enable the "Create Account" button unless the values match. It also enables a bootstrap alert that informs the user that the passwords do not match.


```function sendAJAX(method, url, message, callback) {...}```

Sends an Ajax request with `method` (GET or POST) with request body `message` to the endpoint at `url`. If there is a callback function. It is sent through an `XMLHttpRequest` and upon success it passes the response body to the `callback` if there is one.


```$("#create-btn").click(function () {...});```

Gathers the data from the form for creating a new account, and encodes it in a JSON object. This object is sent to `/register` endpont of the REST api and tries to create a new account through the `sendAJAX()` function. On success, the user will be logged in immediately. If a duplicate account is detected, the user is notified by a bootstrap alert. This function is bound to the onclick event of the button in the Register tab.


```$("#login-btn").click(function() {...});```

Gathers the data from the form for logging in an existing user, and encodes it in a JSON object. This object is sent to `/login` endpont of the REST api and tries to create a new account through the `sendAJAX()` function. On success, the user will be logged in immediately. If the username,password combination does not return a match the user is notified by a bootstrap alert. This function is bound to the onclick event of the button in the Register tab.

***

## github.js
Used for querying GitHub's api for public events for the current author, if a GitHub username is supplied by the author in their profile.

```function getGithubUsername() {...}```

Looks through the cookies stored in the browser that contains the current author's GitHub username. This cookie is set by the server when the user logs in, and cleared when the user logs out. If the cookie is not found or is empty, it returns and empty string.


```function sendAJAX(method, url, message, callback) {...}```

Sends an Ajax request with `method` (GET or POST) with request body `message` to the endpoint at `url`. If there is a callback function. It is sent through an `XMLHttpRequest` and upon success it passes the response body to the `callback` if there is one.


```function (events) {...}``` (anonymous function)

If a GitHub username is supplied by the author, the events returned from `sendAJAX(...)` is parsed by this function. The events are iterated through and each event's EventType, timestamp, and a link to the repo is put into an HTML template container and appended to the DOM body.

***

## login-check.js
Used in every page that requires authentication (all except login.html). Searches the cookies for the authentication information required by the server and if none is found, the user is redirected to login.html.

***

## navbar-load.js
Used in every page that except login.html. Loads the data stored in navbar.html and appends it to the DOM, such that every page uses a common navigation bar for extensibility purposes.