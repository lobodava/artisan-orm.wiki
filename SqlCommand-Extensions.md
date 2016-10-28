Artisan ORM provides SqlCommand extensions for command configuration, parameter addition and SqlDataReader execution.

## SqlCommand configuration extensions

* Assign a stored procedure to the SqlCommand 

    ```C# 
    cmd.UseProcedure("dbo.GetUserById");
    ```

* Assign a SQL text to the SqlCommand 

    ```C# 
    cmd.UseSql("select * from vwUsers");
    ```

## SqlCommand parameter extensions

See examples of the parameter extensions in [SqlParemeterTest.cs](https://github.com/lobodava/artisan-orm/blob/master/Tests/SqlParemeterTest.cs) file and associated [Stored Procedures](https://github.com/lobodava/artisan-orm/tree/master/Database/5.%20Procedures/SqlParameters).

Below is a table of the corresponding types in C# and SQL Server, and the methods used in Artisan ORM.

| C# Type         | SQL Server Type        | Artisan ORM Method                   |
|:----------------|:-----------------------|:-------------------------------------|
| Boolean         | bit                    | AddBitParam()                        |
| Byte            | tinyint                | AddTinyIntParam()                    |
| Int16           | smallint               | AddSmallIntParam()                   |
| Int32           | int                    | AddIntParam()                        |
| Int64           | bigint                 | AddBigIntParam()                     |
| Decimal         | decimal(p,s)           | AddDecimalParam()                    |
| Decimal         | smallmoney             | AddSmallMoneyParam()                 |
| Decimal         | money                  | AddMoneyParam()                      |
| Single/float    | real / float(24)       | AddRealParam()                       |
| Double          | float(_size_)          | AddFloatParam()                      |
| Char            | char                   | AddCharParam()                       |
| Char            | nchar                  | AddNCharParam()                      |
| String          | varchar(_size_)        | AddVarcharParam()                    |
| String          | nvarchar(_size_)       | AddNVarcharParam()                   |
| String          | varchar(max)           | AddVarcharMaxParam()                 |
| String          | nvarchar(max)          | AddNVarcharMaxParam()                |
| Byte[]          | binary(_size_)         | AddBinaryParam()                     |
| Byte[]          | varbinary(_size_)      | AddVarbinaryParam()                  |
| Byte[]          | varbinary(max)         | AddVarbinaryMaxParam()               |
| DateTime        | date                   | AddDateParam()                       |
| Boolean         | time(_size_)           | AddTimeParam()                       |
| DateTime        | smalldatetime          | AddSmallDateTimeParam()              |
| DateTime        | datetime               | AddDateTimeParam()                   |
| DateTime        | datetime2(_size_)      | AddDateTime2Param()                  |
| DateTimeOffset  | datetimeoffset(_size_) | AddDateTimeOffsetParam()             |
| Guid            | uniqueidentifier       | AddGuidParam()                       |
| Byte[8]         | binary(8)              | AddRowVersionParam()                 |
| String          | binary(8)              | AddRowVersionFromBase64StringParam() |
| Int64           | binary(8)              | AddRowVersionFromInt64Param()        |
| DataTable       | [UDTT](https://github.com/lobodava/artisan-orm/wiki/User-Defined-Table-Types)| AddTableParam() |


## SqlCommand extensions for SqlDataReader execution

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