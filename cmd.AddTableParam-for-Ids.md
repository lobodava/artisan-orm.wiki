Sometimes it is necessary to pass to a stored procedure a list of identifiers.

Artisan ORM provides overloads for cmd.AddTableParam method than can create such Id-tables for `Byte`, `Int16`, `Int32` and `Int64` types:

```C#
public static void AddTableParam(this SqlCommand cmd, string parameterName, IEnumerable<byte> ids)

public static void AddTableParam(this SqlCommand cmd, string parameterName, IEnumerable<short> ids)

public static void AddTableParam(this SqlCommand cmd, string parameterName, IEnumerable<int> ids)

public static void AddTableParam(this SqlCommand cmd, string parameterName, IEnumerable<long> ids)
```

If you intend to use these overloads, make sure that the following [user-defined table types](https://github.com/lobodava/artisan-orm/wiki/User-Defined-Table-Types) are created in your database:

```SQL
create type dbo.TinyIntIdTableType as table
(
	Id tinyint not null primary key clustered
);

GO

create type dbo.SmallIntIdTableType as table
(
	Id smallint not null primary key clustered
);

GO

create type dbo.IntIdTableType as table
(
	Id int not null primary key clustered
);

GO

create type dbo.BigIntIdTableType as table
(
	Id bigint not null primary key clustered
);
```

Then you can add table valued parameters in your stored procedures like this:

```SQL
create procedure dbo.SaveUser
    @User    dbo.UserTableType	     readonly,
    @RoleIds dbo.TinyIntIdTableType  readonly
as

-- or

create procedure dbo.DeleteUsers
    @UserIds dbo.IntIdTableType	     readonly
as
```

See the example of full [stored procedure](https://github.com/lobodava/artisan-orm/blob/master/Database/5.%20Procedures/Users/SaveUser.sql) with Id-table use. 



