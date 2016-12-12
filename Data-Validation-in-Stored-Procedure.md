There are at least two cases when we can expect errors while saving data to database:
* Data concurrency (in case of RowVersion use)
* Breaking table constaints or other rules applicable to the set of records.

If all the data don't sit in cache, we can not check the above cases not on a web client, not in a business layer, but only in database.

For example, the rule is that a user login has to be unique in the User table. So when we execute the `dbo.SaveUser` procedure, we should expect successful and unsuccessful data saving. Unsuccessful path can also be divided on unexpected behavior, like deadlocks, and expected, like login non-uniqueness or data concurrency.

Unexpected behavior of SqlCommand execution usually ends with `SqlException` and should be catched somewhere on up the application level.

But for the expected unsuccessful data saving Artisan.ORM provides exceptions:
* DataConcurrencyException
* DataWarningException

This exceptions can be thrown from a repository method. 

```C#
public User SaveUser(User user)
{
    return GetByCommand(cmd =>
    {
        cmd.UseProcedure("dbo.SaveUser");
        cmd.AddTableRowParam("@User", user);
        cmd.AddTableParam("@RoleIds", user.RoleIds);

        return cmd.GetByReader(reader =>
        {
            if (ParseDataStatus(reader.ReadTo<string>()) == DataStatus.Warning)
                throw new DataWarningException(reader.ReadToArray<DataMessage>());
            
            return reader.ReadTo<User>();
        });
    });
}
```

Example of the stored procedure for the above repository method is [here](https://github.com/lobodava/artisan-orm/blob/master/Database/5.%20Procedures/Users/SaveUser.sql) and for many users [here](https://github.com/lobodava/artisan-orm/blob/master/Database/5.%20Procedures/Users/SaveUsers.sql). 








