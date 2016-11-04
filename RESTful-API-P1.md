 
**/socialnet/posts/**

- It used to get the content of all the posts that public to the current user.
- It returned a JSON.
- JSON file contains:
  + "count"
  + "next"
  + "previous"
  + "results" 

  and in each "results" it contains:
   * "id"
   * "published_date"
  * "author"
  * "text"
  * "public"
  * "first_name"
  * "last_name"
  * "comments"

URL:

- http://127.0.0.1:8000/socialnet/posts/

Method: 

    GET


Example:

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