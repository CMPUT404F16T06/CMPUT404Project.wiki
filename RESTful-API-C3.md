**/socialnet/comments/[comment_id]/**

- It used to show the info of a comments for the given comment_id on the server.
- It returned a JSON.
- JSON file contains:
  * "author"
  * "comment"
  * "pubdate"
  * "id"
  * "content_type"

  and each author contains:
  * "id"
  * "host"
  * "first_name"
  * "last_name"
  * "avatar"

Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/comments/c675748c-1d0a-46cc-95b7-145ad17b1f92/)

       GET /socialnet/comments/c675748c-1d0a-46cc-95b7-145ad17b1f92/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"author": {
		    "id": "d7eb3e2d-424b-4662-882e-8f412091e69a",
		    "host": "http://127.0.0.1:8000/socialnet/",
		    "first_name": "",
		    "last_name": "",
		    "avatar": ""
		},
		"comment": "GREATTTTT!!",
		"pubdate": "2016-11-22T09:07:32.918290Z",
		"id": "c675748c-1d0a-46cc-95b7-145ad17b1f92",
		"content_type": "text/plain"
	}



