

***
## Authors, Friends, Friend Requests API
*****************************************************************************************
1 - To retrieve the friend list of an author , send a GET request to this URI : 

     http://service/friends/<authorid>

The expected JSONified response body will be a dictionary. Call this dictionary “Body”. The attributes of “Body” is defined as follows:

    Body[‘query’] = ’friends’ .
    Body[‘authors’] is a list of author(who are friends) ids (UUID).  

Example Request:

    GET http://127.0.0.1:5000/friends/4de3a108146744d59a79fed1c0d7c106

      Body[‘query’] = ‘friends’
      Body[‘authors’] = [
                         'f091f3f49c4f4f46bec2e1eb8f903f06',
                         '00949b15598c4eb7bcfe111e4562cbfa',
                        ] 


An equivalent JSON response:

    '{
      "query": "friends", 
      "authors": ["f091f3f49c4f4f46bec2e1eb8f903f06", "00949b15598c4eb7bcfe111e4562cbfa"]
    }'


****************************************************************************************** 
2 - To check if author 1 is friend of author 2, send a GET request to this URI :

    http://service/friends/<authorid1>/<authorid2> 


authorid1 is the UUID of author 1 and authorid2 is the UUID of author 2.
The expected JSONified response body will be a dictionary. Call this dictionary “Body”. The attributes of “Body” is defined as follows : 

    Body[‘query’] = ’friends’
    Body[‘authors’] is a list of author ids (UUID). The list contains authorid1 and authorid2.
    Body[‘friends’] is a boolean variable which is True of author1 and author2 are friends. Else it is false.  


Example Request: 

    GET https://127.0.0.1:5000/friends/4de3a108146744d59a79fed1c0d7c106/f091f3f49c4f4f46bec2e1eb8f903f06
     
      Body[‘query’] = ‘friends’
      Body[‘authors’] = [
                         ‘4de3a108146744d59a79fed1c0d7c106’,
                         ‘f091f3f49c4f4f46bec2e1eb8f903f06’ 
                        ]
      Body[‘friends’] = True


An equivalent JSON response :

    '{
      "query": "friends",  
      "authors": ["4de3a108146744d59a79fed1c0d7c106", "f091f3f49c4f4f46bec2e1eb8f903f06"], 
      "friends": true
    }'


****************************************************************************************** 
3 - To check if a list of authors are friends of an author with UUID “authorid”, send a POST request to this URI : 

    http://service/friends/<authorid> 


The expected JSONified REQUEST body will be a dictionary. Call this dictionary “Body”. The attributes of “Body” is defined as follows :

    Body[‘query’] = ’friends’
    Body[‘authors’] is a list of author ids (UUID). These are authors that you would like to check if they are friends of the author with UUID “authorid”


Example Request:

    POST http://127.0.0.1:5000/friends/4de3a108146744d59a79fed1c0d7c106
   
      Body[‘query’] = ‘friends’
      Body[‘authors’] = [
                         'f091f3f49c4f4f46bec2e1eb8f903f06',
                         '00949b15598c4eb7bcfe111e4562cbfa'
                        ] 


An equivalent JSON Request body:
    
    '{
      "query": "friends", 
      # "authors": ["f091f3f49c4f4f46bec2e1eb8f903f06", "00949b15598c4eb7bcfe111e4562cbfa"]
    }'


The expected JSONified RESPONSE body will be a dictionary. Call this dictionary “Body”. The attributes of “body” is defined as follows :

    Body[‘query’] = ’friends’
    Body[‘author’] = authorid (the one mentioned in the URI)
    Body[‘authors’] is a list of author(who are friends and were present in the request body) ids (UUID).

An equivalent JSON Response body:

    '{
      "query": "friends",
      “author” : “4de3a108146744d59a79fed1c0d7c106”,
      "authors": ["f091f3f49c4f4f46bec2e1eb8f903f06", "00949b15598c4eb7bcfe111e4562cbfa"]
     }'
****************************************************************************************   
4 - To send a friend request, send a POST request to this URI : http://service/friendrequest 


