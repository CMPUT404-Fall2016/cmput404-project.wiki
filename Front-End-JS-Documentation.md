# Overview
Soirée uses a custom front-end client that loads user data with AJAX requests. Each page consists of a base HTML file and runs JS scripts to load the components into templates to render to the client. The naming scheme of HTML and JS files make it simple to find which pages the scripts are meant to modify.

## login.js

Used in login.html. Allows the user to either log in with an existing account or create a new one.

```function checkPassword() {...}```

Used for the "Register" tab for creating an account. The function compares the values of the password and password-confirmation inputs, and will not enable the "Create Account" button unless the values match. It also enables a bootstrap alert that informs the user that the passwords do not match.


```function sendAJAX(method, url, message, callback) {...}```

Sends an Ajax request with `method` (GET or POST) with request body `message` to the endpoint at `url`. This is a common function used for all AJAX requests sent through the browser for our site. Authentication and foreign-host headers are added to the request before sending. If there is a callback function, it is sent through an `XMLHttpRequest` and upon success it passes the response body to the `callback` if there is one.


```$("#create-btn").click(function () {...});```

On click method for creating a new account. Encodes the form data in a JSON object and sends it to the `/register` endpoint of the REST api and tries to create a new account. On success, the user will be informed to wait for administrator permission before being able to log in. If a duplicate account is detected, the user is notified.


```$("#login-btn").click(function() {...});```

On click method for logging into the site. Encodes the form data in a JSON object and sends it to the `/login` endpoint of the REST api and looks up the user's login information. On success, the user will be logged in immediately. If the username,password combination does not return a match the user is notified. This function is bound to the onclick event of the button in the Register tab.

***

## login-check.js
Used in every page that requires authentication. Searches the cookies for the authentication information required by the server and if none is found, the user is redirected to login.html.

***

## navbar-load.js
Used in every page that except login.html. Loads the data stored in navbar.html and appends it to the DOM, such that every page uses a common navigation bar for extensibility purposes.

***

## commonmark.js
Used to make post in markdown form. Used in index.js.

***

## profiledata.js
Used to get the current user profile info. This js is use in profilepage.html

```$("#editprofilebtn").click(function (e) {...}```

On click method for the button that allows the user to edit their profile information. The user is allowed to modify their display name and github username.

```function saveprofilechange() {...}```
This function send an AJAX request to the server endpoint /editProfile and modifies the user's information that is stored in the database.

***

## profileposts.js
This js is use in profilepage.html. It is used to get the post made my the current authenticated user.

```$("#profiletab").click(function(e) {...}```
```$("#posttab").click(function(e) {...}```

On click method for the tab buttons that allow for swapping between the tab information on the page.

```function delepost() {...}```

Sends an AJAX request that deletes the post selected by the user. Use DELETE /posts/(postid).

***

## authordata.js
Called in authorpage.html. On load this loads the profile data of the current search users. It send an AJAX request of GET /author/(author id) to get author data and GET /friends/(my-id)/(their-id) to check if they are friend or not to display the add friend button. Calls the changebtn() function.

```function changebtn() {...}```

This function change the visibility of the add friend button.

```$("#posttabs").click(function(e) {...}``` 

This get this user's posts that is the currently available to the login user.

```function afriendone() {...}```
This function get the user info of both the login user and the user the login user in viewing. It uses GET /author/(authorid). After getting the information it calls afreindtwo(result) with the response from the ajax result.

```function afriendtwo(result) {...}```
This function uses the result of afriendone to make the request body to use POST /friendrequest 
to send the friend request to the other user.

***

## friendsdata.js

Used in friendspage.html. This script is used to get the friend requests and the friends of the login user. The data is from GET /author/(authorid). It also create button to call unfriendauthor() to unfriend user locally

```$("#reqtab").click(function(e) {...}```

When the user go to the request tab, this gets the request that was send to the user. It uses GET /getFriendRequests. The user can accept the friend request by clicking on the Accept button. The accept button uses POST /acceptFriendRequest where the body was gotten from the previous GET.

```function acceptfriend() {...} (NOT Called)```

Used to acceptfriend. send POST /acceptFriendRequest.

```$("#fdtab").click(function(e) {...}```

This loads the friends the login user has. It uses GET /author/(authorid). Then it create the unfriendbutton, which calls unfriendauthor()

```function unfriendauthor() {...}```

This function is called in the button from $("#fdtab").click(function(e) {...} and on load.
This function uses POST /unFriend where the body is data from localStorage.

***

## index.js

Called in index.html On ready, it gets the post available for view using the endpoint GET /author/posts. It also checks for a github username supplied by the current author, and if there is one, then it loads in the last 30 public events through the public github API.

```$("#post-submit").click(function(e) {...}```
This creates the post the user input. It uses POST /posts where the body is from the form in html.
Commonmark is used for markdown.

***

## utilities.js

This is load in all page except login.html. It contains the HTML for the navbar such that each page loads a common navigation bar, along with some utility functions shared by all scripts across the site. 

```function sendAJAX(method, url, message, callback) {...}```
Sends an Ajax request with `method` (GET or POST) with request body `message` to the endpoint at `url`. If there is a callback function. It is sent through an `XMLHttpRequest` and upon success it passes the response body to the `callback` if there is one. It also attaches any custom headers required by our server, such as foreign-host and Authentication. The use of a common AJAX method makes it easy to modify the headers and data sent from client to server.

***

## post.js
Fetch the post and the comment. Makes two AJAX requests to GET /posts/(postid) and GET /posts/(postid)/comments to load in the selected post and its comments.

```$("#comment-submit").click(function (e) {...}```

Sumbit the comment to the post with POST /makePost.

***

## explore.js
This is called in explore.html. It is used to get all the public post that is available to the server. On load it uses the function loadPosts().

```function loadPosts() {...}```
This function loads the public posts with GET /posts. Then it loads the results into a post-container and display it into the explore.html. The current page to fetch is stored in a global variable on the page so future pages can be fetched correctly.

```$("#load-posts").click( function(e) {...}```

On click method for loading more posts. This method calls `loadPosts()` and fills the page with the next page of posts.



