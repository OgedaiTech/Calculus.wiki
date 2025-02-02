dotnet ef migrations add Initial -c ScenarioDbContext -p ../ScenarioModule/Calculus.Scenarios/Calculus.Scenarios.csproj -s ./Calculus.Web.csproj -o Data/Migrations --context UsersDbContext

dotnet ef migrations add InitialUsers -c UsersDbContext  -p ../UsersModule/Calculus.Users/Calculus.Users.csproj -s ./Calculus.Web.csproj -o Data/Migrations

dotnet ef migrations remove -c UsersDbContext -p ../UsersModule/Calculus.Users/Calculus.Users.csproj -s ./Calculus.Web.csproj

dotnet ef database update --connection "Host=localhost;Port=59330;Username=postgres;Password=G{hnBG_(.pQtJHN{-dB1d4;Database=calculus" --context UsersDbContext