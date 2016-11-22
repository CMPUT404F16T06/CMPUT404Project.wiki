http://www.django-rest-framework.org/topics/documenting-your-api/

# restful API documentation

### Posts
1. [list of all posts public to you (/socialnet/posts/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P1)
2. [list of an single user's post public to you (/socialnet/authors/[author_id]/posts/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P2)
3. [list of an single post (/socialnet/posts/[post_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P3)
4. [create a post (/socialnet/posts/create/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P4)
5. [Edit a post (/socialnet/posts/[post_id]/update/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P5)
6. [delete a post (/socialnet/posts/[post_id]/destroy/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P6)


### Comments
1. [list of all comments (/socialnet/comments/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C1) ?-
2. [list of one author's comments (/socialnet/comments/[author_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C2)
3. [make a new comment (/socialnet/comments/[post_id]/comments/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C3)
4. [delete a comment (/social/comments/[comment_id]/destroy/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C4)


### Friends
1. [list of all friend for you (/socialnet/authors/[author_id]/network/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F1)
2. [list of friend requests of yours (/socialnet/authors/friend_requests/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F2) ?-
3. [a single friend's all post (/socialnet/authors/[author_id]/posts/)] (https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F3)
4. [unfollow an author (/socialnet/authors/friends/unfriend/[[id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F4)
5. [follow an author (/socialnet/authors/friend_request/[id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F5)
6. [(admin only) list of friend request (/socialnet/authors/friends/friend_requests/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F6)
7. [(admin only) accept friend request (/socialnet/authors/friend_request/accept/[id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F7)
8. [(admin only) reject friend request (/socialnet/authors/friend_request/reject/[id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F8)

### Authors
1. [(admin only) list of authors (/socialnet/authors/)] (https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A1)
2. [get an single author (/socialnet/authors/[author_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A2)
3. [create an author (/socialnet/authors/create/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A3)
4. [update author info (/socialnet/authors/[author_id]/update/](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A4)
5. [get current author's info (/socialnet/authors/[author_id]/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A5) ?

### Authentication
- [Authentication(/socialnet/auth/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-Auth)

### database management
- [admin management(/admin/)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-db)

### github activity
- [get github activity(https://api.github.com/users/[username]/events/)] (https:///github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-github)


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


