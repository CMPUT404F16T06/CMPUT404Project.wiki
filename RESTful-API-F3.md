**/socialnet/authors/[author_id]/posts/**

- It used to get the list of the current author's friend's all post.
- It returned a JSON.
- JSON file contains:
   * "count"
   * "next"
   * "previous"
   * "result"


Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/posts/)

GET /socialnet/authors/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/posts/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"count": 0,
		"next": null,
		"previous": null,
		"results": []
	}