The expected JSONified REQUEST body will be a dictionary. Call this dictionary “Body”. The attributes of “Body” is defined as follows :

    Body[‘query’] = “friendrequest”

    Body[‘author’][‘id] : UUID of author who wants to follow/send a friend request to someone
    Body[‘author’][‘host’] : The server which is hosting this author
    Body[‘author’][‘displayName’] : displayName of this author

    Body[‘friend’][‘id‘] : UUID of author to whom the request will be sent to. (to-be-friend)
    Body[‘friend’][‘host’] : The server which is hosting this to-be-friend author
    Body[‘friend’][‘displayName’] : displayName of this to-be-friend author
    Body[‘friend’][‘url’] : "host/author/<UUID_of_this_friend>”. Here, host is the 
    value inside Body[‘friend’][‘host’]. 

    For example, Body[‘friend’][‘url’] = “http://127.0.0.1:5000/author/4943828328fsf8320f42nr43 


An Example POST request :

    POST http://127.0.0.2:5000/friendrequest

    A JSON request body : 
    {
     'query': 'friendrequest',
     'author': 
              {'displayName': 'Guy1',
               'host': 'http://127.0.0.1:5000',
               'id': '4de3a108146744d59a79fed1c0d7c106'},
     'friend': 
              {'displayName': 'Guy2',
               'host': 'http://127.0.0.2:5000',
               'id': 'f091f3f49c4f4f46bec2e1eb8f903f06',
               'url': 'http://127.0.0.2:5000/author/f091f3f49c4f4f46bec2e1eb8f903f06'},
    }


An empty string as a response body will be returned.
******************************************************************************************
5 - To retrieve profile information about an author with UUID AUTHOR_ID, send a GET request to this URI : 

    http://service/author/<AUTHOR_ID>


The expected JSONified REQUEST body will be a dictionary. Call this dictionary “Body”. The attributes of “Body” is defined as follows :


    Body[‘id’] = AUTHOR_ID (the author id of this author)
    Body[‘host’] : the address of the server that hosts this author
    Body[‘displayName’] : displayName of this author
    Body[‘url’] : the exact URI where you send the GET request to.
    Body[‘friends’] is a list of dictionaries. Each one of these dictionaries contain information about any one of this author’s friend. So there will be ‘n’ dictionaries for ‘n’ friends. that uniquely correspond to a friend. Lets call one of this dictionary “Dict1”. 

So,

    Dict1[‘id’] : author id of this friend.
    Dict1[‘host’] : host address of the server that hosts this friend.
    Dict1[‘displayName’] : displayName of this friend.
    Dict1[‘url’] : will follow this format below: 
    <host_address_of_this_friend’s_server>/author/<UUID_of_this_friend>


An Example request:

    GET http://127.0.0.1:5000/author/4de3a108146744d59a79fed1c0d7c106


    A JSON response body : 
    '{
      "displayName": "Guy1", 
      "id": "4de3a108146744d59a79fed1c0d7c106", 
      "host": "http://127.0.0.1:5000", 
      "url": "http://127.0.0.1:5000/author/4de3a108146744d59a79fed1c0d7c106",
      "friends": [
                  {"displayName": "Guy2", 
                   "id": "f091f3f49c4f4f46bec2e1eb8f903f06", 
                   "host": "http://127.0.0.2:5000", 
                   "url": "http://127.0.0.2:5000/author/f091f3f49c4f4f46bec2e1eb8f903f06"}, 

                  {"displayName": "Guy3", 
                   "id": "00949b15598c4eb7bcfe111e4562cbfa", 
                   "host": "http://127.0.0.3:5000", 
                   "url": "http://127.0.0.3:5000/author/00949b15598c4eb7bcfe111e4562cbfa"}
                  ]
    }'
******************************************************************************************

##Posts, Comments API


1 - To get the posts marked as public on the server, send a GET request to:

    http://service/posts

(Can include query like “?page=X&size=Y”, where X and Y are non negative integers)


2 - To get the posts visible to the currently authenticated user, send a GET request to 

    http://service/author/posts
    
(Can include query like “?page=X&size=Y”, where X and Y are non negative integers)


3 - To get the posts made by author with {AUTHOR_ID} visible to the currently authenticated user, send a GET request to 

    http://service/author/{AUTHOR_ID}/posts

(Can include query like “?page=X&size=Y”, where X and Y are non negative integers)


4 - To get the post with {POST_ID} send a GET request to 

    http://service/posts/{POST_ID}

