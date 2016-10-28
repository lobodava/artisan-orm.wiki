
Artisan ORM provides the following SqlCommand extensions which can be used within GetByCommand<T> method:

* ```ReadTo<T>(), ReadToAsync<T>()``` - reads result of single ```select``` to value types (int, date, bool), string or class, for example:

    ```C#
    return cmd.ReadTo<int>();        // select 0
    return cmd.ReadTo<bool>();       // select cast(0 as bit)
    return cmd.ReadTo<string>();     // select 'Lorem ipsum'
    return cmd.ReadTo<User>();       // select * from vwUsers where Id = @Id
    return cmd.ReadTo<Record>();     // select * from vwRecords where Id = @Id 

    // or async version
    return cmd.ReadToAsync<int>();   // select 0
    ```
    If ```select``` returns nothing, then ```ReadTo<T>()``` returns ```null``` for objects and strings or default(T) for Value Types. For example ```cmd.ReadTo<int>()``` in case of ```@@rowcount = 0``` returns 0. 
    
    If ```select``` returns more than one record, then ```ReadTo<T>()``` takes the first only.   

    ```C#
    // Example of a repository method
    
    public User GetUserById(int id)
    {
        return GetByCommand(cmd =>
        {
            cmd.UseSql("select * from vwUsers where Id = @Id");
            cmd.AddIntParam("@Id", id);

            return cmd.ReadTo<User>();
        });
    }

    // or its async version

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



***

_to be continued soon..._