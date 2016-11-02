### Posts:





http://127.0.0.1:8000/socialnet/authors/1/

### Authors:

**/authors**
http://127.0.0.1:8000/socialnet/authors/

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