The response from the server will be a JSON object with the following format:


    {
        “query”	    :    “posts”,									
        “count”	    :    str(Z),  (where Z is a non negative integer indicating the number of posts)  
        “size”	    :    str(W),  (W = Y if Y is in the request query, otherwise W = 5)	
        “next”	    :    “.../posts?page=X+1”, (This field doesn’t exist if page X is the last page)
        “previous   :    “.../posts?page=X-1”,  (This field doesn’t exist if X == 0) 
        “posts”	    :    [
            {
                “title”           :	String(64),	
                “source”	  :	“”,
                “origin”	  :	“”,		
                “description”     :	String(128),
                “contentType”     :	“text/plain” or “text/markdown”,
                “content”         :	String(800),
                “author”          : 	{
	            “id”              :    uuid, (Author ID)
                    “host”	      :    “url for server”,
                    “displayName”     :    String(60),
                    “url”	      :    “url for author info”,
                    “github”          :    “url for github”
                                        },
                “categories”      :	[“abram bear”],
                “count”	          :	C,    (C is a non negative integer representing the number of comments for this post)
                “size”            :       5,
                “next”	          :       “.../comments”, (url for this post’s comments)
                “comments”	  :	 [
                    {
                        “author”          :    {
	                    “id”          :   uuid, (Author ID)
	                    “host”        :   “url for server”,
                            “displayName” :   String(60),
                            “url”         :   “url for author info”,
                            “github”      :   “url for github”
	                                       },
		        “comment”     :    String(800),
		        “contentType” :    “text/markdown”,
		        “published”   :    "Tue, 22 Nov…”
                        “id”          :    uuid (comment id)
	            },...
                                         ],
                “published”	 :       "Tue, 22 Nov 2016 04:18:37 GMT",   
	        “id”		 :	 uuid,    (ID of the Post)
                “visibility”	 :	 one of “PUBLIC”, “FOAF”, “FRIENDS”, “PRIVATE” and “SERVERONLY”
            },...
        	         ]
    }
	

5 - To get the comments in the post with {POST_ID} send a GET request to 

    http://service/posts/{POST_ID}/comments


The above requests can be postfixed with a page query in the form “?page=X&size=Y”, where X and Y are non negative integers) for pagination. 

For example,

    GET    .../comments           (Server assumes page = X = 0, size = Y = 5)
    GET    .../comments?page=X    (Server assumes size = Y = 5)  
    GET    .../comments?size=Y    (Server assumes page = X = 0)
    GET    .../comments?page=X&size=Y

The response from the server will be a JSON object with the following format:

    {
	    "query": "comments",
    	    "count": str(Z),  (where Z is a non negative integer indicating the number of posts)
    	    "size": str(W),  (W = Y if Y is in the request query, otherwise W = 5)
            "next": ".../posts/{post_id}/comments?page=X+1", (This field doesn’t exist if page X is the last page)
    	    "previous": ".../posts/{post_id}/comments?page=-1", (This field doesn’t exist if X == 0) 
            "comments":[{
        	    "author":{
                	    "id": uuid, (Author ID),
                	    "host":"Server URL",
                	    "displayName": String(60)
        	    },
        	    "comment": String(800),
                    "contentType" : "text/markdown",
       		    "published"  :  "Tue, 22 Nov…",
                    "id"      :   uuid (comment id)
            }]
    }



6 - To make a comment in the post with {POST_ID} send a POST request to 

    http://service/posts/{POST_ID}/comments

The body required from your server will be a JSON object with the following format:

    {
	    "query": "addComment",
	    "post":".../posts/zzzzz", (the post will be "zzzzz")
	    "comment":{
	        "author":{
		       "id": uuid, (Author ID),
	       	       "host": "Server URL",
		       "displayName": String(60),
		       "url": "YOUR_URL/author/AUTHOR_UUID",  (url to the authors information)
		       "github": "http://github.com/gjohnson"    ( HATEOS url for Github API)
	       },
	       "comment": String(800),
	       "contentType":"text/x-markdown",
	       "published":"Tue, 22 Nov 2016 04:18:37 GMT",
	       "guid": UUID   (Comment UUID)
	    }
    }


The response from the server will be a JSON object plus a 200 OK with the following format:

    {
	    "query": "addComment",
            "success":true,
            "message":"Comment Added"
    }

If target server don't have visibility: 403 Forbidden

    {
	    "query": "addComment",
            "success":false,
            "message":"Comment not allowed"
    }

**Note**:    In the example-article.json, there’s that weird FOAF interface. But I don’t use that, because that logic is bad in my opinion. I provide with the correct list of posts or comments in all of the APIs. You don’t need to check their visibility in your end.

**Note2**:    For server-to-server authentication, the database will store the server URL and their own username and password. Every time  the foreign server sends a request, AUTHENTICATION HEADER has to be included (a base 64 encoded string of the username and password).