All calls that the smort api has available. 
! Warning All these calls except Create account and Login need a jwt auth token in the header of the api call.  ```Bearer {JWT token}```!

# No body or Parameters

All these Api calls use the jwt token for the functions.

## DeleteUser

Location: {Ip/Host}:{Port}/users/DeleteUser

Type: Delete

## GetMyProfile

Location: {Ip/Host}:{Port}/users/GetMyProfile

Type: Get

# JSON Body calls

## CreateAccount

Location: {Ip/Host}:{Port}/users/CreateAccount 

Type: Post

body:

```JSON
{
  "email": "string",
  "password": "string",
  "username": "string",
  "profilePicture": "string"
}
```

## Login

Location: {Ip/Host}:{Port}/users/Login

Type: Post

body:

```JSON
{
  "email": "string",
  "password": "string"
}
```
## ReportUser

Location: {Ip/Host}:{Port}/users/ReportUser

Type: Post

body:

```JSON
{
  "email": "string",
  "password": "string"
}
```

## FollowUser

Location: {Ip/Host}:{Port}/users/FollowUser

Type: Post

body:

```JSON
{
  "id": 0,
  "name": "string"
}
```

## UnFollowUser

Location: {Ip/Host}:{Port}/users/UnFollowUser

Type: Delete

body:

```JSON
{
  "id": 0,
  "name": "string"
}
```

## GetUserDataSimpel

Location: {Ip/Host}:{Port}/users/GetUserDataSimpel

Type: Post

body:

```JSON
{
  "id": 0,
  "name": "string"
}
```

## GetUserDataProfile

Location: {Ip/Host}:{Port}/users/GetUserDataProfile

Type: Post

body:

```JSON
{
  "id": 0,
  "name": "string"
}
```

# parameter calls

## ChangePassword

Location: {Ip/Host}:{Port}/users/ChangePassword

Type: Put

Parameter: Password (String)

## ChangeEmail

Location: {Ip/Host}:{Port}/users/ChangeEmail

Type: Put

Parameter: Email(String)

## ChangeProfilePicture

Location: {Ip/Host}:{Port}/users/ChangeProfilePicture

Type: Put

Parameter: Profile picture (Byte[])

## ChangeUsername

Location: {Ip/Host}:{Port}/users/ChangeUsername

Type: Put

Parameter: Username (string)