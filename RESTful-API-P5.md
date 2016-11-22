 **/socialnet/posts/[post_id]/update/**

- It used to let the author edit their own post.
- It send a JSON file to the server.
- JSON file contains:
  * "id"
  * "title"
  * "description"
  * "content_type"
  * "content"
  * "image"
  * "visibility"
 

Method: 

    PUT


Example: (http://127.0.0.1:8000/socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed/update/)

	GET /socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed/update/


	HTTP 405 Method Not Allowed
	Allow: PUT, PATCH, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

After the user enter the edited text, it will show:

       PUT /socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed/update/

	HTTP 200 OK
	Allow: PUT, PATCH, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": "2f2dc665-6ebe-4fec-8501-789b703322ed",
		"title": "throw back wednesday",
		"description": "having fun",
		"content_type": "text/plain",
		"content": "hahahhaha",
		"image": "",
		"visibility": true
	}




