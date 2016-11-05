**/socialnet/authors/friend_requests/**

- It used to get the list of the current author's friend request.
- It returned a JSON.
- JSON file contains:
   * "coount"
   * "next"
   * "previous"
   * "result"
  
   and in "result" it contains 
   * "friend_requests"

Method: 

    GET


Example: (http://127.0.0.1:8000/socialnet/authors/friend_requests/)

	GET /socialnet/authors/friend_requests/


	HTTP 200 OK
	Allow: GET, PUT, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"count": 1,
		"next": null,
		"previous": null,
		"results": [
		    {
		        "friend_requests": []
		    }
		]
	}
