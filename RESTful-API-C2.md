**/socialnet/comments/[post_id]/comments/)**

- It used to make a new comments for the given post_id on the server.
- It returned a JSON.
- JSON file contains:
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


Example: (http://127.0.0.1:8000/socialnet/comments/3/)