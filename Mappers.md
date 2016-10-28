Mappers in Artisan ORM are static classes decorated with ```MapperFor``` attribute.

Mapper methods work for two directions and each may have two static methods with reserved names:

* DataToEntity direction &#8212; is to read data by SqlDataReader and return an entity or row:
    * CreateEntity
    * CreateEntityRow - reads data by SqlDataReader and return an Object[];
* EntityToData direction &#8212; is to read an entity and create DataTable to pass it as a parameter to a stored procedure:  
    * CreateDataTable - creates DataTable which corresponds User Define Table Type;
    * CreateDataRow - creates Object[] where items correspond by quantity and order of colums in DataTable. 

###MapperFor
Here is the mapper for ```User``` type.

```C#
[MapperFor(typeof(User)]
public static class UserMapper 
{
```

###CreateEntity 

CreateEntity method reads data by SqlDataReader and returns an entity of ```MapperFor``` type

```C#
public static User CreateEntity(SqlDataReader dr)
{
    var i = 0;
    return new User 
    {
        Id     =  dr.GetInt32(i++)  ,
        Login  =  dr.GetString(i++) ,
        Name   =  dr.GetString(i++) ,
        Email  =  dr.GetString(i++) 
    };
}
```

The order an quantity of columns correspond to ```select``` statement:

```SQL
select Id, Login, Name, Email from dbo.Users;
```

###CreateEntityRow

CreateEntityRow method reads data by SqlDataReader and returns an Object[];
```C#
public static Object[] CreateEntityRow(SqlDataReader dr)
{
    var i = 0;
    return new Object[]
    {
        /* 0 - Id    = */  dr.GetInt32(i++)  ,
        /* 1 - Login = */  dr.GetString(i++) ,
        /* 2 - Name  = */  dr.GetString(i++) ,
        /* 3 - Email = */  dr.GetString(i++)
    };
}
```

###CreateDataTable

CreateDataTable method creates DataTable which corresponds User Define Table Type;

```C#

public static DataTable CreateDataTable()
{
    var table = new DataTable("UserTableType");
	
    table.Columns.Add( "Id"    ,  typeof( Int32  ));
    table.Columns.Add( "Login" ,  typeof( String ));
    table.Columns.Add( "Name"  ,  typeof( String ));
    table.Columns.Add( "Email" ,  typeof( String ));

    return table;
}
```

Corresponding User Define Table Type:

```SQL
create type dbo.UserTableType as table
(
    Id       int           not null  primary key clustered,
    [Login]  varchar(20)   not null  ,
    Name     nvarchar(50)  not null  ,
    Email    varchar(50)   not null  
);
```

###CreateDataRow
CreateDataRow method creates Object[] where items correspond to columns in DataTable by quantity and order:

```C#
public static Object[] CreateDataRow(User entity)
{
    if (entity.Id == 0) 
        entity.Id = Int32NegativeIdentity.Next;

    return new object[]
    {
        entity.Id    ,
        entity.Login ,
        entity.Name  ,
        entity.Email
    };
}
```

###Examples

See more examples of '''Mappers''' in Tests project:
* [MapperFor(typeof(User) in Users](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/Users/Models/User.cs) 
* [MapperFor(typeof(Record) in Records](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/Records/Models/Record.cs)
* [MapperFor(typeof(Record) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/Record.cs)
* [MapperFor(typeof(RecordType) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/RecordType.cs)
* [MapperFor(typeof(GrandRecord) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/GrandRecord.cs)
* [MapperFor(typeof(ChildRecord) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/ChildRecord.cs)







***

_to be continued soon..._
