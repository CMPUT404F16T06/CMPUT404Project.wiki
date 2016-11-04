 **/socialnet/authors/create/**

- It used to create an user. User need to  fill out username, password, email, first name, last name, github and avatar in html form.
- It send these data as a JSON file to the server.
- Server returned a message.
- JSON file contains:
  * "username"
  * "password"
  * "email"
  * "first_name"
  * "last_name"
  * "github"
  * "avatar"
 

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

After the user fill out the form, and submit, it would return:


