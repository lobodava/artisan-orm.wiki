Mappers in Artisan.Orm are static classes decorated with ```MapperFor``` attribute.

Here is the mapper for ```User``` type:
```C#
[MapperFor(typeof(User))]
public static class UserMapper   // Name of a class does not matter
{
```

Mapper methods work for two directions and each may have two static methods with reserved names:

* DataToObject direction &#8212; is to read data by SqlDataReader and return an object of `MapperFor` type or an `ObjectRow`:
    * `CreateObject`
    * `CreateObjectRow`
* ObjectToData direction &#8212; is to create DataTable and populate it with an object data (for further passing it as a parameter to a stored procedure):  
    * `CreateDataTable`
    * `CreateDataRow` 

### CreateObject 

`CreateObject` method reads data by `SqlDataReader` and returns an object of `MapperFor` type:

```C#
public static User CreateObject(SqlDataReader dr)
{
    var i = 0;
    return new User 
    {
        Id     =  dr.GetInt32(i)    ,
        Login  =  dr.GetString(++i) ,
        Name   =  dr.GetString(++i) ,
        Email  =  dr.GetString(++i) 
    };
}
```

The order and quantity of columns correspond to the `select` statement:

```SQL
select Id, Login, Name, Email from dbo.Users;
```

### CreateObjectRow

[What is ObjectRow?](https://github.com/lobodava/artisan-orm/wiki/What-is-ObjectRow%3F)

`CreateObjectRow` method reads data by `SqlDataReader` and returns an `ObjectRow`:

```C#
public static ObjectRow CreateObjectRow(SqlDataReader dr)
{
    var i = 0;
    return new ObjectRow(4)
    {
        /* 0 - Id    = */  dr.GetInt32(i)    ,
        /* 1 - Login = */  dr.GetString(++i) ,
        /* 2 - Name  = */  dr.GetString(++i) ,
        /* 3 - Email = */  dr.GetString(++i)
    };
}
```

### CreateDataTable

`CreateDataTable` method creates `DataTable` which corresponds to a user-defined table type already existing in a database by quantity, type and order:

```C#

public static DataTable CreateDataTable()
{
    return new DataTable("UserTableType")
        .AddColumn< Int32  >( "Id"     )
        .AddColumn< String >( "Login"  )
        .AddColumn< String >( "Name"   )
        .AddColumn< String >( "Email"  );
}
```

The corresponding user-defined table type:

```SQL
create type dbo.UserTableType as table
(
    Id       int           not null  primary key clustered,
    [Login]  varchar(20)   not null  ,
    Name     nvarchar(50)  not null  ,
    Email    varchar(50)   not null  
);
```

### CreateDataRow
`CreateDataRow` method creates `Object[]` where items correspond to columns in `DataTable` by quantity and order:

```C#
public static Object[] CreateDataRow(User obj)
{
    if (obj.Id == 0) 
        obj.Id = Int32NegativeIdentity.Next;

    return new object[]
    {
        obj.Id    ,
        obj.Login ,
        obj.Name  ,
        obj.Email
    };
}
```

`CreateDataRow` is the right place to:
* assign Negative Identity for Id of new objects,
* propagate an object Id value to child items in its collections to make a link for a foreign key,
* assign integer ParentId from Parent object, 
* control and change data before it gets to a table valued parameter


### Examples

See more examples of Mappers in Tests project:
* [MapperFor(typeof(User) in Users](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/Users/Models/User.cs) 
* [MapperFor(typeof(Record) in Records](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/Records/Models/Record.cs)
* [MapperFor(typeof(Record) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/Record.cs)
* [MapperFor(typeof(RecordType) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/RecordType.cs)
* [MapperFor(typeof(GrandRecord) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/GrandRecord.cs)
* [MapperFor(typeof(ChildRecord) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/ChildRecord.cs)


***
See also:

* [What the Mappers are for?](https://github.com/lobodava/artisan-orm/wiki/What-the-Mappers-are-for%3F)

* [RequiredMethod for MapperFor Attribute](https://github.com/lobodava/artisan-orm/wiki/RequiredMethod-for-MapperFor-Attribute)

* [Auto-Mapping](https://github.com/lobodava/artisan-orm/wiki/Auto-Mapping)

* [Inline Mappers](https://github.com/lobodava/artisan-orm/wiki/Inline-Mappers)

and:

* [Negative identities and object graph saving](https://github.com/lobodava/artisan-orm/wiki/Negative-identities-and-object-graph-saving)

* [Code Generation](https://github.com/lobodava/artisan-orm/wiki/Code-Generation)
