`cmd.AddTableParam` is SqlCommand extension method which:
* takes `IEnumarable<T>` collection as parameter,
* creates ADO.NET DataTable,
* populates the DataTable with data from the collection,
* creates SqlParemeter with SqlDbType.Structured type,
* add this parameter to the calling command. 

To ensure that a stored procedure is able to get the data from table valued parameter, your database MUST have User-Defined Data Type created in advance.

Moreover, the DataTable which is added as SqlDbType.Structured type parameter MUST have the name of the User-Defined Data Type in the database. 

Even more! The quantity, names and types of columns in the DataTable MUST correspond to that in the User-Defined Data Type.

So to add table parameter it is required to provide that information.

###Using mappers

 One way is to use [Mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers) and their `CreateDataTable` and `CreateDataRow` methods. 

For example, if a Mapper with `CreateDataTable` and `CreateDataRow` methods exist for a class `User`, then `cmd.AddTableParam` for the `IEnumerable<User>` is:

```C#
public void SaveUsers(IList<User> users)
{
    return ExecuteCommand(cmd =>
    {
        cmd.UseProcedure("dbo.SaveUsers");

        cmd.AddTableParam("@Users", users);
    }
}
```

###Using auto-mapping

Another way is to use auto-mapping which:

* uses the reflection and gets information about column types and values from object [PropertyInfo](https://msdn.microsoft.com/en-us/library/system.reflection.propertyinfo(v=vs.110).aspx),
* builds the [expression trees](https://msdn.microsoft.com/en-us/library/mt654263.aspx),
* compiles them to `CreateDataTable` and `CreateDataRow` func delegates,
* caches the func delegates to dictionary with a composite string key,
* the composite string key consists of three parts: full type name,  table name and concatenated column names.

Thus every next call of auto-mapping function uses cached func delegates and the performance is almost the same as the use of the handwritten mappers.

Although the auto-mapping does the magic, it is still required to provide name for DataTable and a list of columns to create. And the names of columns MUST correspond to the existing object properties.

Here is an overload for `cmd.AddTableParam` method which uses auto-mapping:
```C#
public static void AddTableParam<T>(this SqlCommand cmd, string parameterName, IEnumerable<T> list, string tableName, string columnNames)
```

Use example:

```C#
public void SaveUsers(IList<User> users)
{
    return ExecuteCommand(cmd =>
    {
        cmd.UseProcedure("dbo.SaveUsers");

        cmd.AddTableParam("@Users", users, "UserTableType", "Id, Login, Name, Email");
    }
}
```

If to omit the list of column names, then the columns will be created based on the found public, non static, simple properties, which has `get` method. 


***

See also:

* [cmd.AddTableParam for Ids](https://github.com/lobodava/artisan-orm/wiki/cmd.AddTableParam-for-Ids)
* [cmd.AddTableRowParam](https://github.com/lobodava/artisan-orm/wiki/cmd.AddTableRowParam)

