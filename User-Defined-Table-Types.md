The [User Defined Table Type](https://msdn.microsoft.com/en-us/library/ms175007.aspx) is a MS SQL Server object. For example:

```SQL
create type dbo.UserTableType as table
(
    Id	     int            not null    primary key clustered,
    [Login]  varchar(20)    not null    ,
    Name     nvarchar(50)   not null    ,
    Email    varchar(50)    not null
);
```

A variable of the User Defined Table Type can be passed to a stored procedure as a parameter. 

```SQL
create procedure dbo.SaveUsers
    @Users dbo.UserTableType readonly
as
begin
    ...
end;
```

ADO.NET can create a variable of the User Defined Table Type taking DataTable as a parameter or ```SqlDbType.Structured```.

 

