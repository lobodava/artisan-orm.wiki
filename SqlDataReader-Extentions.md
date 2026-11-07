### SqlDataReader extensions for reading data

Word "Read" in extension name means reading of one result set from one ```select```. 

Materializing reader extensions such as `ReadTo`, `ReadToList`, and `ReadToArray` call `NextResult()` after consuming the current result set by default, including an empty set. This allows to read multiple result sets one by one:

```C#
var grandRecord   = reader.ReadTo<GrandRecord>();
var records       = reader.ReadToList<Record>();
var childRecords  = reader.ReadToList<ChildRecord>();
```

These materializing extensions accept `bool getNextResult = true`; pass `false` to retain the current result set. Do not add another `NextResult()` after a default read. Reader-level `ReadToAsyncEnumerable` / `ReadAsAsyncEnumerable` are different: they stream only the current result set and do not advance it. Advance explicitly after enumeration when needed.

In the source being prepared for 4.1.0, overloads with an explicit `createFunc` invoke it for each row they read, including scalar/nullable projections and rows whose first column is SQL NULL. The factory controls null handling; the reader does not replace its result with column-zero scalar conversion. Empty result sets do not invoke the factory, and the `getNextResult` policy remains unchanged. See [Inline Mappers](Inline-Mappers) for an example.

SqlDataReader extensions for data reading:

* `To` extensions which use the [Mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers):
    * `reader.ReadTo<T>`
    * `reader.ReadToList<T>`
    * `reader.ReadToArray<T>`
    * `reader.ReadToObjectRow<T>`
    * `reader.ReadToObjectRows<T>`
    * `reader.ReadToDictionary<TKey,TValue>`

* `As` extensions which use the [Auto-Mapping](https://github.com/lobodava/artisan-orm/wiki/Auto-Mapping):
    * `reader.ReadAs<T>`
    * `reader.ReadAsList<T>`
    * `reader.ReadAsArray<T>`
    * `reader.ReadAsObjectRow`
    * `reader.ReadAsObjectRows`
    * `reader.ReadAsDictionary<TKey,TValue>`

* Extension for reading data within action parameter:
    * reader.Read(Action<SqlDataReader>)

Example:
```C#
public User? GetById(int id)
{
    return GetByCommand(cmd =>
    {
        cmd.UseProcedure("dbo.GetUserById");
        cmd.AddIntParam("@Id", id);

        return cmd.GetByReader(reader =>
        {
            var user     = reader.ReadTo<User>();
            var roleIds = reader.ReadToArray<byte>();
            if (user != null) user.RoleIds = roleIds;
            
            return user;
        });
    });
}
```

Where the stored procedure `dbo.GetUserById` looks like this:

```SQL
create procedure dbo.GetUserById
    @Id    int
as
begin
    set nocount on;

    -- read User

    select Id, [Login], Name, Email from dbo.Users where Id = @Id;

    -- read User RoleIds

    select RoleId from dbo.UserRoles where UserId = @Id;
end;

```

### SqlDataReader extensions for getting data

The class 'SqlDataReader' (of `Microsoft.Data.SqlClient` namespace) has standard `Get` methods like: `GetInt32`, `GetBoolean` or `GetString`.
The `Get` methods are used to read column values. 

Within Artisan.Orm the Get methods are used in Mappers and in manual object properties reading.

Artisan.Orm extends the list of `Get` methods by adding the `Nullable` versions: `GetInt32Nullable`, `GetBooleanNullable` or `GetStringNullable`, and other useful methods:

| "Get" extensions |
|:-----------------|
|GetBooleanNullable  |
|GetByteNullable |
|GetBytesNullable|
|GetInt16Nullable|
|GetInt32Nullable  |
|GetInt64Nullable  |
|GetFloatNullable|
|GetDoubleNullable|
|GetBigDecimal|
|GetBigDecimalNullable|
|GetCharacter   |
|GetCharacterNullable|
|GetStringNullable  |
|GetDateTimeNullable  |
|GetDateTimeOffsetNullable  |
|GetTimeSpanNullable  |
|GetGuidNullable |
|GetGuidFromString|
|GetGuidFromStringNullable|
|GetBytesFromRowVersion  |
|GetInt64FromRowVersion |
|GetInt64FromRowVersionNullable |
|GetBase64StringFromRowVersion |
|GetByteArrayFromString |
|GetInt16ArrayFromString  |
|GetInt32ArrayFromString |

Typed getters do not automatically widen SQL values: use `GetByte` for `tinyint`, `GetInt32` for `int`, and `GetBoolean` for `bit`. Reader ordinals must match the SELECT projection, not the order in which C# properties are declared. Preserve SQL NULL with the nullable getters or an explicit `IsDBNull` check.

`GetGuidFromString` / `GetGuidFromStringNullable` parse a textual GUID into `Guid` / `Guid?`. To read a native nullable `uniqueidentifier` into a `string?`, use `reader.GetGuidNullable(ordinal)?.ToString()`. These conversions go in opposite directions. `GetUtcDateTime` marks an already-UTC stored value; it does not convert a local time zone to UTC.

Examples:

```C#
public IList<User> GetUsersWithRoles()
{
    return GetByCommand(cmd =>
    {
        cmd.UseSql( "select * from dbo.vwUsers; " +
                    "select UserId, RoleId from dbo.UserRoles;" +
                    "select Id, Code, Name from dbo.Roles");

        return cmd.GetByReader(reader =>
        {
            var users = reader.ReadToList<User>();
            var userRoles = reader.ReadToList(r => new {UserId = r.GetInt32(0), RoleId = r.GetByte(1)});
            var roles = reader.ReadAsList<Role>();
                
            reader.Close();

            foreach (var user in users)
            {
                user.Roles = new List<Role>();

                foreach (var role in roles)
                    if (userRoles.Any(ur => ur.UserId == user.Id && ur.RoleId == role.Id))
                        user.Roles.Add(role);
            }

            return users;
        });
    });
}
```










