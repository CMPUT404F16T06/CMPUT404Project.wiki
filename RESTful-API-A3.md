 
**/socialnet/authors/create/**

- It used for user to create a author.
- It sends a JSON file to the server.
- And server response the message to show success or not.
- JSON file contains:
   * "username"
  * "password"
  * "first_name"
  * "last_name"
   * "avatar"
  * "github"
  * "email"


Method: 

    POST


Example: (http://127.0.0.1:8000/socialnet/authors/create/)

   GET /socialnet/authors/create/

	HTTP 405 Method Not Allowed
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

After the user fill out the form in html, it shows:

