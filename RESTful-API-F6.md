**/socialnet/authors/friend_request/accept/[author_id]**

- It used to accept the friend request with receiver's author_id.
- The server return message.


Method: 

    POST


Example: (http://127.0.0.1:8000/socialnet/authors/friend_request/accept/d7eb3e2d-424b-4662-882e-8f412091e69a/)


    GET /socialnet/authors/friend_request/accept/d7eb3e2d-424b-4662-882e-8f412091e69a/

	HTTP 405 Method Not Allowed
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

if there is no friend request exist, after post, it would return:

    POST /socialnet/authors/friend_request/accept/d7eb3e2d-424b-4662-882e-8f412091e69a/

	HTTP 400 Bad Request
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

if they is a friend request, after post, it would return:

    POST /socialnet/authors/friend_request/accept/d7eb3e2d-424b-4662-882e-8f412091e69a/

	HTTP 202 Accepted
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept




