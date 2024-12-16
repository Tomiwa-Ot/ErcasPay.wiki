Below are the installation steps for web based projects in .Net Core (Razor, Blzaor, MVC, Web API)

- Install ErcasPay nuget package 
  ```c#
  dotnet add package ErcasPay.12.16.24.002 --version 1.0.0
  ```
- Add the package to the dependency injection container ```Program.cs```

  ```c#
  var builder = WebApplication.CreateBuilder(args);
  builder.Services.AddErcasPay(builder.Configuration);
  ```
- Add base url and authorization key to appsettings file
  ```json
  {
   "ErcasPay" : {
       "BaseUrl" : "ErcasPay Base URL",
       "Authorization" : "Replace with your API key"
   }
  ```