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

The MappingManager is static class and it looks for the mapping methods in the constructor, i.e., only once, on the first call of its any method, and then keeps them as delegates in dictionaries. So all the rest calls of mapping methods do not involve the reflection.
