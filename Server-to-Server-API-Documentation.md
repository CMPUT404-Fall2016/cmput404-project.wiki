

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



