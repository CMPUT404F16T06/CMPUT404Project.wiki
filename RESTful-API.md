http://www.django-rest-framework.org/topics/documenting-your-api/

-----------------------------------------------------------------------

### socialnets404.herokuapp.com/

- The heroku host our project in cloud.
- use the RESTful API url followed by this link to do all the web services.

----------------------------------------------------------------------

# restful API documentation

### Posts
1. [list of all posts public on the server (/posts)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P1)
2. [list of an single user's post public to you (/author/[author_id]/posts)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P2)
3. [list of an single post (/posts/[post_id])](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P3)
4. [create a post (/posts/create)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P4) 
5. [Edit a post (/posts/[post_id]/update)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P5) 
6. [delete a post (/posts/[post_id]/destroy)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P6)
7. [list of all posts that are visible to the currently authenticated user (/author/posts)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-P7)


### Comments
1. [access to the comments in a post and could also create comment (/posts/[post_id]/comments)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C1) 
2. [delete a comment (/comments/[comment_id]/destroy)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C2) 
3. [info of a comment (/comments/[commnet_id])](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-C3) 


### Friends
1. [list of all friend for you with detail info (/author/[author_id]/network)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F1)
2. [list of friend requests of yours (/author/friends/friend_requests)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F2)
3. [a single friend's all post (/author/[author_id]/posts)] (https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F3)
4. [to unfriend (/author/friends/unfriend/[author_id])](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F4)
5. [send local friend request (/author/friend_request/[author_id])](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F5)
6. [accept friend request (/author/friend_request/accept/[author_id])](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F6)
7. [reject friend request (/author/friend_request/reject/[author_id])](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F7)
8. [a list of friend of the requested author id (/friends/[author_id])](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F8)
9. [check if 2 authors are friends (/friends/[author_id1]/[author_id2])](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F9)
10. [send remote friend request to other nodes (/friendrequest)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-F10)


### Authors
1. [list of authors (/author)] (https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A1)
2. [get author info (/author/[author_id])](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A2)
3. [create an author (/author/create)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A3)
4. [update author info (/author/[author_id]/update)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-A4)


### node
1. [list of nodes (/nodes)] (https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-N1)
2. [create a node (/nodes/create)] (https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-N2)
3. [delete a node (/nodes/destroy/[node_id])] (https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-N3)

### Authentication
- [Authentication(/auth)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-Auth)

### Django admin page
- [django admin page(/admin)](https://github.com/CMPUT404F16T06/CMPUT404Project/wiki/RESTful-API-admin-page)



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