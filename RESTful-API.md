http://www.django-rest-framework.org/topics/documenting-your-api/

# restful API documentation

### Posts
1. [list of all posts public to you (/socialnet/posts/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P1)
2. [list of an single user's post public to you (/socialnet/authors/[author_id]/posts/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P2)
3. [list of an single post (/socialnet/posts/[post_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P3)
4. [create a post (/socialnet/authors/create/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P4)
5. [Update a post (/socialnet/posts/[post_id]/update/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P5)
6. [delete a post (/socialnet/posts/[post_id]/destroy/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P6)

### Comments
1. [list of all comments (/socialnet/comments/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C1)
2. [list of one author's comments (/socialnet/comments/[author_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C2)
3. [list of one post's comments (/socialnet/comments/[post_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C3)

### Friends
1. [list of all friend for you (/socialnet/authors/[author_id]/friends/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F1)
2. [list of friend requests of yours (/socialnet/authors/friend_requests/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F2)

### Authors
1. [(admin only) list of authors (/socialnet/authors/)] (https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A1)
2. [list of an single author (/socialnet/authors/[author_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A2)
3. [create an author (/socialnet/authors/create/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A3)



 

/posts/<post_id>

used to get the contents of post
<post_id> is the id number of the post, and it's required.
It returns a JSON. The JSON has x,y,z

Here's an example.

GET /posts/18 HTTP/1.1
Header: Value

200 OK...

JSON







**posts/{post_id}**

http://127.0.0.1:8000/socialnet/posts/18/

It returned the given post_id's post and comment.

	GET /socialnet/posts/18/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": 18,
		"published_date": "2016-11-01T13:14:10.164000Z",
		"author": 1,
		"text": "My name is Admin and im new here. Help me!",
		"public": true,
		"first_name": "",
		"last_name": "",
		"comments": []
	}





### Authors:

**/authors**

http://127.0.0.1:8000/socialnet/authors/

It returned a list of all the authors on the server.

	GET /socialnet/authors/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"count": 4,
		"next": null,
		"previous": null,
		"results": [
		    {
		        "id": 1,
		        "first_name": "",
		        "last_name": "",
		        "github": "github.com/admin",
		        "avatar": null,
		        "friends": [],
		        "email": "admin@gmail.com"
		    },
		    {
		        "id": 2,
		        "first_name": "",
		        "last_name": "",
		        "github": "github.com/user2",
		        "avatar": null,
		        "friends": [],
		        "email": ""
		    },
		    {
		        "id": 3,
		        "first_name": "Mac",
		        "last_name": "Donalds",
		        "github": "user3.com/macdonalds",
		        "avatar": null,
		        "friends": [],
		        "email": "user3@email.com"
		    },
		    {
		        "id": 4,
		        "first_name": "Burger",
		        "last_name": "King",
		        "github": "burgerki",
		        "avatar": null,
		        "friends": [],
		        "email": "user4@email.com"
		    }
		]
	}

**/authors/{author_id}**

http://127.0.0.1:8000/socialnet/authors/1

It returned the given author_id's author profile.

    GET /socialnet/authors/1/

    HTTP 200 OK
    Allow: GET, HEAD, OPTIONS
    Content-Type: application/json
    Vary: Accept

    {
        "id": 1,
        "first_name": "",
        "last_name": "",
        "github": "github.com/admin",
        "avatar": null,
        "friends": [],
        "email": "admin@gmail.com"
     }

Comments:

**comments/**

http://127.0.0.1:8000/socialnet/comments/

It returned a list of comments.

	GET /socialnet/comments/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"count": 2,
		"next": null,
		"previous": null,
		"results": [
		    {
		        "id": 3,
		        "post": 21,
		        "author": {
		            "first_name": "",
		            "last_name": "",
		            "avatar": null
		        },
		        "text": "I am commenting using rest on the url socialnet/posts/21/comments/create."
		    },
		    {
		        "id": 4,
		        "post": 24,
		        "author": {
		            "first_name": "",
		            "last_name": "",
		            "avatar": null
		        },
		        "text": "Commenting in my own private post."
		    }
		]
	}

**comments/{author_id}**

http://127.0.0.1:8000/socialnet/comments/3/

It returned the given author_id's comment.

	GET /socialnet/comments/3/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": 3,
		"post": 21,
		"author": {
		    "first_name": "",
		    "last_name": "",
		    "avatar": null
		},
		"text": "I am commenting using rest on the url socialnet/posts/21/comments/create."
	}

**comments/{post_id}**

http://127.0.0.1:8000/socialnet/comments/18/

	GET /socialnet/comments/18/

	HTTP 404 Not Found
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Not found."
	}



