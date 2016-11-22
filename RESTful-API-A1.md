 
**/socialnet/posts/**

- TThis is only for admin. It used to get the list of all the authors on the server.
- It returned a JSON.
- JSON file contains:
  + "count"
  + "next"
  + "previous"
  + "results" 

  and in each "results" it contains:
   * "id"
  * "first_name"
  * "last_name"
   * "avatar"
  * "host"
  * "github"


Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/)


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
		        "id": "d7eb3e2d-424b-4662-882e-8f412091e69a",
		        "first_name": "",
		        "last_name": "",
		        "avatar": "",
		        "host": "http://127.0.0.1:8000/socialnet/",
		        "github": "admin"
		    },
		    {
		        "id": "b84a4212-ad1a-492a-b6d9-dea4a18ed56d",
		        "first_name": "Ronald",
		        "last_name": "Mac Donald",
		        "avatar": "",
		        "host": "http://127.0.0.1:8000/socialnet/authors/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/",
		        "github": "donald"
		    },
		    {
		        "id": "01683fde-7112-49a7-bf8e-2830e980d7ff",
		        "first_name": "Carls",
		        "last_name": "Jr",
		        "avatar": "",
		        "host": "http://127.0.0.1:8000/socialnet/authors/01683fde-7112-49a7-bf8e-2830e980d7ff/",
		        "github": "author3"
		    },
		    {
		        "id": "15a1aded-fc03-44eb-b984-2046b4dbd5b7",
		        "first_name": "Gustavo",
		        "last_name": "Santiago",
		        "avatar": "",
		        "host": "http://127.0.0.1:8000/socialnet/authors/15a1aded-fc03-44eb-b984-2046b4dbd5b7/",
		        "github": "shtanaka"
		    }
		]
	}


