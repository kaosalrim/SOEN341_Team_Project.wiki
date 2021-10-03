# Entity framework installation
* Go to [https://www.nuget.org/packages/dotnet-ef/6.0.0-rc.1.21452.10](https://www.nuget.org/packages/dotnet-ef/6.0.0-rc.1.21452.10) select the version that matches the EntityFrameworkCore package you installed, copy the command text into the terminal window of your VS Code or Visual Studio and run it.
* To create a new migration run the following command

`dotnet ef migrations add InitialCreate -o Data/Migrations`

InitialCreate is a name of migration, can be something else (Ex: AddUserModel)

-o specifies the path to put migration files in the example it's Data/Migrations for the sake of keeping the project structure this will be the same for everyone
* To update the actual database from migrations run the following

`dotnet ef database update`

# Angular installation
Refer to [https://angular.io/guide/setup-local](https://angular.io/guide/setup-local) for initial setup
