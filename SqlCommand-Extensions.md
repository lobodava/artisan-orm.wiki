Artisan ORM provides the following SqlCommand extensions which can be used withing GetByCommand<T> method:

* ```ReadTo<T>()``` - reads result of single ```select``` to value types (int, date, bool), string or class, for example:

    ```C#
    return cmd.ReadTo<int>();        // select 0
    return cmd.ReadTo<bool>();       // select cast(0 as bit)
    return cmd.ReadTo<string>();     // select 'Lorem ipsum'
    return cmd.ReadTo<User>();       // select * from vwUsers where Id = @Id
    return cmd.ReadTo<Record>();     // select * from vwRecords where Id = @Id 
    ```




Artisan ORM provides SqlCommand extensions for a command configuration and SqlDataReader execution.

## SqlCommand configuration extensions

* Assign a stored procedure to the SqlCommand 

    ```C# 
    cmd.UseProcedure("dbo.GetUserById");
    ```

* Assign a SQL text to the SqlCommand 

    ```C# 
    cmd.UseSql("select * from vwUsers");
    ```

***

_to be continued soon..._