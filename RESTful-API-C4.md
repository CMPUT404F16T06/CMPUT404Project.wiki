**/posts/[post_id]/comments**  (missing)

- It used to access the comments for the given post_id on the server.
- It returned a JSON.
- JSON file contains:
  * "author"
  * "comment"
  * "pubdate"
  * "id"
  * "content_type"

  and each author contains:
  * "id"
  * "host"
  * "first_name"
  * "last_name"
  * "avatar"


Optional parameter:

   * ?page={integer}

        The page you want to see now and it's less than or equal to the total number of pages the server has.

        example url: http://127.0.0.1:8000/socialnet/posts/?page=2 (shows page 2)

   * ?page={integer}&size={integer} 

        The page you want to see now, and each page shows exactly the number of comments you request in the size.

        example url: http://127.0.0.1:8000/socialnet/posts/?page=2&size=5 (shows page 2, and each page has 5 posts)

Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/posts/2f2dc665-6ebe-4fec-8501-789b703322ed/comments)