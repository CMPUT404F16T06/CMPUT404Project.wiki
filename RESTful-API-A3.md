**/socialnet/authors/create/**

- It used to create a new author (author sign up) on the server.
- It returned a JSON.
- JSON file contains:
   * "id"
   * "username"
   * "password"
   * "email"
  * "first_name"
  * "last_name"
   * "avatar"
  * "host"
  * "github"
  * "date_created"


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

after author fill out the sign up information on the html, it would return:

      POST /socialnet/authors/create/

	HTTP 201 Created
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"id": "ae89f5ec-2502-4244-a579-cee6c83a9c17",
		"username": "Annnnny",
		"password": "pbkdf2_sha256$30000$ECi8rhdXVWgL$7kGgXAb52ERe3x8Kd5faUqh0wtFxcW4I2mPRp85PYk0=",
		"email": "annnny@live.com",
		"first_name": "Annnny",
		"last_name": "P",
		"github": "cebjrv.com",
		"avatar": "",
		"date_created": "2016-11-22T13:07:02.354601Z",
		"host": "http://127.0.0.1:8000/socialnet/authors/ae89f5ec-2502-4244-a579-cee6c83a9c17/"
	}



