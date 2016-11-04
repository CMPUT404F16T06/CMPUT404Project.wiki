 **/socialnet/posts/[post_id]**

- It used to get a single posts.
- It returned a JSON.
- JSON file contains:
  * "id"
  * "published_date"
  * "author"
  * "text"
  * "public"
  * "first_name"
  * "last_name"
  * "comments"

Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/posts/18/)

	GET /socialnet/posts/18/


	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": 18,
		"published_date": "2016-11-01T13:14:10.164000Z",
		"author": 1,
		"text": "My name is Admin and im new here. Help me!",
		"public": true,
		"first_name": "",
		"last_name": "",
		"comments": []
	}

