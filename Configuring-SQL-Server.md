1. Use NuGet to add Microsoft.EntityFrameworkCore.SqlServer
2. Startup.cs -> ConfigureServices -> `services.AddDbContext<Data.NameOfYourContext>(options => options.UseSqlServer(Configuration.GetConnectionString("NameOfYourContext")));`
4. Add your connection string to appsettings.json after AllowedHosts: 
```
"ConnectionStrings": {
    "VueSandboxContext": "Server=NXServer2020; Database=EXS5_0_5_6;Persist Security Info=True;User ID=SA; Password=Buster0524;"
  }
```
3. Don't forget to set up your context.
