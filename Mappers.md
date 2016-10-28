Mappers in Artisan ORM are static classes decorated with ```MapperFor``` attribute.

Mapper methods work for two directions and each has two static methods with reserved names:

* DataToEntity &#8212; read data by SqlDataReader and return an entity or row.
    * CreateEntity
    * CreateEntityRow - reads data by SqlDataReader and return an Object[];
* EntityToData &#8212; read an entity and create DataTable to pass it as a parameter to a stored procedure.  
    * CreateDataTable - creates DataTable which corresponds User Define Table Type;
    * CreateDataRow - creates Object[] where items correspond by quantity and order of colums in DataTable . 


Mapper static class is decorated with *MapperFor* attribute. Here is the mapper for ```User``` class.

```C#
[MapperFor(typeof(User)]
public static class UserMapper 
{
```

CreateEntity - reads data by SqlDataReader and returns an entity of _MapperFor_ type
```C#
public static User CreateEntity(SqlDataReader dr)
{
    var i = 0;
    return new User 
    {
        Id	   =  dr.GetInt32(i++)	,
        Login  =  dr.GetString(i++)	,
        Name   =  dr.GetString(i++)	,
        Email  =  dr.GetString(i++)	,
    };
}
```



    public static DataTable CreateDataTable()
	{
		var table = new DataTable("UserTableType");
			
		table.Columns.Add(	"Id"		,	typeof( Int32	));
		table.Columns.Add(	"Login"		,	typeof( String	));
		table.Columns.Add(	"Name"		,	typeof( String	));
		table.Columns.Add(	"Email"		,	typeof( String	));

		return table;
	}

	public static Object[] CreateDataRow(User entity)
	{
		if (entity.Id == 0) 
			entity.Id = Int32NegativeIdentity.Next;

		return new object[]
		{
			entity.Id		,
			entity.Login	,
			entity.Name		,
			entity.Email	,
		};
	}
}
```



***

_to be continued soon..._
