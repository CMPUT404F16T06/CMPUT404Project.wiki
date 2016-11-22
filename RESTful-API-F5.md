**/socialnet/authors/friend_requests/**

- It used to get the list of the friend request current author sent, and others to the current author's friend request.
- It returned a JSON.
- JSON file contains:
   * "detail"


Method: 

    POST


Example: (http://127.0.0.1:8000/socialnet/authors/friend_requests/)

       GET /socialnet/authors/friend_request/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/

	HTTP 405 Method Not Allowed
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

after post, 

      POST /socialnet/authors/friend_request/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/

	HTTP 400 Bad Request
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept


