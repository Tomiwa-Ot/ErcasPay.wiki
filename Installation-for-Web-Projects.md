Below are the installation steps for web based projects in .Net Core (Razor, Blzaor, MVC, Web API)

- Install ErcasPay nuget package 
  ```c#
  dotnet add package 
  ```
- Add the package to the dependency injection container ```Program.cs```

  ```c#
  var builder = WebApplication.CreateBuilder(args);
  builder.AddErcasPay();
  ```
- Add base url and authorization key to appseetings file
  ```json
  {
   "ErcasPay" : {
       "BaseUrl" : "ErcasPay Base URL",
       "Authorization" : "Replace with your API key"
   }
  ```