# ImageApp

ImageApp is an ASP.NET Core MVC sample for listing and adding profile records with an uploaded image. The image bytes and profile name are stored in the SQL Server database.

## Features

- Lists the image/profile records stored in the database.
- Adds a profile name and image through a multipart form.
- Uses Entity Framework Core and SQL Server persistence.
- Includes ASP.NET Core Identity UI and database migrations.

The current controller supports listing and adding records; edit and delete workflows are not implemented.

## Technology and prerequisites

- .NET 5 SDK
- SQL Server
- EF Core CLI tool (`dotnet-ef`) to apply migrations
- Git

The project targets .NET 5 and uses ASP.NET Core MVC, ASP.NET Core Identity, and Entity Framework Core 5.

## Configure and run

From the repository root, set `ConnectionStrings:DefaultConnection` with .NET User Secrets, then restore packages, apply the migrations, and run the application:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<your-local-sql-server-connection-string>" --project ImageApp/ImageApp.csproj
dotnet restore ImageApp.sln
dotnet ef database update --project ImageApp/ImageApp.csproj --startup-project ImageApp/ImageApp.csproj
dotnet run --project ImageApp/ImageApp.csproj
```

The project has a User Secrets identifier. Keep database credentials out of committed files, and use test images and profile data when demonstrating the app.

## Project structure

- `ImageApp/Controllers/HomeController.cs` — list and add-profile actions
- `ImageApp/Models/Images.cs` — profile name and image-byte entity
- `ImageApp/Data/ApplicationDbContext.cs` — Identity and image persistence
- `ImageApp/Data/Migrations` — EF Core migration history
- `ImageApp/Views/Home` — profile list and image upload pages

## Testing

No automated test project is included in the repository. Project commands and tests were not run during this README review.

## License

No license file is present in the repository, so usage and redistribution terms are not specified.
