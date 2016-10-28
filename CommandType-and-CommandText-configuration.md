* Assign the **stored procedure** to the SqlCommand 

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

* Assign the **SQL text** to the SqlCommand 

    ```C# 
    cmd.UseSql("select * from vwUsers");
    ```

    What it does inside:
    ```
    public static void UseSql(this SqlCommand cmd, string sql)
    {
        cmd.CommandType = CommandType.Text;
        cmd.CommandText = sql;
    }
    ```
