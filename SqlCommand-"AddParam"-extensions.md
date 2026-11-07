Below is the table of the corresponding types in C# and SQL Server, and "AddParam" extension methods used in Artisan.Orm.

| C# Type         | SQL Server Type        | Artisan.Orm Method                   |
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
| TimeSpan        | time(_s_)              | AddTimeParam()                       |
| DateTime        | smalldatetime          | AddSmallDateTimeParam()              |
| DateTime        | datetime               | AddDateTimeParam()                   |
| DateTime        | datetime2(_s_)         | AddDateTime2Param()                  |
| DateTimeOffset  | datetimeoffset(_s_)    | AddDateTimeOffsetParam()             |
| Guid            | uniqueidentifier       | AddGuidParam()                       |
| Byte[8]         | binary(8)              | AddRowVersionParam()                 |
| String          | binary(8)              | AddRowVersionFromBase64StringParam() |
| Int64           | binary(8)              | AddRowVersionFromInt64Param()        |
| IEnumerable&lt;T&gt;<br/>DataTable| [UDTT](https://github.com/lobodava/artisan-orm/wiki/User-Defined-Table-Types)| [AddTableParam()](https://github.com/lobodava/artisan-orm/wiki/cmd.AddTableParam) |

See examples of the "AddParam" extensions in [SqlParameterTest.cs](https://github.com/lobodava/artisan-orm/blob/master/Tests/Tests/SqlParameterTest.cs) file and associated [Stored Procedures](https://github.com/lobodava/artisan-orm/tree/master/Database/5.%20Procedures/SqlParameters).

### String normalization: `trimToNull` and `truncate`

This section describes the corrected source contract being prepared for **4.1.0**. The fix is recorded in the **4.1.0** section of [CHANGELOG.md](https://github.com/lobodava/artisan-orm/blob/master/CHANGELOG.md); check whether an installed NuGet package includes it. Earlier implementations called the string helpers but discarded their return values.

| Method | Size | Optional flags |
| --- | --- | --- |
| `AddVarcharParam` / `AddNVarcharParam` | Supplied `size` | `trimToNull = false`, `truncate = false` |
| `AddVarcharMaxParam` / `AddNVarcharMaxParam` | `-1` (SQL MAX) | `trimToNull = false`; no `truncate` argument |

The sized methods process the value in this order:

1. If `trimToNull` is enabled, trim leading/trailing whitespace. An empty or whitespace-only result becomes null.
2. For a non-null result, truncate to `size` when `truncate` is enabled. Otherwise, reject a value longer than `size` with `ArgumentException` **before adding the parameter**.
3. Store null as `DBNull.Value`; otherwise store the resulting string. Preserve the requested SQL type, size, and input direction.

With both flags disabled, an empty string remains empty and whitespace is preserved, subject to the length check. Null input becomes `DBNull.Value` with any flag combination. MAX methods perform only the optional trimming and null conversion.

For `size = 3`:

| Input | `trimToNull` | `truncate` | Result |
| --- | --- | --- | --- |
| `null` | either | either | `DBNull.Value` |
| `""` | false | false | `""` |
| `"   "` | false | false | `"   "` |
| `"   "` | true | false | `DBNull.Value` |
| `"  abc  "` | true | false | `"abc"` (fits after trimming) |
| `"  abcdef  "` | true | true | `"abc"` |
| `"  abc"` | false | true | `"  a"` |
| `"abcd"` | false | false | `ArgumentException`; no parameter added |

```C#
using var cmd = new Microsoft.Data.SqlClient.SqlCommand();
cmd.AddVarcharParam("@Code", 3, "  abcdef  ", trimToNull: true, truncate: true);
// Value == "abc", SqlDbType.VarChar, Size == 3.

cmd.AddNVarcharParam("@OptionalName", 3, "   ", trimToNull: true);
// Value == DBNull.Value, SqlDbType.NVarChar, Size == 3.

cmd.AddVarcharMaxParam("@Text", "  text  ", trimToNull: true);
// Value == "text", Size == -1.

cmd.AddNVarcharMaxParam("@Blank", "   ", trimToNull: true);
// Value == DBNull.Value, Size == -1.
```

Import `Artisan.Orm` for these extension methods. No preliminary `TrimToNull()` or `TruncateTo()` call is needed in the corrected version. Enable truncation only when shortening the field is part of the application's contract; leave it disabled when an overlong identifier or other value should be rejected.

Implementation: [SqlCommandExtensions_Parameters.cs](https://github.com/lobodava/artisan-orm/blob/master/Artisan.Orm/SqlCommandExtensions_Parameters.cs). Regression coverage: [StringParameterTest.cs](https://github.com/lobodava/artisan-orm/blob/master/Tests/Tests/StringParameterTest.cs).

### Decimal precision and `truncateFraction`

`AddDecimalParam(name, precision, scale, value, truncateFraction: false)` validates precision 1..38 and scale 0..precision, even when the nullable value is null. A value such as 0.25 fits decimal(2,2): the leading zero does not consume an integer digit.

The default rejects nonzero fractional digits beyond scale. Insignificant trailing zeroes are accepted. With `truncateFraction: true`, the parameter value is truncated toward zero before it reaches SQL Server: at scale 2, 1.239 becomes 1.23 and -1.239 becomes -1.23. Integer overflow is rejected. For rounding, round explicitly in application code before adding the parameter.

Earlier implementations did not actually truncate and could let SQL conversion round instead. Review callers that relied on that behavior when upgrading to 4.1.0.

### Procedure parameter discovery

Dictionary arguments accept either `"Id"` or `"@Id"` for SQL parameter `@Id` in 4.1.0. Supply a logical parameter only once. This name normalization does not infer a parameter type or bypass the procedure contract.

`AddParams` derives procedure metadata when needed; the explicit `Add*Param` helpers above avoid that discovery. In 4.1.0, discovered metadata is scoped to database/connection identity and the schema-qualified procedure, cloned for each command, and separated from the legacy public unscoped cache. A connection using integrated/token authentication reuses metadata within that connection instance. See [parameter-cache details](Performance-Notes#procedure-parameter-metadata-caching) and [4.1.0 changes](Whats-New-in-v4.1) before relying on cache reuse across repositories.
