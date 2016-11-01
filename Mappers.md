Mappers in Artisan ORM are static classes decorated with ```MapperFor``` attribute.

Mapper methods work for two directions and each may have two static methods with reserved names:

* DataToObject direction &#8212; is to read data by SqlDataReader and return an object or row:
    * CreateObject
    * CreateObjectRow
* ObjectToData direction &#8212; is to read an object and create DataTable to pass it as a parameter to a stored procedure:  
    * CreateDataTable
    * CreateDataRow 

###MapperFor
Here is the mapper for ```User``` type.

```C#
[MapperFor(typeof(User)]
public static class UserMapper 
{
```

###CreateObject 

CreateObject method reads data by SqlDataReader and returns an object of ```MapperFor``` type:

```C#
public static User CreateObject(SqlDataReader dr)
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

The order and quantity of columns correspond to ```select``` statement:

```SQL
select Id, Login, Name, Email from dbo.Users;
```

###CreateObjectRow

CreateObjectRow method reads data by SqlDataReader and returns an Object[ ]:
```C#
public static Object[] CreateObjectRow(SqlDataReader dr)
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

CreateDataTable method creates DataTable which corresponds User Define Table Type:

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
CreateDataRow method creates Object[ ] where items correspond to columns in DataTable by quantity and order:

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

###Examples

See more examples of '''Mappers''' in Tests project:
* [MapperFor(typeof(User) in Users](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/Users/Models/User.cs) 
* [MapperFor(typeof(Record) in Records](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/Records/Models/Record.cs)
* [MapperFor(typeof(Record) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/Record.cs)
* [MapperFor(typeof(RecordType) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/RecordType.cs)
* [MapperFor(typeof(GrandRecord) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/GrandRecord.cs)
* [MapperFor(typeof(ChildRecord) in GrandRecords](https://github.com/lobodava/artisan-orm/blob/master/Tests/DAL/GrandRecords/Models/ChildRecord.cs)


###What the Mappers are for?

Mappers are required for SqlCommand and SqlDataReader extensions which read data. 

All ```ReadTo``` methods accept ```Func<SqlDataReader, T>``` as a parameter. So to read a User we can write:

```C#
cmd.ReadTo(UserMapper.CreateObject);
``` 

Artisan ORM has a MappingManager which matches mapper methods by ```MapperFor``` attribute and reserved ```CreateObject``` name. And allows to write:

```C#
cmd.ReadTo<User>();
```  

The same thing is for ```cmd.AddTableParam``` extension method which creates a DataTable and populates it with data. 

```C#
cmd.AddTableParam("@User", user);
-- or
cmd.AddTableParam("@Users", users);
``` 

The MappingManager finds ```CreateDataTable``` and ```CreateDataRow``` methods by type and lets ```cmd.AddTableParam``` do the magic.

The MappingManager is static class and it looks for the mapping methods in its constructor, i.e., only once, on the first call of its any method, and then keeps them as delegates in dictionaries. So all the rest calls of mapping methods do not involve the reflection.