**/socialnet/comments/[author_id]**

- It used to get all the content of comments for the given author_id on the server.
- It returned a JSON.
- JSON file contains:
   * "id"
   * "post"
  * "author"
  * "text"

 and in each "author" it contains:
  * "avatar"
  * "first_name"
  * "last_name"


Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/comments/3/)



	GET /socialnet/comments/3/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": 3,
		"post": 21,
		"author": {
		    "first_name": "",
		    "last_name": "",
		    "avatar": null
		},
		"text": "I am commenting using rest on the url socialnet/posts/21/comments/create."
	}
