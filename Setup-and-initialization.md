# Entity framework installation
* Go to [https://www.nuget.org/packages/dotnet-ef/6.0.0-rc.1.21452.10](https://www.nuget.org/packages/dotnet-ef/6.0.0-rc.1.21452.10) select the version that matches the EntityFrameworkCore package you installed, copy the command text into the terminal window of your VS Code or Visual Studio and run it.
* To create a new migration run the following command

`dotnet ef migrations add InitialCreate -o Data/Migrations`

> InitialCreate is a name of migration, can be something else (Ex: AddUserModel)

> -o specifies the path to put migration files in the example it's Data/Migrations for the sake of keeping the project structure this will be the same for everyone

* To update the actual database from migrations run the following

`dotnet ef database update`

# Angular installation
Refer to [https://angular.io/guide/setup-local](https://angular.io/guide/setup-local) for initial setup

# SSL Activation
In order to ensure HTTPS communication please go into an "SSL" folder download the .crt and .key files and follow the instructions in order to install the certificates provided in the text file.

Copy the SSL folder into the client folder, located inside the project structure, on your machine.

# Running the project

Make sure you have all the requirements. The packages have to be downloaded once the project is loaded in your IDE. You can run a command to restore NuGet packages it will download and install all the packages required for the project

* To run API

> Using VS Code:

> Open the terminal and navigate to the API folder.

> Run the following: `dotnet watch run`

> If the API is compiled successfully you should be able to navigate in your browser to https://localhost:5001/api/users and see some data

* To run the client app

> Using VS code:

> Open the terminal and navigate to client folder

> run the following: `ng serve`

> If there are no errors you can open the client app by navigating to https://localhost:4200/

_Note: if you client app is running under a different localhost port you will need to modify the StartUp.cs file inside the API folder_

_Find the following line:_

_`app.UseCors(policy => policy.AllowAnyHeader().AllowAnyMethod().WithOrigins("https://localhost:4200"));`_

_and change the port number_
