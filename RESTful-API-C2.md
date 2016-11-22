**/socialnet/comments/[comment_id]/destroy/**

- It used to delete a author's own comments for the given comment_id on the server.
- The server return a message.
  

Method: 

    DELETE


Example: (http://127.0.0.1:8000/socialnet/comments/c675748c-1d0a-46cc-95b7-145ad17b1f92/destroy/)

    GET /socialnet/comments/c675748c-1d0a-46cc-95b7-145ad17b1f92/destroy/

	HTTP 405 Method Not Allowed
	Allow: DELETE, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

after the comment deleted, it would return:

    DELETE /socialnet/comments/c675748c-1d0a-46cc-95b7-145ad17b1f92/destroy/

	HTTP 204 No Content
	Allow: DELETE, OPTIONS
	Content-Type: application/json
	Vary: Accept
