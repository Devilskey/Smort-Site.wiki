Designs of the application things like an ERD, Infrastructure Design, Active Directory and Flowcharts.

## Infra designs

the design of the infrastructuur made with simple shapes. Made to know how it will function, in what framework or Language will it be made and how the Application will function.

## Designs

Design Without Admin panel

![Image](https://github.com/Devilskey/TikTok-Site/assets/75372150/11aa090f-1d94-4e58-bd06-96bed31d24b0)

Design With Admin panel

![Image](https://github.com/Devilskey/TikTok-Site/assets/75372150/66b6d1ae-93dd-4a65-bfe8-6ed05c8537e1)

## Context

Parts of the infrastructuur:

- Angular Site (Apache hosting)
  Description: Main website of the application. It can receive videos from the API and when logged in to an account also upload videos and edit the
  account itself.

- Database (MYSQL Docker Image)
  Description: Stores all the data from users and videos.

- API (Asp.net Web API )
  Description: Main API of the application. It can connect to the database to store data from users or videos. It also needs to Store the videos itself
  to the local files. API needs to encrypt user data And also Log all the things the API is doing using Serilog.

- Logging (JSON files)
  Description: The JSON files where all the logging is stored in that is being logged in the API by Serilog

- Maui app (C# .net)
  Description: The main android/ iOS Application

- Video Storage (Folder Structure)
  Description: Folder structure to store all the videos in.

Concept Admin Panel:

- Admin API (Asp.net C#)
  Description: A second API to make sure the Admin Features are not at the same place as the Users. It can access the api, Database, Video Storage and
  the Logging files.

- Admin Control Panel (C# WPF)
  Description:

Docker images Hosting:
GitHub or Docker

## Use-Case design

in this design is visible what a user can do when he is logged in not logged in or an administrator.

- Administrators have the all the rights of someone who is not logged in and someone who is logged in.
- a person who is logged in can do everything a person who is not logged in can do.

![image](https://github.com/Devilskey/Smort-Site/assets/75372150/9a309dad-4981-4b52-8136-e308de489c0c)

## ERD

New Erd
![image](https://github.com/Devilskey/Smort-Site/assets/75372150/fddf565d-d4d2-43f4-9d98-4e4a0a1aa2d5)


Old Erd
![image](https://github.com/Devilskey/Smort-Site/assets/75372150/cf8ab183-5386-4f78-a0a0-2c0553c9da16)

```sql
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table Role {
  Id integer [primary key]
  Name varchar
  Description varchar
}

Table Users_public {
  Id integer [primary key]
  Person_Id integer
  Username varchar
  Profile_Picture varchar
  Created_At DateTime
  Updated_At DataTime
  Deleted_At DataTime
}

Table Users_private {
  Id integer [primary key]
  Role_Id varchar
  Email varchar
  Password varchar
  Token varchar
}

Table Following {
  User_Id_Followed integer
  User_Id_Follower integer
  Followed_At DataTime
}

Table Reaction {
  User_Id integer
  Video_Id integer
  Created_At DateTime
  Updated_At DataTime
}


Table Video {
  Id integer [primary key]
  User_Id varchar
  File_Id integer
  Title varchar
  Description varchar
  Url varchar
  Created_At DateTime
  Updated_At DataTime
  Deleted_At DataTime
}

Table File {
  Id integer [primary key]
  File_Name varchar
  File_location varchar
  Created_At DateTime
  Deleted_At DataTime
}



Ref: "Video"."Id" < "Reaction"."Video_Id"

Ref: "File"."Id" < "Video"."File_Id"

Ref: "Users_public"."Id" < "Reaction"."User_Id"

Ref: "Users_public"."Id" < "Following"."User_Id_Followed"

Ref: "Users_public"."Id" < "Following"."User_Id_Follower"

Ref: "Users_public"."Id" < "Video"."User_Id"

Ref: "Users_private"."Id" < "Users_public"."Person_Id"

Ref: "Role"."Id" < "Users_private"."Role_Id"

```

## Flowcharts

Flowchart is missing the search part, will be updated after brainstorming.

![Smort Flowchart](https://github.com/Devilskey/Smort-Site/assets/72048732/5bfb6587-0525-44d0-88d5-e0dd13476599)
