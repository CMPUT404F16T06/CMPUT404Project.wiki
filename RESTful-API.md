http://www.django-rest-framework.org/topics/documenting-your-api/

# restful API documentation

### Posts
1. [list of all posts public to you (/socialnet/posts/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P1)
2. [list of an single user's post public to you (/socialnet/authors/[author_id]/posts/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P2)
3. [list of an single post (/socialnet/posts/[post_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P3)
4. [create a post (/socialnet/authors/create/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P4)
5. [Update a post (/socialnet/posts/[post_id]/update/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P5)
6. [delete a post (/socialnet/posts/[post_id]/destroy/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P6)

### Comments
1. [list of all comments (/socialnet/comments/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C1)
2. [list of one author's comments (/socialnet/comments/[author_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C2)

### Friends
1. [list of all friend for you (/socialnet/authors/[author_id]/friends/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F1)
2. [list of friend requests of yours (/socialnet/authors/friend_requests/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F2)

### Authors
1. [(admin only) list of authors (/socialnet/authors/)] (https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A1)
2. [list of an single author (/socialnet/authors/[author_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A2)
3. [create an author (/socialnet/authors/create/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A3)

### Authentication
- [Authentication(/socialnet/auth/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-Auth)

### database management
- [admin management(/admin/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-db)


---------------------------------------------------------
###Joshua's example for doc:

/posts/<post_id>

used to get the contents of post
<post_id> is the id number of the post, and it's required.
It returns a JSON. The JSON has x,y,z

Here's an example.

GET /posts/18 HTTP/1.1
Header: Value

200 OK...

JSON


