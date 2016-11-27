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

***

## commonmark.js
Used to make post in markdown form. Used in index.js.

***

## profiledata.js
Used to get the current user profile info. This js is use in profilepage.html

```$("#editprofilebtn").click(function (e) {...}```
When user click the edit button this change the value in edit profile page to the right values.

```function saveprofilechange() {...}```
This function send an AJAX request to the server using /editProfile. 
This changes the user data in the database.

***

## profileposts.js
This js is use in profilepage.html. It is used to get the post made my the current user.

```$("#profiletab").click(function(e) {...}```
When user click on the profile tab this clear the html in the posts tab.

```$("#posttab").click(function(e) {...}```
When user click on the post tab this loads the post made by the current user. Then it create a deletepost button for each post, which calls deletepost() 

```function delepost() {...}```
This send an AJax request that delete the post selected by the user. Use DELETE /posts/(postid).

***

## authordata.js
Called in authorpage.html. On load this loads the profile data of the current search users. It send an AJAX request of GET /author/(author id) to get author data and GET /friends/(myid)/(theirid) to check if they are friend or not to display the add friend button. Calls the changebtn() function.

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
Called in friendspage.html. This js file is used to get the friendrequest and the friend of the login user. The data is from GET /author/(authorid). It also create button to call unfriendauthor() to unfriend user locally

```$("#reqtab").click(function(e) {...}```
When the user go to the request tab, this gets the request that was send to the user. It uses GET /getFriendRequests
User can accept the friend request by clicking on the Accept button. The accept button uses POST /acceptFriendRequest where the body was gotten from the previous GET.

```function acceptfriend() {...} (NOT Called)```
Used to acceptfriend. send POST /acceptFriendRequest.

```$("#fdtab").click(function(e) {...}```
This loads the friends the login user has. It uses GET /author/(authorid). Then it create the unfriendbutton, which calls unfriendauthor()

```function unfriendauthor() {...}```
This function is called in the button from $("#fdtab").click(function(e) {...} and on load.
This function uses POST /unFriend where the body is data from localStorage.

***

## index.js
Called in index.html On ready it get the post available for view using GET /author/posts. It also get the github activity using the github api

```$("#post-submit").click(function(e) {...}```
This creates the post the user input. It uses POST /posts where the body is from the form in html.
Commonmark is used for markdown.

***

## utilitie.js
This is load in all page except login.html. It load the navbar in all the html page and it has the sendAJAX function.

```function sendAJAX(method, url, message, callback) {...}```
Sends an Ajax request with `method` (GET or POST) with request body `message` to the endpoint at `url`. If there is a callback function. It is sent through an `XMLHttpRequest` and upon success it passes the response body to the `callback` if there is one. It also include a custom header.

***

## post.js
Fetch the post and the comment. With GET /posts/(postid) and GET /posts/(postid)/comments

```$("#comment-submit").click(function (e) {...}```
Sumbit the comment to the post with POST /makePost

***

## explore.js
This is called in explore.html. It is used to get all the public post that is available to the server. On load it uses the function loadPosts().

```function loadPosts() {...}```
This function loads the public posts with GET /posts. Then it loads the results into a post-container and display it into the explore.html.


