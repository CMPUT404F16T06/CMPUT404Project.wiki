**/socialnet/posts/[post_id]/destroy**

- It used to let the author delete their own post.
- It send a DELETE request to the server.
 

Method: 

    DELETE


Example: (http://127.0.0.1:8000/socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed//destroy/)



	GET /socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed//destroy/


	HTTP 405 Method Not Allowed
	Allow: DELETE, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

After the user delete, it would show:

        DELETE /socialnet/posts/18/destroy/

	HTTP 204 No Content
	Allow: DELETE, OPTIONS
	Content-Type: application/json
	Vary: Accept

