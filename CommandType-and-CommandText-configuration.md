* Assign the **stored procedure** to the `SqlCommand`: 

    ```C# 
    cmd.UseProcedure("dbo.GetUserById");
    ```

    What it does inside:
    ```
    public static void UseProcedure(this SqlCommand cmd, string procedureName)
    {
        cmd.CommandType = CommandType.StoredProcedure;
        cmd.CommandText = procedureName;
    }
    ```

* Assign the **SQL text** to the `SqlCommand`: 

    ```C# 
    cmd.UseSql("select * from vwUsers");

    -- or

    cmd.UseSql("select * from vwUsers where Id = @Id");
    ```


    What it does inside:
    ```
    public static void UseSql(this SqlCommand cmd, string sql)
    {
        cmd.CommandType = CommandType.Text;
        cmd.CommandText = sql;
    }
    ```

***

See also:
* [RepositoryBase methods for SqlCommand initialization](https://github.com/lobodava/artisan-orm/wiki/RepositoryBase-methods-for-SqlCommand-initialization)
* [SqlCommand "AddParam" extensions](https://github.com/lobodava/artisan-orm/wiki/SqlCommand-%22AddParam%22-extensions)




