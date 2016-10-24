In order to start working with Artisan ORM:

* Install the [NuGet package](https://www.nuget.org/packages/Artisan.ORM/) or add [Artisan.Orm](https://github.com/lobodava/artisan-orm/tree/master/Artisan.Orm) project to your solution. 

* Make sure that your Web.Config (or App.config) file contains the connection strings section.

    ```xml
    <configuration>
      <connectionStrings>
        <add name="DatabaseConnection" 
             connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=Artisan;Integrated Security=True" />
      </connectionStrings>
    </configuration> 
    ```

* Create your repository class inheriting it from the Artisan.Orm base repository:

```C#
using Artisan.Orm;

public class Repository: RepositoryBase
{

}
```

Note that if the connection string name in Web.Config (or App.config) file is "DatabaseConnection" then you can skip the constructor for the repository. That "DatabaseConnection" connection string will be used by default.

If your connection string has another name or you have several connection strings, then the connection string name or connection string itself can be passed as parameter to the base:

```C#
public class Repository: RepositoryBase
{
    public Repository () : base ("AnotherConnection") {}

    /* or
    
    var connectionString = @"Data Source=.\SQLEXPRESS;Initial Catalog=Artisan;Integrated Security=True";
    public Repository () : base (connectionString) {}
    
    */
}
```

* The RepositoryBase has two methods for SqlCommand initialization: GetByCommand<T> and ExecuteCommand (GetByCommandAsync and ExecuteCommandAsync for asynchronous methods). 

    GetByCommand<T> method accepts ```C# Func<SqlCommand, T>``` as a parameter and has to return a result.

    ExecuteCommand method  accepts ```C# Action<SqlCommand>``` and returns nothing/
     
    

