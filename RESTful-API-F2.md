**/socialnet/authors/friends/friend_requests/**

- It used to get the list of the friend request current author sent, and others to the current author's friend request.
- It returned a JSON.
- JSON file contains:
   * "count"
   * "next"
   * "previous"
   * "results"

   and each "results" contains: 
   * "sender"
   * "receiver"
  
   and each "sender" and "receiver" contains:
   * "id"
   * "first_name"
   * "last_name"
   * "avatar"
   * "host"
   * "github"

Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/friends/friend_requests/)

     GET /socialnet/authors/friends/friend_requests/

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
		        "sender": {
		            "id": "d7eb3e2d-424b-4662-882e-8f412091e69a",
		            "first_name": "",
		            "last_name": "",
		            "avatar": "",
		            "host": "http://127.0.0.1:8000/socialnet/",
		            "github": "admin"
		        },
		        "receiver": {
		            "id": "b84a4212-ad1a-492a-b6d9-dea4a18ed56d",
		            "first_name": "Ronald",
		            "last_name": "Mac Donald",
		            "avatar": "",
		            "host": "http://127.0.0.1:8000/socialnet/authors/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/",
		            "github": "donald"
		        }
		    },
		    {
		        "sender": {
		            "id": "d7eb3e2d-424b-4662-882e-8f412091e69a",
		            "first_name": "",
		            "last_name": "",
		            "avatar": "",
		            "host": "http://127.0.0.1:8000/socialnet/",
		            "github": "admin"
		        },
		        "receiver": {
		            "id": "01683fde-7112-49a7-bf8e-2830e980d7ff",
		            "first_name": "Carls",
		            "last_name": "Jr",
		            "avatar": "",
		            "host": "http://127.0.0.1:8000/socialnet/authors/01683fde-7112-49a7-bf8e-2830e980d7ff/",
		            "github": "author3"
		        }
		    }
		]
	}

