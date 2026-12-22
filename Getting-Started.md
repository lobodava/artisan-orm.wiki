To start using Artisan.Orm:

1. Install [Artisan.ORM 4.1.0 from NuGet](https://www.nuget.org/packages/Artisan.ORM/4.1.0) in your application project.

    ```shell
    dotnet add package Artisan.ORM --version 4.1.0
    ```

    The package includes the [Roslyn mapper analyzer](Compile-time-Mapper-Validation). If you add the [Artisan.Orm project](https://github.com/lobodava/artisan-orm/tree/master/Artisan.Orm) directly to your solution, [reference the analyzer separately](Compile-time-Mapper-Validation#using-the-analyzer-in-visual-studio-and-builds).

2. Add the connection string to your application's `appsettings.json`. This example uses a local SQL Server Express instance.

    ```json
    {
      "ConnectionStrings": {
        "DatabaseConnection": "Data Source=.\\SQLEXPRESS;Initial Catalog=Artisan;Integrated Security=True;TrustServerCertificate=True;"
      }
    }
    ```

    For .NET Framework, install the [older 2.x package line](Whats-New-in-v4#targets). Use the `<connectionStrings>` section in `Web.config` or `App.config` and read it through `ConfigurationManager`.

    See [About Connection Strings](About-Connection-Strings) for environment-specific overrides, user secrets, and connection pooling notes.

3. Define a model and a read-only [mapper](Mappers). This example reads the first two columns of the sample [`dbo.GetUserById`](https://github.com/lobodava/artisan-orm/blob/v4.1.0/Database/5.%20Procedures/Users/GetUserById.sql) result, `Id` and `Login`. The [sample database](https://github.com/lobodava/artisan-orm/tree/v4.1.0/Database) must be deployed separately.

    ```csharp
    using Artisan.Orm;
    using Microsoft.Data.SqlClient;

    public sealed record User(int Id, string Login);

    [MapperFor(typeof(User), RequiredMethod.CreateObject)]
    public static class UserMapper
    {
        public static User CreateObject(SqlDataReader reader) =>
            new User(reader.GetInt32(0), reader.GetString(1));
    }
    ```

4. Create a repository in the same file. [`SqlParam`](SqlParam) creates typed parameters for the stored procedures. `ReadTo<User>` uses the mapper above and returns `null` if no row matches.

    ```csharp
    public sealed class UserRepository : RepositoryBase
    {
        public UserRepository(string connectionString) : base(connectionString) { }

        public User? GetUserById(int id) =>
            ReadTo<User>("dbo.GetUserById", SqlParam.Int("@Id", id));

        public int DeleteUser(int userId) =>
            Execute("dbo.DeleteUser", SqlParam.Int("@UserId", userId));
    }
    ```

    `Execute` returns the procedure's integer return code. The sample [`dbo.DeleteUser`](https://github.com/lobodava/artisan-orm/blob/v4.1.0/Database/5.%20Procedures/Users/DeleteUser.sql) returns `0` on success, `1` for a protected user and `2` when the user does not exist.

    The [full sample repository](https://github.com/lobodava/artisan-orm/blob/v4.1.0/Tests/DAL/Users/Repository.cs) uses a [mapper for the complete User model](https://github.com/lobodava/artisan-orm/blob/v4.1.0/Tests/DAL/Users/Models/User.cs). For more control, use [command initialization helpers](RepositoryBase-methods-for-SqlCommand-initialization) with [SqlCommand extensions](SqlCommand-Extensions) and [SqlDataReader extensions](SqlDataReader-Extentions). See [Read Methods Understanding](Read-Methods-Understanding) for other result types.

5. **Repository lifetime.** The constructor above creates a closed connection. The repository owns it and opens it on demand. When you pass an [external transaction](Transactions#sharing-an-external-transaction) to `RepositoryBase`, the caller owns both the transaction and its connection. Use a separate repository for each concurrent operation. `RepositoryBase` supports both `IDisposable` and `IAsyncDisposable`.

    **ASP.NET Core / DI containers** — register as `Scoped` and inject. The container disposes the repository at the end of the HTTP request automatically.

    ```C#
    // Program.cs
    var connStr = builder.Configuration.GetConnectionString("DatabaseConnection")!;
    builder.Services.AddScoped(_ => new UserRepository(connStr));
    ```

    ```C#
    // Controller
    public class UsersController : ControllerBase
    {
        private readonly UserRepository _repo;

        public UsersController(UserRepository repo) => _repo = repo;

        [HttpGet("{id:int}")]
        public User? Get(int id) => _repo.GetUserById(id);
    }
    ```

    See [Using Artisan.Orm in ASP.NET Core](Using-Artisan-in-ASP.NET-Core) for the complete picture: background services, sharing transactions across services in one request, why not `Singleton` / `Transient`.

    **Console apps, scripts, one-off code** — use a `using` statement:

    ```C#
    using var repo = new UserRepository(connStr);
    var user = repo.GetUserById(1);
    ```

    **Long-running workers without an ambient DI scope** — pull a fresh repository per work item via `IServiceScopeFactory`:

    ```C#
    public class ImportWorker : BackgroundService
    {
        private readonly IServiceScopeFactory _scopeFactory;

        public ImportWorker(IServiceScopeFactory scopeFactory) =>
            _scopeFactory = scopeFactory;

        protected override async Task ExecuteAsync(CancellationToken stoppingToken)
        {
            while (!stoppingToken.IsCancellationRequested)
            {
                using var scope = _scopeFactory.CreateScope();
                var repo = scope.ServiceProvider.GetRequiredService<RecordRepository>();

                await repo.ImportNextBatchAsync(stoppingToken);
                await Task.Delay(TimeSpan.FromMinutes(1), stoppingToken);
            }
        }
    }
    ```

6. **Further reading.** Choose the features your repository uses.

    * [Mappers](Mappers) and [automatic mapping](Auto-Mapping) for reading and writing objects,
    * [User-defined table types](User-Defined-Table-Types) (T-SQL) for types you save,
    * [Stored procedures](Negative-identities-and-object-graph-saving) (T-SQL) to read, save, and delete objects.
