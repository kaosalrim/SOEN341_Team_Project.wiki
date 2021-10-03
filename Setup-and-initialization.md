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

# SSL Activation
In order to ensure HTTPS communication please go into an "SSL" folder download the .crt and .key files and follow the instructions in order to install the certificates provided in the text file.

Copy the SSL folder into the client folder, located inside the project structure, on your machine.
