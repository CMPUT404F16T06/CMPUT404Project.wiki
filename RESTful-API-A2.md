 
**/socialnet/posts/**

- This is only for admin. It used to get the list of all the authors on the server.
- It returned a JSON.
- JSON file contains:
   * "id"
  * "first_name"
  * "last_name"
   * "avatar"
  * "friends"
  * "github"
  * "email"


Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/3/)

	GET /socialnet/authors/3/


	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": 3,
		"first_name": "Mac",
		"last_name": "Donalds",
		"github": "user3.com/macdonalds",
		"avatar": null,
		"friends": [],
		"email": "user3@email.com"
	}

