Below are the installation steps for console applications
- Install ErcasPay and dependency injection support packages
  ```c#
  dotnet add package ErcasPay.12.16.24.001 --version 1.0.0
  dotnet add package Microsoft.Extensions.Configuration
  dotnet add package Microsoft.Extensions.Configuration.Json
  dotnet add package Microsoft.Extensions.DependencyInjection
  ```
- In the project root, create a file called ```appsettings.json``` and paste the content below
  ```json
  {
    "ErcasPay" : {
        "BaseUrl" : "ErcasPay Base URL",
        "Authorization" : "Replace with your API key"
    }
}
  ```
- Add the code below to ```Program.cs```
  ```c#
  var configuration = new ConfigurationBuilder()
            .SetBasePath(Directory.GetCurrentDirectory())  // Set the base path for the app
            .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)  // Add appsettings.json
            .Build();

  var serviceProvider = new ServiceCollection()
            .AddSingleton<IConfiguration>(configuration)
            .AddErcasPay(configuration)
            .BuildServiceProvider();

  ```