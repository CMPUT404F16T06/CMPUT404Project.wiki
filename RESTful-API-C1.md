**/socialnet/posts/[post_id]/comments/create/)**

- It used to make a new comments for the given post_id on the server.
- It returned a JSON.
- JSON file contains:
   * "id"
   * "comment"
  * "content-type"


Method: 

    POST


Example: (http://127.0.0.1:8000/socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed/comments/create/)


	GET /socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed/comments/create/

	HTTP 405 Method Not Allowed
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

after author enter the comment in html, it would return:

        POST /socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed/comments/create/

	HTTP 201 Created
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": "c675748c-1d0a-46cc-95b7-145ad17b1f92",
		"comment": "GREATTTTT!!",
		"content_type": "text/plain"
	}
