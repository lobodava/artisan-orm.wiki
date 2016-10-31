The RepositoryBase constructor:
* finds a connection string,
* creates an SqlConnection living it closed,
* assignes the SqlConnection to its public Connection property.

So if your repository is inherited from the RepositoryBase and when you create a repository method it has an access to the existing but closed Connection.

The are three methods in RepositoryBase that allow to initiate a SqlCommand and pass it as a parameter to Func or Action:

| Sync methods                                |
|:------------------------------------------- |
|```T GetByCommand<T>(Func<SqlCommand, T>)``` |
|```void RunCommand(Action<SqlCommand>)```    |
|```int ExecuteCommand(Action<SqlCommand>)``` |

| Async methods                                   |
|:------------------------------------------------|
|```T GetByCommandAsync<T>(Func<SqlCommand, T>)```|
|```void RunCommandAsync(Action<SqlCommand>)```   |
|```int ExecuteCommandAsync(Action<SqlCommand>)```| 

###GetByCommand

Creates SqlCommand, passes it to Func<SqlCommand, T> argument, returns a result of type T. 
This method is used when we intends to get a result from the command.

Example:

```C#
public User GetUserById(int id)
{
    return GetByCommand( cmd =>  // here is just created SqlCommand 
    {
        // SqlConnection is still closed here
       
        // Configuring command with stored procedure name and parameters 
        cmd.UseProcedure("dbo.GetUserById"); 
        cmd.AddIntParam("@Id", id);         

        // SqlCommand extension opens SqlConnection, 
        // reads data, closes SqlConnection and returns the result.
        return cmd.ReadTo<User>();
    });
}
```

###RunCommand

Creates SqlCommand, passes it to Action<SqlCommand> parameter, returns nothing. 
This method is used when we intend to set variables that are out of the command execution block.

Example:

```C#
public User GetUserById(int id)
{
    User user;

    return RunCommand( cmd =>  // here is just created SqlCommand 
    {
        // SqlConnection is still closed here
       
        // Configuring command with stored procedure name and parameters 
        cmd.UseProcedure("dbo.GetUserById"); 
        cmd.AddIntParam("@Id", id);         

        // SqlCommand extension opens SqlConnection, 
        // reads data, closes SqlConnection.
        user = cmd.ReadTo<User>();
    });

    return user;
}
```

***
to be continued...













