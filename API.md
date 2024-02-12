# Testing API Calls
Tech-At-Hub uses "SwaggerUI," a tool that provides interactive API documentation. To access the API documentation, [run the backend in VS Code](https://github.com/Tech-Nc-State/tech-at-hub/wiki/Environment-Setup-2023#back-end). To make API calls in SwaggerUI, click on the endpoint you wish to call and then click the "Try it out" button. Fill in the required fields and click "Execute." The backend's response will be displayed in the "Response Body" section below.

## Authorizing
Some API calls require authorization. To authorize, first create a local user. This can be done by navigating to the ["POST /User" endpoint](#UserController) and filling in the required fields appropriately. If you have previously created a local user and remember the login credentials, you do not need to create a new one. To authorize yourself, obtain an authorization token from the ["POST /Auth/login" endpoint](#AuthController). Enter the username and password of the local user, and the response body will provide a valid authorization token. Copy this token. Then, go to the top right of the webpage and click the green "Authorize" button (it should display an open lock if you are not already authorized).

![image](https://github.com/Tech-Nc-State/tech-at-hub/assets/65315271/ce9907f0-bcc1-4436-87ad-5cc127491261)

In the popup window, type "Bearer," followed by a space, and then paste your authorization token. Click "Authorize" to complete the process.



# AuthController

```
POST /Auth/login
{
  "username": "string",
  "password": "string"
}

Authorized - No
Description - Exchanges a users username and password for a JWT token.

Returns
----------------------
200 - Success
{
  "token": "string",
  "expiration": "string"
}

404 - Not Found
401 - Unauthorized
{
“type”: “string”,
“title”:  “string”,
“Status”: int,
“traceId”: “string”
}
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
201 - Created
401 - Unauthorized

```





# RepositoryController

```
POST /Repository
Authorization: Bearer <token>
{
    "name": "string",
    "isPublic": boolean
}


Authorized - Yes
Description - Creates a new repository on the server for a specific user.

Returns
----------------------
200 - Success
{
  "id": 1,
  "name": "string",
  "owner": "string",
  "ownerId": 2,
  "isPublic": true,
  "issues": []
}

404 - Not Found
401 - Unauthorized
400 - Bad Request
"Repo with that name already exists for current user."

```

```
GET /Repository/{Username}/{RepoName}/branches
{
    "name": "string",
    "isPublic": boolean
}


Authorized - Sometimes, if the repository is not public
Description - Returns the branches of a users repository in an array.

Returns
----------------------
200 - Success
[
  {
    "name": "string",
    "hash": "string"
  }
]

401 - Unauthorized
404 - Not Found
```

```
GET /Repository/{Username}/{RepoName}/listing

{
"Username": "string",
"RepoName": "string"
}

Authorized - Sometimes, if the repository is not public
Description - Returns the folders and files inside of a users repository

Returns
----------------------
200 - Success
[
  {
    "name": "string",
    "isDirectory": true
  }
]

401 - Unauthorized
404 - Not Found
```

```
GET /Repository/{Username}/{RepoName}/tags

{
    "Username": "string",
    "RepoName": "string"
}

Authorized - Sometimes, if the repository is not public
Description - Returns the tags of a repository in an array.

Returns
----------------------
200 - Success
[
  {
    "name": "string",
    "hash": "string"
  }
]

401 - Unauthorized
404 - Not Found
```


```
GET /Repository/{UserName}/{RepoName}/{BranchName}/{FilePath}
{
    "name": "string",
    "repoName": "string",
    "branchName": "string",
    "filePath": "string"
}


Authorized - Sometimes, if the repository is not public
Description - Returns specific file(s) inside of a directory

Returns
----------------------
200 - Success
[
  {
    "name": "string",
    "hash": "string"
  }
]

401 - Unauthorized
404 - Not Found
```


```
Repository Return Object layout:

{
  "id": 0,
  "name": "string",
  "owner": {
    "id": 0,
    "username": "string",
    "password": "string",
    "salt": "string",
    "email": "string",
    "firstName": "string",
    "lastName": "string",
    "description": "string",
    "profilePicturePath": "string",
    "birthDate": "2024-01-29T22:49:38.732Z",
    "lastLoginAttempt": "2024-01-29T22:49:38.732Z",
    "lastLoginAttemptIp": "string"
  },
  "ownerId": 0,
  "isPublic": true,
  "issues": [
    {
      "id": 0,
      "issueTitle": "string",
      "authorId": 0,
      "repositoryId": 0,
      "activity": "string",
      "buildInfo": "string",
      "summary": "string",
      "stepsToReproduce": "string",
      "expectedResults": "string",
      "actualResults": "string",
      "comments": [
        {
          "id": 0,
          "body": "string"
        }
      ],
      "assignees": [
        {
          "id": 0,
          "username": "string",
          "password": "string",
          "salt": "string",
          "email": "string",
          "firstName": "string",
          "lastName": "string",
          "description": "string",
          "profilePicturePath": "string",
          "birthDate": "2024-01-29T22:49:38.732Z",
          "lastLoginAttempt": "2024-01-29T22:49:38.732Z",
          "lastLoginAttemptIp": "string"
        }
      ],
      "labels": [
        {
          "id": 0,
          "labelTitle": 0,
          "color": 0
        }
      ]
    }
  ]
}
```

# UserController
```
GET /user/{id}
{
    'id': 0
}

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
Description - Creates a new user. Usernames must be unique. Email must be valid (string@string.(com/edu)) only special character string can contain is '.'
Password must meet requirments 
 - longer than 8 characters
 - Contains capital letter
 - includes symbol
birthdate must be in valid format MM/DD/YYY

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
POST /user/password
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

```
GET /user/{username}/profilepicture
{
    "username": string
}

Authorized - no
Description - Gets the a users profile picture as a jpeg image. 


Returns
----------------------
200 - Ok
400 - Bad Request
"The username is not found"
```

```
POST /user/me/profilepicture
Authorization: Bearer <token>


Authorized - yes
Description - updates the current users profile picture with a new image


Returns
----------------------
200 - Ok
400 - Bad Request
401 - Unauthorized
```
