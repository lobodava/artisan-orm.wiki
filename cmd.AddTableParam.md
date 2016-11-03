`cmd.AddTableParam` is SqlCommand extension method which:
* takes `IEnumarable<T>` collection as parameter,
* creates ADO.NET DataTable,
* populates the DataTable with data from the collection,
* creates SqlParemeter with SqlDbType.Structured type,
* add this parameter to the calling command. 

To ensure that a stored procedure is able to get the data from table valued parameter, your database MUST have User-Defined Data Type created in advance.

Moreover, the DataTable which is added as SqlDbType.Structured type parameter MUST have the name of the User-Defined Data Type in the database. 

Even more! The quantity, names and types of columns in the DataTable MUST correspond to that in the User-Defined Data Type.

So to add table parameter it is required to provide that information. One of the ways is to use Mappers and their `CreateDataTable` and `CreateDataRow` methods. 

For example, if a Mapper with `CreateDataTable` and `CreateDataRow` methods is created for a class `User`, then `cmd.AddTableParam` for the `IEnumerable<User>` is:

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






