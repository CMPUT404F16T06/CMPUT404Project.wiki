 **/socialnet/posts/[post_id]**

- It used to get a single posts by post id.
- It returned a JSON.
- JSON file contains:
  + "count"
  + "next"
  + "previous"
  + "results" 

  and in each "results" it contains:
   * "id"
   * "published"
  * "title"
  * "description"
  * "content_type"
  * "content"
  * "host"
  * "author"
  * "comments"
  * "visibility"
  * "image"

 and in each "author" it contains:
  * "id"
  * "first_name"
  * "last_name"
  * "avatar"
  * "host"
  * "github"

Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed/)


	GET /socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": "2f2dc665-6ebe-4fec-8501-789b703322ed",
		"published": "2016-11-21T05:51:12.735196Z",
		"title": "Public POst",
		"description": "test",
		"content_type": "text/plain",
		"content": "public post",
		"host": "http://127.0.0.1:8000/socialnet/",
		"author": {
		    "id": "d7eb3e2d-424b-4662-882e-8f412091e69a",
		    "first_name": "",
		    "last_name": "",
		    "avatar": "",
		    "host": "http://127.0.0.1:8000/socialnet/",
		    "github": "admin"
		},
		"comments": [],
		"visibility": true,
		"image": ""
	}

