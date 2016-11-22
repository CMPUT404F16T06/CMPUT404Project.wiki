**/socialnet/authors/[author_id]/posts/**

- It used to get the list of the current author's friend's all post.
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


Example: (http://127.0.0.1:8000/socialnet/authors/ae89f5ec-2502-4244-a579-cee6c83a9c17/posts/)


    GET /socialnet/authors/ae89f5ec-2502-4244-a579-cee6c83a9c17/posts/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"count": 1,
		"next": null,
		"previous": null,
		"results": [
		    {
		        "id": "2f2dc665-6ebe-4fec-8501-789b703322ed",
		        "published": "2016-11-21T05:51:12.735196Z",
		        "title": "throw back wednesday",
		        "description": "having fun",
		        "content_type": "text/plain",
		        "content": "hahahhaha",
		        "host": "http://127.0.0.1:8000/socialnet/",
		        "author": {
		            "id": "ae89f5ec-2502-4244-a579-cee6c83a9c17",
		            "first_name": "Annnny",
		            "last_name": "P",
		            "avatar": "",
		            "host": "http://127.0.0.1:8000/socialnet/authors/ae89f5ec-2502-4244-a579-cee6c83a9c17/",
		            "github": "zxcn.com"
		        },
		        "comments": [],
		        "visibility": true,
		        "image": ""
		    }
		]
	}

