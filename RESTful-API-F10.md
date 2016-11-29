**/friendrequest**

- It used to make a friend request. 
- It would show the friend request we send to other node, and other node's friend request to us would also shows in here.

Method: 

    POST


Example: 


	GET /friendrequest

	HTTP 405 Method Not Allowed
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	{
		"detail": "Method \"GET\" not allowed."
	}

after the author send the request, it would return:


	POST /friendrequest

	HTTP 200 OK
	Allow: POST, OPTIONS
	Content-Type: application/json
	Vary: Accept

	[
	    "<!DOCTYPE html>\n\t<html>\n\t  <head>\n\t\t<meta charset=\"utf-8\">\n\t\t<title>Application Error | Heroku</title>\n\t\t<link rel=\"shortcut ico",
	    "n\" type=\"image/x-icon\" href=\"https://www.herokucdn.com/favicon.ico\">\n\t\t<style media=\"screen\">\n\t\t  html,body,iframe {\n\t\t\tmargin: ",
	    "0;\n\t\t\tpadding: 0;\n\t\t  }\n\t\t  html,body {\n\t\t\theight: 100%;\n\t\t\toverflow: hidden;\n\t\t  }\n\t\t  iframe {\n\t\t\twidth: 100%;\n\t\t\theight: 100%",
	    ";\n\t\t\tborder: 0;\n\t\t  }\n\t\t</style>\n\t  </head>\n\t  <body>\n\t\t<iframe src=\"//www.herokucdn.com/error-pages/application-error.html\"></i",
	    "frame>\n\t  </body>\n\t</html>"
	]

