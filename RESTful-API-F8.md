**/socialnet/authors/friend_request/reject/[author_id]**

- It used to reject the friend request with sender's author_id.
- It returned a JSON.
- JSON file contains:
   * "detail"


Method: 

    DELETE


Example: (http://127.0.0.1:8000/socialnet/authors/friend_request/accept/d7eb3e2d-424b-4662-882e-8f412091e69a/)

   GET /socialnet/authors/friend_request/reject/d7eb3e2d-424b-4662-882e-8f412091e69a/

	HTTP 405 Method Not Allowed
	Allow: DELETE, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

