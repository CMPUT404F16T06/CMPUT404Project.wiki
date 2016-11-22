**/socialnet/authors/friend_request/reject/[author_id]**

- It used to reject the friend request with receiver's author_id.
- The server would return some message.


Method: 

    DELETE


Example: (http://127.0.0.1:8000/socialnet/authors/friend_request/reject/ae89f5ec-2502-4244-a579-cee6c83a9c17/)

   GET /socialnet/authors/friend_request/reject/ae89f5ec-2502-4244-a579-cee6c83a9c17/

	HTTP 405 Method Not Allowed
	Allow: DELETE, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

after the author delete, it would return:

     DELETE /socialnet/authors/friend_request/reject/ae89f5ec-2502-4244-a579-cee6c83a9c17/

	HTTP 202 Accepted
	Allow: DELETE, OPTIONS
	Content-Type: application/json
	Vary: Accept
