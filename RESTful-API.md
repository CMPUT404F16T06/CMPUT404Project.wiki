http://www.django-rest-framework.org/topics/documenting-your-api/

# restful API documentation

### Posts
1.   [list of all posts public to you (socialnet/posts)]()
2.   [list of an single user's post public to you (/socialnet/authors/[id]/posts)]()
3.   [list of an single post (/socialnet/posts/[post_id])]()
4.  [create a post (/socialnet/authors/create)]()
5. [Update a post (/socialnet/posts/[post_id]/update)]()
6. [delete a post (/socialnet/posts/[post_id]/destroy)]()

### Comments
1. [list of all comments (/comments)]()
2. [list of one author's comments (/comments/[author_id])]()
3. [list of one post's comments (/comments/[post_id])]()

### Friends
1. [list of all friend for you (socialnet/authors/[id]/friends)]()
2. [list of friend requests of yours (/socialnet/authors/friend_requests)]()

### Authors
1. [(admin only) list of authors (/socialnet/authors)] ()
2. [list of an single author (/socialnet/authors/[id])]()
3. [create an author (/socialnet/authors/create)]()



 

/posts/<post_id>

used to get the contents of post
<post_id> is the id number of the post, and it's required.
It returns a JSON. The JSON has x,y,z

Here's an example.

GET /posts/18 HTTP/1.1
Header: Value

200 OK...

JSON





### Posts:

**/posts**

http://127.0.0.1:8000/socialnet/posts/

It returned all the post that public on the server.
It returned all the posts that visible for this authenticated user???

	GET /socialnet/posts/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"count": 6,
		"next": null,
		"previous": null,
		"results": [
		    {
		        "id": 18,
		        "published_date": "2016-11-01T13:14:10.164000Z",
		        "author": 1,
		        "text": "My name is Admin and im new here. Help me!",
		        "public": true,
		        "first_name": "",
		        "last_name": "",
		        "comments": []
		    },
		    {
		        "id": 20,
		        "published_date": "2016-11-01T13:14:46.951000Z",
		        "author": 1,
		        "text": "Another public post from me, admin!",
		        "public": true,
		        "first_name": "",
		        "last_name": "",
		        "comments": []
		    },
		    {
		        "id": 21,
		        "published_date": "2016-11-01T13:15:50.828000Z",
		        "author": 2,
		        "text": "I am new here too. lets send some posts :D",
		        "public": true,
		        "first_name": "",
		        "last_name": "",
		        "comments": [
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
		        ]
		    },
		    {
		        "id": 23,
		        "published_date": "2016-11-01T13:16:21.133000Z",
		        "author": 2,
		        "text": "This is another of my public posts.",
		        "public": true,
		        "first_name": "",
		        "last_name": "",
		        "comments": []
		    },
		    {
		        "id": 19,
		        "published_date": "2016-11-01T13:14:26.465000Z",
		        "author": 1,
		        "text": "This is a hidden post from admin :)",
		        "public": false,
		        "first_name": "",
		        "last_name": "",
		        "comments": []
		    },
		    {
		        "id": 24,
		        "published_date": "2016-11-01T15:07:38.368000Z",
		        "author": 1,
		        "text": "Dilma caiu",
		        "public": false,
		        "first_name": "",
		        "last_name": "",
		        "comments": [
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
		]
	}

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



