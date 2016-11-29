**/friendrequest**

- It used to make a friend request.
- It returned a JSON.
- JSON file contains:
   + "count"
   + "next"
   + "previous"
   + "results"

   and each "results" contains: 
   + "sender"
   + "receiver"
  
   and each "sender" and "receiver" contains:
   + "displayName"
   + "id"
   + "host"
   + "url"
   + "github"
   + "is_local"

Method: 

    GET


Example: 


	GET /friendrequest

	HTTP 405 Method Not Allowed
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

after the 