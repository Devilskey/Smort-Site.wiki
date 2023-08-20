All calls that the smort api has available. 
! Warning All these calls except Create account and Login need a jwt auth token in the header of the api call.  ```Bearer {JWT token}```!

# No body or Parameters

All these Api calls use the jwt token for the functions.

## GetVideoList

Location: {Ip/Host}:{Port}/Video/GetVideoList

Type: Get

returns: Json

## GetOneVideo

Location: {Ip/Host}:{Port}/Video/GetVideoList

Type: Get

returns: Json

## DeleteUser

Location: {Ip/Host}:{Port}/users/DeleteUser

Type: Delete

returns: String

## GetMyProfile

Location: {Ip/Host}:{Port}/users/GetMyProfile

Type: Get

returns: json

## MyFollowersAmount

Location: {Ip/Host}:{Port}/users/MyFollowersAmount

Type: Get

returns: int

# JSON Body calls

## UploadVideo

Location: {Ip/Host}:{Port}/Videos/UploadVideo 

Type: Post

body:

```JSON
{
  "fileName": "string",
  "mediaData": "string",
  "title": "string",
  "description": "string"
}
```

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

returns String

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

returns JWT token (String)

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

returns: string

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

returns: string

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

returns: string

## FollowersAmount

Location: {Ip/Host}:{Port}/users/UnFollowUser

Type: post

body:

```JSON
{
  "id": 0,
  "name": "string"
}
```

returns: int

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

returns: json (String)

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

returns json (String)

# parameter calls

## ChangePassword

Location: {Ip/Host}:{Port}/users/ChangePassword

Type: Put

returns String

Parameter: Password (String)

## ChangeEmail

Location: {Ip/Host}:{Port}/users/ChangeEmail

Type: Put

Parameter: Email(String)

returns String

## ChangeProfilePicture

Location: {Ip/Host}:{Port}/users/ChangeProfilePicture

Type: Put

Parameter: Profile picture (Byte[])

returns String

## ChangeUsername

Location: {Ip/Host}:{Port}/users/ChangeUsername

Type: Put

Parameter: Username (string)

returns String

## GetVideo

Location: {Ip/Host}:{Port}/Video/GetVideo

Type: Get

Parameter: VideoId (int)

returns: Json


## GetVideo

Location: {Ip/Host}:{Port}/Video/DeleteVideo

Type: Delete

Parameter: VideoId (int)

returns: null
