**/socialnet/authors/[author_id]**

- It ask current author to enter username and password to get his/her own info on the server.
- There is no local cookie has data about info, and use authentication to get the info.
- It returned a JSON.
- JSON file contains:
   * "id"
  * "first_name"
  * "last_name"
   * "avatar"
  * "host"
  * "github"


Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/d7eb3e2d-424b-4662-882e-8f412091e69a/)

     GET /socialnet/authors/d7eb3e2d-424b-4662-882e-8f412091e69a/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": "d7eb3e2d-424b-4662-882e-8f412091e69a",
		"first_name": "",
		"last_name": "",
		"avatar": "",
		"host": "http://127.0.0.1:8000/socialnet/",
		"github": "admin"
	}
