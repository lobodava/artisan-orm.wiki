SqlCommand extension method, which reads result of a **single** ```select``` with a single record to a value type (int, date, bool), string or single object. 

If T type is object cmd.ReadTo method looks for MapperFor(T) class and its CreateEntity method. If CreateEntity is not found cmd.ReadTo throws NullReferenceException.

This method:
* Opens connection;
* Executes SqlDataReader with ```CommandBehavior.SingleRow``` flag;
* Reads the first record of the first ```select``` with MapperFor(T).CreateEntity method;
* Closes connection;
* Returns result of T type.

| Sync method            | Async method              | 
|:-----------------------|:--------------------------|
| ```ReadTo<T>()```      | ``` ReadToAsync<T>()```   | 

If ```select``` returns nothing, then ```ReadTo<T>()``` returns ```null``` for objects and strings, or ```default(T)``` for value types. 

Thus ```cmd.ReadTo<int>()``` in case of ```@@rowcount = 0``` returns 0. 
    
If ```select``` returns more than one record, then ```ReadTo<T>()``` takes the first only.  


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
public User GetUserById(int id)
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
public async Task<User> GetUserByIdAsync(int id)
{
    return await GetByCommandAsync(cmd =>
    {
        cmd.UseProcedure("dbo.GetUserById");
        cmd.AddIntParam("@Id", id);

        return cmd.ReadToAsync<User>();
    });
}
```
