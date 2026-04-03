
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

The user logs into the application.After logging in, the user selects a file to upload.The application sends the file to the server using a POST API request.The server receives the request and performs validation on the uploaded file.If the file passes validation, it is successfully stored on the server.The server returns a 200 OK response for a successful upload.If the file fails validation or any error occurs during processing, the server returns a 400 Bad Request responses.
