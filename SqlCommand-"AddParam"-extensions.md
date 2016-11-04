Below is the table of the corresponding types in C# and SQL Server, and "AddParam" extension methods used in Artisan ORM.

| C# Type         | SQL Server Type        | Artisan ORM Method                   |
|:----------------|:-----------------------|:-------------------------------------|
| Boolean         | bit                    | AddBitParam()                        |
| Byte            | tinyint                | AddTinyIntParam()                    |
| Int16           | smallint               | AddSmallIntParam()                   |
| Int32           | int                    | AddIntParam()                        |
| Int64           | bigint                 | AddBigIntParam()                     |
| Decimal         | decimal(_p_,_s_)       | AddDecimalParam()                    |
| Decimal         | smallmoney             | AddSmallMoneyParam()                 |
| Decimal         | money                  | AddMoneyParam()                      |
| Single/float    | real / float(24)       | AddRealParam()                       |
| Double          | float(_s_)             | AddFloatParam()                      |
| Char            | char                   | AddCharParam()                       |
| Char            | nchar                  | AddNCharParam()                      |
| String          | varchar(_s_)           | AddVarcharParam()                    |
| String          | nvarchar(_s_)          | AddNVarcharParam()                   |
| String          | varchar(max)           | AddVarcharMaxParam()                 |
| String          | nvarchar(max)          | AddNVarcharMaxParam()                |
| Byte[]          | binary(_s_)            | AddBinaryParam()                     |
| Byte[]          | varbinary(_s_)         | AddVarbinaryParam()                  |
| Byte[]          | varbinary(max)         | AddVarbinaryMaxParam()               |
| DateTime        | date                   | AddDateParam()                       |
| Boolean         | time(_s_)              | AddTimeParam()                       |
| DateTime        | smalldatetime          | AddSmallDateTimeParam()              |
| DateTime        | datetime               | AddDateTimeParam()                   |
| DateTime        | datetime2(_s_)         | AddDateTime2Param()                  |
| DateTimeOffset  | datetimeoffset(_s_)    | AddDateTimeOffsetParam()             |
| Guid            | uniqueidentifier       | AddGuidParam()                       |
| Byte[8]         | binary(8)              | AddRowVersionParam()                 |
| String          | binary(8)              | AddRowVersionFromBase64StringParam() |
| Int64           | binary(8)              | AddRowVersionFromInt64Param()        |
| IEnumerable&lt;T&gt;<br/>DataTable| [UDTT](https://github.com/lobodava/artisan-orm/wiki/User-Defined-Table-Types)| [AddTableParam()](https://github.com/lobodava/artisan-orm/wiki/cmd.AddTableParam) |

See examples of the "AddParam" extensions in [SqlParemeterTest.cs](https://github.com/lobodava/artisan-orm/blob/master/Tests/SqlParemeterTest.cs) file and associated [Stored Procedures](https://github.com/lobodava/artisan-orm/tree/master/Database/5.%20Procedures/SqlParameters).
