SqlCommand extension method, which reads result of a **single** ```select``` with a single record to a value type (int, date, bool), string or single object. 

For a complex entity type, the registered-mapper overload requires `[MapperFor(typeof(T))]` and a usable `CreateObject` method. A missing mapping produces `ArtisanMappingException` at runtime. The [analyzer bundled with 4.1.0](Compile-time-Mapper-Validation) can also report missing or incompatible mappings during compilation. Simple scalar types and inline-mapper overloads do not require a registered mapper.

This method:
* Opens the connection if it was closed;
* Executes SqlDataReader with ```CommandBehavior.SingleRow``` flag;
* Reads the first row through the scalar path, registered mapper, or supplied inline mapper;
* Disposes the reader and closes the connection only if this call opened it;
* Returns result of T type.

| Sync method            | Async method              | 
|:-----------------------|:--------------------------|
| ```ReadTo<T>()```      | ``` ReadToAsync<T>()```   | 

If ```select``` returns nothing, then ```ReadTo<T>()``` returns ```null``` for objects and strings, or ```default(T)``` for value types. 

Thus ```cmd.ReadTo<int>()``` in case of ```@@rowcount = 0``` returns 0. 
    
If ```select``` returns more than one record, then ```ReadTo<T>()``` takes the first only.  

With `ReadTo<T>(createFunc)`, the supplied factory maps that row even when `T` is a simple or nullable type and column zero is SQL NULL. It is not invoked when the result is empty. The same rule applies to the async factory overload. See [Inline Mappers](Inline-Mappers) for the projection contract synchronized for 4.1.0.


### Examples:

```C#
return cmd.ReadTo<int>();        // select 0
return cmd.ReadTo<bool>();       // select cast(0 as bit)
return cmd.ReadTo<string>();     // select 'Lorem ipsum'
return cmd.ReadTo<User>();       // select * from vwUsers where Id = @Id
return cmd.ReadTo<Record>();     // select * from vwRecords where Id = @Id 

// or async version
return cmd.ReadToAsync<int>();   // select 0
```

Example of ```ReadTo<T>()``` in repository method:

```C#    
public User? GetUserById(int id)
{
    return GetByCommand(cmd =>
    {
        cmd.UseSql("select * from vwUsers where Id = @Id");
        cmd.AddIntParam("@Id", id);

        return cmd.ReadTo<User>();
    });
}
```

Example of ```ReadToAsync<T>()``` in async repository method:

```C#
public async Task<User?> GetUserByIdAsync(int id)
{
    return await GetByCommandAsync(cmd =>
    {
        cmd.UseProcedure("dbo.GetUserById");
        cmd.AddIntParam("@Id", id);

        return cmd.ReadToAsync<User>();
    });
}
```
