**/socialnet/authors/[author_id]/friends/**

- It used to get all the content of friends of the current author.
- It returned a JSON.
- JSON file contains:
   * "friends"

Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/1/friends/)

	GET /socialnet/authors/1/friends/


	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"friends": []
	}


