 **/socialnet/auth/**

- It used to test login for author.
- It send username and password to the server.
- Server returned a JSON file.
- JSON file contains:
  * "id"
  * "firstname"
  * "lastname"
  * "github"
  * "avatar"
  * "friends"
  * "email"
 

Method: 

    POST


Example: (http://127.0.0.1:8000//socialnet/auth/)


    GET /socialnet/auth/

    HTTP 405 Method Not Allowed
    Allow: POST, OPTIONS
    Content-Type: application/json
    Vary: Accept

   {
       "detail": "Method \"GET\" not allowed."
   }


After the user made the post, it would return:

        POST /socialnet/auth/


	HTTP 200 OK
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"username": "admin",
		"password": "password123",
		"author": {
		    "id": 1,
		    "first_name": "",
		    "last_name": "",
		    "github": "github.com/admin",
		    "avatar": null,
		    "friends": [],
		    "email": "admin@gmail.com"
		}
	}
	



