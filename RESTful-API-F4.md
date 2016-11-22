**/socialnet/authors/friends/unfriend/[author_id]/**

- It used to remove a friend so our status is not friend anymore.
- It returned a JSON.
- JSON file contains:
   * "detail"



Method: 

    DELETE


Example: (http://127.0.0.1:8000/socialnet/authors/friends/unfriend/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/)

    GET /socialnet/authors/friends/unfriend/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/

	HTTP 405 Method Not Allowed
	Allow: DELETE, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}


after the author delete, it would return: 

    DELETE /socialnet/authors/friends/unfriend/b84a4212-ad1a-492a-b6d9-dea4a18ed56d/

	HTTP 202 Accepted
	Allow: DELETE, OPTIONS
	Content-Type: application/json
	Vary: Accept

