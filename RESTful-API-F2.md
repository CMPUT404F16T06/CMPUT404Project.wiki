**/socialnet/authors/friend_requests/**

- It used to get the list of the current author's friend request.
- It returned a JSON.
- JSON file contains:
   * "detail"


Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/friend_requests/)

GET /socialnet/authors/friend-request/

	HTTP 404 Not Found
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Not found."
	}
