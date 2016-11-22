**/socialnet/authors/[author_id]/network/**

- It used to get all the content of friends of the current author.
- It returned a JSON.
- JSON file contains:
   * "friends"

Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/d7eb3e2d-424b-4662-882e-8f412091e69a/network/)

	GET /socialnet/authors/d7eb3e2d-424b-4662-882e-8f412091e69a/network/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"friends": []
	}



