The `ReadToDictionary` and `ReadToDictionary` extension methods read result of a **single** `select` resultset with multiple records to a `System.Collections.Generic.Disctionary` where the first column of the resultset is used as a dictionary key. A dictionary value depends on the `TValue` type. 

If the `TValue` type is a value (int, date, bool or string) then the second column of the resultset is used as a dictionary value.

If the `TValue` type is an object then the whole record of the resultset (starting again from the first column) is used as a dictionary value.

In case when the `TValue` type is an object:
    * `ReadToDictionary` extension method uses [Mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers) prepared in advance,
    * `ReadAsDictionary` extension method uses [Auto-Mapping](https://github.com/lobodava/artisan-orm/wiki/Auto-Mapping).

When the `TValue` type is a value (int, date, bool or string), it does not matter what to use `ReadToDictionary` or  `ReadAsDictionary`. 

|                       | Sync method                     | Async method                        | 
|:----------------------|:--------------------------------|:------------------------------------|
| **Using mappers**     | `ReadToDictionary<TKey,TValue>` | `ReadToDictionaryAsync<TKey,TValue>`| 
| **Using automappers** | `ReadAsDictionary<TKey,TValue>` | `ReadAsDictionaryAsync<TKey,TValue>`|

If `select` returns nothing, then `ReadToDictionary`` returns an empty `Dictionary<TKey,TValue>`. 

The `ReadToDictionary` extension method on Base, Command and Reader levels ([read more about these levels](https://github.com/lobodava/artisan-orm/wiki/Read-Methods-Understanding)). 

On Base and Command levels the `ReadToDictionary` and `ReadAsDictionary` extension methods:
* Open connection;
* Execute SqlDataReader with `CommandBehavior.SingleResult` flag;
* Read all records of the first `select`;
* Convert and add every record to a dictionary;
* Close connection;
* Return result of `Dictionary<TKey,TValue>` type.

On Reader level the `ReadToDictionary` and `ReadAsDictionary` extension methods:
* Reads all records of the current resultset;
* Converts and adds every record to a dictionary;
* Returns result of `Dictionary<TKey,TValue>` type.

### Examples:

```C#
return cmd.ReadToList<int>();       // select Id from from vwUsers order by Id 
return cmd.ReadToList<bool>();      // select cast(0 as bit) union all select cast(1 as bit)
return cmd.ReadToList<string>();    // select 'Lorem ipsum' union all select 'dolor sit amet'
return cmd.ReadToList<User>();      // select * from vwUsers order by Id
return cmd.ReadToList<Record>();    // select * from vwRecords order by Id

// or async version
return cmd.ReadToListAsync<int>();   // select Id from from vwUsers order by Id 
```

Example of ```ReadToList<T>()``` in repository method:

```C#
public class Repository: RepositoryBase
{
    public Dictionary<byte, string> GetNameDictionary()
    {
        return base.ReadToDictionary<byte, string>("select Name from dbo.Roles");
    }

    public Dictionary<byte,Role> GetRoleToDictionary()
    {
        return base.ReadToDictionary<byte, Role>("select * from dbo.Roles");
    }

    public Dictionary<byte,Role> GetRoleAsDictionary()
    {
        return ReadAsDictionary<byte, Role>("select * from dbo.Roles");
    }

    public async Task<Dictionary<byte,Role>> GetRoleToDictionaryAsync()
    {
        return await ReadToDictionaryAsync<byte, Role>("select * from dbo.Roles");
    }


    {
        cmd.UseSql("select * from vwUsers order by Id");
        return cmd.ReadToList<User>();
    });
}
```

Example of ```ReadToListAsync<T>()``` in async repository method:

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
