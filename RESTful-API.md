### Posts:





http://127.0.0.1:8000/socialnet/authors/1/

### Authors:

**/authors**
http://127.0.0.1:8000/socialnet/authors/



	GET /socialnet/authors/

	HTTP 200 OK
	Allow: GET, HEAD, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"count": 4,
		"next": null,
		"previous": null,
		"results": [
		    {
		        "id": 1,
		        "first_name": "",
		        "last_name": "",
		        "github": "github.com/admin",
		        "avatar": null,
		        "friends": [],
		        "email": "admin@gmail.com"
		    },
		    {
		        "id": 2,
		        "first_name": "",
		        "last_name": "",
		        "github": "github.com/user2",
		        "avatar": null,
		        "friends": [],
		        "email": ""
		    },
		    {
		        "id": 3,
		        "first_name": "Mac",
		        "last_name": "Donalds",
		        "github": "user3.com/macdonalds",
		        "avatar": null,
		        "friends": [],
		        "email": "user3@email.com"
		    },
		    {
		        "id": 4,
		        "first_name": "Burger",
		        "last_name": "King",
		        "github": "burgerki",
		        "avatar": null,
		        "friends": [],
		        "email": "user4@email.com"
		    }
		]
	}

**/authors/{author_id}**
http://127.0.0.1:8000/socialnet/authors/1

    GET /socialnet/authors/1/

    HTTP 200 OK
    Allow: GET, HEAD, OPTIONS
    Content-Type: application/json
    Vary: Accept

    {
        "id": 1,
        "first_name": "",
        "last_name": "",
        "github": "github.com/admin",
        "avatar": null,
        "friends": [],
        "email": "admin@gmail.com"
     }



