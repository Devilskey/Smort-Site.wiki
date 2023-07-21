# Serilog Extension

Used to add serilog to the api. Is an extension made for `IServiceCollection` it gets the configuration from a serilog.json file.
It writes a log file every day and writes all the logs to the console.

```csharp
 public static IServiceCollection AddSerilogLogging(this IServiceCollection service, IConfiguration configuration)
        {
            Log.Logger = new LoggerConfiguration()
                .ReadFrom.Configuration(configuration)
                .WriteTo.Console()
                .CreateLogger();

            service.AddLogging(options => options.AddSerilog());
            return service;
        }
```

# Database Extension

Scripts containing all extension that have to do with a database.

## Migrate

(Warning not finished yet)

This extension is made for the `IApplicationBuilder`. it takes a configuration as a parameter.
It is used in the Startup.cs file like the following way:

```csharp

         public void Configure(IApplicationBuilder app)
        {
            app.UseSwagger();
            app.UseSwaggerUI();

            app.UseHttpsRedirection();

            // here it is used
            app.MigrateDatabase(Configuration);

            app.UseRouting();
            app.UseAuthorization();

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllers();
            });
        }
```

# swagger extension

Used to configure swagger and make it not complain about the jwt token. also use to give it a name and a version number.

```csharp
 public static IApplicationBuilder UseSwaggerDocumentation(this IApplicationBuilder app)
        {
            app.UseSwagger();
            app.UseSwaggerUI(config =>
            {
                config.SwaggerEndpoint("/swagger/v1.0/swagger.json", "Versioned API v1.0");

                config.DocExpansion(DocExpansion.None);
            });

            return app;
        }
```


```csharp
public static IServiceCollection AddSwaggerSecurityConfiguration(this IServiceCollection services)
        {

            services.AddSwaggerGen(config =>
            {
                config.SwaggerDoc("v1.0", new OpenApiInfo { Title = "Main API v1.0", Version = "v1.0" });

                config.AddSecurityDefinition({NO ACCESS}) ;

                config.AddSecurityRequirement({NO ACCESS}); 
            });

            return services;
        }
```


# Database Handler

The database Handler can be used to do CRUD in the database. It needs 4 envoirment variables.

- UsernameDb (the username of an account like Jeff)
- PasswordDb (The password of an account like password)
- ServerDb (The server where the database is hosted on like 127.0.0.1)
- DatabaseName (The name of the database)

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

# Regex Handler

all the functions that need regex are located here Example IsValidEmail:

```csharp
 public static bool IsValidEmail(string email)
{
    string pattern = @"[\w._-]+@[\w]+[\.][\w]{2,}";

     Match m = Regex.Match(email, pattern);

     return m.Success;
}
```

# JWT token Handler

Used to generate a JWT token. 

see JWTtokenHandler.cs Script to see how it works.

# Encryption Handler

In this script you can find AES decrypt and encrypt. 
also you can find the hash and salt function that is used to encrypt passwords.

see EncryptionHandler.cs script to see how it works.





