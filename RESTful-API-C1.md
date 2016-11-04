**/socialnet/comments**

- It used to get a single posts.
- It returned a JSON.
- JSON file contains:
  + "count"
  + "next"
  + "previous"
  + "results" 

  and in each "results" it contains:
   * "id"
   * "post"
  * "author"
  * "text"

 and in each "author" it contains:
  * "avatar"
  * "first_name"
  * "last_name"


Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/comments/)

GET /socialnet/comments/


HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": 3,
            "post": 21,
            "author": {
                "first_name": "",
                "last_name": "",
                "avatar": null
            },
            "text": "I am commenting using rest on the url socialnet/posts/21/comments/create."
        },
        {
            "id": 4,
            "post": 24,
            "author": {
                "first_name": "",
                "last_name": "",
                "avatar": null
            },
            "text": "Commenting in my own private post."
        }
    ]
}

