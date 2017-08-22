To create a migration in the command line:

$ dotnet ef migrations add Initial

This will create a migration named “Initial”. To apply it:

$ dotnet ef database update

What this command does is apply all pending migrations, in this case it will only be “Initial”, which will create all the required tables for ASP.NET Core Identity.

You should now have a file named users.sqlite in your output folder.

- There is a DB with an Admin account in the Repository under */AdditionalFiles/InitialDbWithAdmin  