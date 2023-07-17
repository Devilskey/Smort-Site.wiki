# Serilog Extension

# Database Extension

# Database Handler

The database Handler can be used to do CRUD in the database. It needs 4 envoirment variables.
* UsernameDb (the username of an account like Jeff)
* PasswordDb (The password of an account like password)
* ServerDb  (The server where the database is hosted on like 127.0.0.1)
* DatabaseName (The name of the database)

## Examples
(These examples are not code from the project)

Select:
```csharp
        //Create a qeury make sure it has @{name} so that it can be replaced with variable data later
        string query = $"SELECT AdminName, AdminPassword FROM admin WHERE AdminName=@AdminName;";

        //Create a new MySqlCommand and give it the query
        MySqlCommand mysqlCommand = new MySqlCommand();
        mysqlCommand.CommandText = query;

        // Replace the @{names} with the data you want to replace
        mysqlCommand.Parameters.AddWithValue("@AdminName", "root");


        //Create a using like this and call the Select Function this returns the data in a string containing a json
        using (DatabaseMysqlHandler databaseManger = new DatabaseMysqlHandler());
            json = databaseManger.Select(mysqlCommand);

```

Delete/Post/Update
```csharp
        //Create a qeury make sure it has @{name} so that it can be replaced with variable data later
        string query = $"INSERT INTO post( `PostTitle`, `PostContent`, `PostTag`, `thumbnail`) VALUES (@PostTitle, @PostContent, @PostTag, @PostThumbnail);";
      
        //Create a new MySqlCommand and give it the query
        MySqlCommand mysqlCommand = new MySqlCommand();
        mysqlCommand.CommandText = query;

        // Replace the @{names} with the data you want to replace
        mysqlCommand.Parameters.AddWithValue("@PostTitle", postData.PostTitle);
        mysqlCommand.Parameters.AddWithValue("@PostContent", postData.PostContent);
        mysqlCommand.Parameters.AddWithValue("@PostTag", postData.PostTag);
        mysqlCommand.Parameters.AddWithValue("@PostThumbnail", postData.thumbnail);
            
        //Create a using like this and call the editDatabase Function
        using (DatabaseMysqlHandler databaseManager = new DatabaseMysqlHandler())
            databaseManager.EditDatabase(mysqlCommand);

        //This function works for Delete, Insert into and Update

```
