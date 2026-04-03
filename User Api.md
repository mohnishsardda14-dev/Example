
# User Authentication & File Upload

This document will provide description to developers about the App login & file uploading APIs

##Endpoint
Example:https://example.com/api/login

##Method
POST

##Header
Content-type:application/json

##Request
''JSON
{"username":"Mohnish",
"password":"1234"
}

##Response (Error)
''JSON
{"status":"Error",
"message":"Invalid Login Credentials",
"code":401
}

##Response (Sucess)
''JSON
{"status":"Sucess",
"token":"ABC123",
"message":"Login Sucess",
"code":200
}

Login API Flow

The user opens the application and clicks on the Login button.The login form is displayed, where the user enters their username and password.Upon submission, a login API request is sent to the server with the entered credentials.The server processes the request and verifies the credentials against the database.If the credentials are valid, the server returns a 200 OK response indicating successful authentication.If the credentials are invalid, the server returns a 401. Unauthorized response indicating authentication failure.

## Endpoint
Example: https://example.com/api/File Upload

## Method
POST

## Header 
Content Type: application/json

##Request
''JSON
{"file_name":"Doc.pdf",
"file_type":"pdf",
"file_size":"2048",
"file_data":"File content is converted to Base64 format OR Multifile"}

##Response (Error)
{"status":"Error",
"file_name":"doc.pdf",
"message":"Invallid File type",
"code": 400
}

##Response (Sucess)
{"status":"Sucess",
"file_name":"doc.pdf",
"message":"File upload sucess full",
"code": 200,
"file_id":"12345",
"file_URL":"https://example.com/api/file/12345"
}

File Upload API Flow

The user logs into the application.After logging in, the user selects a file to upload.The application sends the file to the server using a POST API request.The server receives the request and performs validation on the uploaded file.If the file passes validation, it is successfully stored on the server.The server returns a 200 OK response for a successful upload.If the file fails validation or any error occurs during processing, the server returns a 400 Bad Request response.# HTTPS Verbs Example

This document will provide description to developers about the all other Methods of API

##Endpoint
Example:https://example.com/GET/api/user/5201

##Method
GET

##Header
Content-type:application/json

##Response (Success)
''JSON
{"user ID":"5201",
"username":"Mohnish",
"email":"mohnish24@gmail.com"
"code":200
}

##Response (Error)
''JSON
{"status":"Error",
"message":"User not found",
"code":404
}

User Details Retrieval API Flow

The server receives a request to fetch user details.
The server processes the request and retrieves the required data from the database.
If the user is found, the server returns a successful response with the user details (200 OK).
If the user is not found, the server returns an error response (404 Not Found or appropriate error code).

##Endpoint
Example:https://example.com/PUT/api/user/5201

##Method
PUT

##Header
Content-type:application/json

##Request
''JSON
{"new_name":"Mohnish",
}

##Response (Success)
''JSON
{"status":"Success",
"message":"New name updated for the user",
"code":200
}

##Response (Error)
''JSON
{"status":"Error",
"message":"Invalid name type",
"code":404
}

Update User Name API Flow

The server receives a request to update the user’s name.
The server processes the request and searches for the user in the database.
If the user is found, the server updates the name in the database.
The server returns a 200 OK response indicating the update was successful.
If the user is not found, the server returns an error response (404 Not Found).

##Endpoint
Example:https://example.com/DELETE/api/user/5201

##Method
DELETE

##Header
Content-type:application/json

##Response (Success)
''JSON
''JSON
{"status":"Success",
"message":"User record deleted",
"code":200
}

##Response (Error)
''JSON
{"status":"Error",
"message":"User not found",
"code":404
}

Delete User API Flow

The server receives a request to delete a user record.
The server processes the request and searches for the user in the database.
If the user is found, the server deletes the user record from the database.
The server returns a 200 OK response indicating successful deletion.
If the user is not found, the server returns an error response (404 Not Found).