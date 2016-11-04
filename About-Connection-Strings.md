RepositoryBase, when is instantiated, looks for a `connection string` by the `connection string name`.

RepositoryBase has overloaded constructors. 

If RepositoryBase is created without paremeters, than it looks for a `connection string` in Web.config (or App.config) file by default name `"DatabaseConnection"`:

```xml
<configuration>
  <connectionStrings>
    <add name="DatabaseConnection" 
      connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=Artisan;Integrated Security=True" />
  </connectionStrings>
</configuration> 
```

In order to use another `connection string name` from *.config file pass that name to the constructor: 

 ```C#
public class Repository: RepositoryBase
{
    public Repository () : base ("AnotherConnection") {}
}
```
```xml
<configuration>
  <connectionStrings>
    <add name="AnotherConnection" 
      connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=Artisan;Integrated Security=True" />
  </connectionStrings>
</configuration> 
```



If to pass the `connection string` to the RepositoryBase constructor, then this `connection string` will be used:

 ```C#
public class Repository: RepositoryBase
{
    private string connectionString = @"Data Source=.\SQLEXPRESS;Initial Catalog=Artisan;Integrated Security=True";
    public Repository () : base (connectionString) {}
}
```

###Team development

When a project is developing by a team, each of developers can have its own SQL Server and database on local machine, so the 'connection strings' may differ.  

For that case Artisan.ORM provides a way to read a 'connection string' for a specific machine name. 

Thus if the *.config file will contain several connection strings, Artisan.ORM will be looking for the names wich starts with machine name returned from `Environment.MachineName` in format `{MachineName}{ConnectionStringName}`:

```xml
<configuration>
  <connectionStrings>

    <add name="SMITH-PC.DatabaseConnection" 
      connectionString="Data Source=.\SMITH-SQL;Initial Catalog=Artisan;Integrated Security=True" />

    <add name="POTTER-PC.DatabaseConnection" 
      connectionString="Data Source=.\POTTER-SQL;Initial Catalog=Artisan;Integrated Security=True" />

    <add name="DatabaseConnection" 
      connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=Artisan;Integrated Security=True" />

  </connectionStrings>
</configuration> 
```

If the 'connection string name' in format `{MachineName}{ConnectionStringName}` is not found, the `{ConnectionStringName}` will be taken.

**One more option**, is to add 'connection string' dependence of [Active Solution Configuration](https://blogs.msdn.microsoft.com/aaronhallberg/2007/06/25/solution-configurations/)





