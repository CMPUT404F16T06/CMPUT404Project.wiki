**/socialnet/authors/[author_id]/network/**

- It used to get all the content of friends of the current author.
- It returned a JSON.
- JSON file contains:
   * "friends"

   and in each "friend", it contains:
   * "id"
   * "first_name"
   * "last_name"
   * "avatar"
   * "host"
   * "github"

Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/network/)

    GET /socialnet/authors/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/network/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"friends": [
		    {
		        "id": "ae89f5ec-2502-4244-a579-cee6c83a9c17",
		        "first_name": "Annnny",
		        "last_name": "P",
		        "avatar": "",
		        "host": "http://127.0.0.1:8000/socialnet/authors/ae89f5ec-2502-4244-a579-cee6c83a9c17/",
		        "github": "zxcn.com"
		    }
		]
	}