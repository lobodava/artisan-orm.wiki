###SqlDataReader extensions for reading data

Word "Read" in extension name means reading of one result set from one ```select```. 

After the reading, a Read extension checks if there is a next result set and, if any, moves the cursor to it calling NextResult() method. This allows to read multiple result sets one by one:

```C#
var grandRecord   = reader.ReadTo<GrandRecord>();
var records       = reader.ReadToList<Record>();
var childRecords  = reader.ReadToList<ChildRecord>();
```

Every Read extension has optional parameter "Read" parameter ```bool getNextResult = true```, so it is required to stay on the current result set after reading, the call of NextResult() can be cancelled.

SqlDataReader extentions for data reading:

* Extensions which use the [Mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers):
    * reader.ReadTo<T>
    * reader.ReadToList<T>
    * reader.ReadToArray<T>
    * reader.ReadToDictionary<T1,T2>
    * reader.Read(Action<SqlDataReader>)

* Extensions which use the Reflection:
    * reader.ReadAs<T>
    * reader.ReadAsList<T>
    * reader.ReadAsArray<T>

* Extension for reading data within action paremeter:
    * reader.Read(Action<SqlDataReader>)

Example:
```C#
public User GetById(int id)
{
    return GetByCommand(cmd =>
    {
        cmd.UseProcedure("dbo.GetUserById");
        cmd.AddIntParam("@Id", id);

        return cmd.GetByReader(reader =>
        {
            var user     = reader.ReadTo<User>();
            user.RoleIds = reader.ReadToArray<byte>();            
            
            return user;
        });
    });
}
```

Where the stored procedure ```dbo.GetUserById``` looks like:

```SQL
create procedure dbo.GetUserById
    @Id    int
as
begin
    set nocount on;

    -- read User

    select Id, [Login], Name, Email from dbo.Users where Id = @Id;

    -- read User RoleIds

    select RoleId from dbo.UserRoles where UserId = @Id;
end;

```


###SqlDataReader extensions for getting data
* Getting data:



* [CommandType and CommandText configuration](https://github.com/lobodava/artisan-orm/wiki/CommandType-and-CommandText-configuration)

* [SqlCommand "AddParam" extensions](https://github.com/lobodava/artisan-orm/wiki/SqlCommand-%22AddParam%22-extensions)

* [SqlCommand extensions for SqlDataReader execution](https://github.com/lobodava/artisan-orm/wiki/SqlCommand-extensions-for-SqlDataReader-execution)

See also:
* [Three methods for SqlCommand initialization](https://github.com/lobodava/artisan-orm/wiki/RepositoryBase-methods-for-SqlCommand-initialization)