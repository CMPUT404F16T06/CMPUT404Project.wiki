**/socialnet/authors/friend_request/[author_id]**

- It used to get the list of the friend request current author sent with sender's author_id
- The sever return some message


Method: 

    POST


Example: (http://127.0.0.1:8000/socialnet/authors/friend_request/ae89f5ec-2502-4244-a579-cee6c83a9c17/)

    GET /socialnet/authors/friend_request/ae89f5ec-2502-4244-a579-cee6c83a9c17/

	HTTP 405 Method Not Allowed
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

after post, if there does not have friend request, after accept, it would return:

      POST /socialnet/authors/friend_request/ae89f5ec-2502-4244-a579-cee6c83a9c17/

	HTTP 400 Bad Request
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

after post, if there is a friend request, after accept, it would return:

    POST /socialnet/authors/friend_request/ae89f5ec-2502-4244-a579-cee6c83a9c17/

	HTTP 202 Accepted
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept


