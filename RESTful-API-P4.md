 **/socialnet/posts/create/**

- It used to create a post for the current author. User need to  fill out text in html form.
- It send these data as a JSON file to the server.
- Server returned a message.
- JSON file contains:
  * "title"
  * "description"
  * "content_text"
  * "content"
  * "Image"
  * "Visibility"
 

Method: 

    POST


Example: (http://127.0.0.1:8000/socialnet/posts/create/)

	

    GET /socialnet/posts/create/

    HTTP 405 Method Not Allowed
    Allow: POST, OPTIONS
    Content-Type: application/json
    Vary: Accept

    {
        "detail": "Method \"GET\" not allowed."
    }



After the user made the post, it would return:

        POST /socialnet/posts/create/

	HTTP 201 Created
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept


