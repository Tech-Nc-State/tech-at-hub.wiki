## UserController
```
GET /user/{id}

Authorized - No
Description - Gets a user by ID. This endpoint is unauthorized and hides sensitive fields from the caller.

Parameters
----------------------
id - ID of the user to retrieve

Returns
----------------------
200 - Ok
{
  "id": 0,
  "username": "string",
  "password": null,
  "salt": null,
  "email": null,
  "firstName": "string",
  "lastName": "string",
  "description": "string",
  "profilePicturePath": "string",
  "birthDate": MinValue
}

404 - Not Found
"A user with that ID does not exist."
```

```
GET /user/me
Authorization: Bearer <token>

Authorized - No
Description - Gets the user who made the request. If the current user is unauthenticated, returns null.

Parameters
----------------------
token - Optional. The authentication token to identify the current user. If omitted, null is returned.

Returns
----------------------
200 - Ok
{
  "id": 0,
  "username": "string",
  "password": null,
  "salt": null,
  "email": "string",
  "firstName": "string",
  "lastName": "string",
  "description": "string",
  "profilePicturePath": "string",
  "birthDate": "string"
}
```

```
POST /user
{
  "firstName": "string",
  "lastName": "string",
  "username": "string",
  "password": "string",
  "email": "string",
  "birthDate": "string"
}

Authorized - No
Description - Creates a new user. Usernames must be unique.

Returns
----------------------
200 - Ok
{
  "id": 0,
  "username": "string",
  "password": null,
  "salt": null,
  "email": "string",
  "firstName": "string",
  "lastName": "string",
  "description": "string",
  "profilePicturePath": "string",
  "birthDate": "string"
}

400 - Bad Request
"That username already exists."
"Invalid Email."
"Invalid birth data."
"Password must be at least 8 characters."
```

```
PUT /user
Authorization: Bearer <token>
{
  "userName": "string",
  "oldPassword": "string",
  "newPassword": "string",
  "newPasswordRetyped": "string"
}

Authorized - Yes
Description - Changes a users password.

Parameters
----------------------
token - The authentication token to identify the current user.

Returns
----------------------
200 - Ok
409 - Conflict
"Incorrect password." - User entered the wrong current password.
"The retyped password does not match the initial new password!"
```

## AuthController

```
POST /auth/login
{
  "username": "string",
  "password": "string"
}

Authorized - No
Description - Exchanges a users username and password for a JWT token.

Returns
----------------------
200 - Ok
{
  "token": "string",
  "expiration": "string"
}

404 - Not Found
401 - Unauthorized
```

```
GET /auth/gitclient
Authorization: Basic <credentials>

Authorized - Sometimes
Description - Authorizes a user attempting to access our service using the git command line.

Parameters
----------------------
credentials - Base64 encoded username:password. If the user is accessing a private or readonly repository, this is required. Otherwise, it will not be needed.

Returns
----------------------
401 - Unauthorized
201 - Created
```

## RepositoryController
Be warned that the documentation from here on is Work in Progress.

Status: The POST is accurate.
Note that the endpointer will start with `/respository` instead of `/repositories`

```
POST /repositories
Authorization: Bearer <token>
"string"

Authorized - Yes
Description - Creates a new repository on the server.

Returns
----------------------
200 - Ok
<empty object>

404 - Not Found
401 - Unauthorized
```

```
GET /respositories/{repoName}/branches/
Authorization: Bearer <token>

Authorized - Yes (if private)
Description - Gets all the branches for the selected repository.

Returns
----------------------
200 - Ok
{
  // TODO
}

404 - Not Found
401 - Unauthorized
```