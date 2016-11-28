**/posts/**

- It used to get the content of all the posts that public to the current author.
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


Optional parameter:

   * ?page={integer}

        The page you want to see now and it's less than or equal to the total number of pages the server has.

        example url: http://127.0.0.1:8000/socialnet/posts/?page=2 (shows page 2)

   * ?page={integer}&size={integer} 

        The page you want to see now, and each page shows exactly the number of post you request in the size.

        example url: http://127.0.0.1:8000/socialnet/posts/?page=2&size=5 (shows page 2, and each page has 5 posts)


Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/posts/)


    GET /socialnet/posts/


	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept


	{
		"count": 3,
		"next": null,
		"previous": null,
		"results": [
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
		    },
		    {
		        "id": "13482351-3719-4182-8487-5e85f794c3ef",
		        "published": "2016-11-21T06:15:04.129777Z",
		        "title": "I will travel to Japan",
		        "description": "dogs post",
		        "content_type": "text/plain",
		        "content": "It must be a nice place",
		        "host": "http://127.0.0.1:8000/socialnet/posts/13482351-3719-4182-8487-5e85f794c3ef/",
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
		    },
		    {
		        "id": "05b9d38d-21b6-4cf3-a1c0-8788100ba8a0",
		        "published": "2016-11-21T05:48:19.322557Z",
		        "title": "my new post",
		        "description": "posting",
		        "content_type": "text/plain",
		        "content": "test",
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
		        "visibility": false,
		        "image": ""
		    }
		]
	}
