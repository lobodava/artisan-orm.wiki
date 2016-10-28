
| Sync method            | Async method              | What method does |
|:-----------------------|:--------------------------|:----------------------|
| ```ReadToList<T>()```      | ``` ReadToListAsync<T>()```   | Reads result of a **single** ```select``` to a List of value types (int, date, bool), strings or objects |
| ```ReadToArray<T>()```      | ``` ReadToArrayAsync<T>()```   | Reads result of a **single** ```select``` to an Array value types (int, date, bool), strings or objects |

For example:

```C#
return cmd.ReadToList<int>();        // select Id from from vwUsers order by Id 
return cmd.ReadToArray<bool>();      // select cast(0 as bit) union all select cast(1 as bit)
return cmd.ReadToArray<string>();    // select 'Lorem ipsum' union all select 'dolor sit amet'
return cmd.ReadToList<User>();       // select * from vwUsers order by Id
return cmd.ReadToList<Record>();     // select * from vwRecords order by Id

// or async version
return cmd.ReadToListAsync<int>();   // select Id from from vwUsers order by Id 
```

If ```select``` returns nothing, then ```ReadToList<T>()``` returns an empty ```List<T>``` and ```ReadToArray<T>()``` returns an empty array. 

Example of a repository method:

```C#
public IList<User> GetUsers(int id)
{
    return GetByCommand(cmd =>
    {
        cmd.UseSql("select * from vwUsers order by Id");
        return cmd.ReadToList<User>();
    });
}
```

And its async version:

```C#
public async Task<IList<User>> GetUsersAsync()
{
    return await GetByCommandAsync(cmd =>
    {
        cmd.UseProcedure("dbo.GetUsers");
        return cmd.ReadToListAsync<User>();
    });
}
```
