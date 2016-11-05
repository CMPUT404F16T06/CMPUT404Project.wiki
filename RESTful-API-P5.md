 **/socialnet/posts/[post_id]/update/**

- It used to let the author edit their own post.
- It send a JSON file to the server.
- JSON file contains:
  * "text"
  * "id"
 

Method: 

    PUT


Example: (http://127.0.0.1:8000/socialnet/posts/18/update/)

	GET /socialnet/posts/18/update/


	HTTP 405 Method Not Allowed
	Allow: PUT, PATCH, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

After the user enter the edited text, it will show:


	PUT /socialnet/posts/18/update/

	HTTP 200 OK
	Allow: PUT, PATCH, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": 18,
		"published_date": "2016-11-01T13:14:10.164000Z",
		"text": "vgku",
		"public": true
	}



