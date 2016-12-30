Artisan ORM has a bunch of Read methods to get data from a database:

| Method                          | Description                                                                       |
|:--------------------------------|:----------------------------------------------------------------------------------|
| `ReadTo<T>`                     | to read a single object or value using an existing mapper                         |
| `ReadToAsync<T>`                | to read a single object or value asynchronously using an existing mapper          |
| `ReadAs<T`                      | to read a single object or value using automapping                                |
| `ReadAsAsync<T>`                | to read a single object asynchronously using automapping                          |
| `ReadToList<T>`                 | to read a list of objects or values using an existing mapper                      |
| `ReadToListAsync<T>`            | to read a list of objects or values asynchronously using an existing mapper       |
| `ReadAsList<T>`                 | to read a list of objects or values using automapping                             |
| `ReadAsListAsync<T>`            | to read a list of objects asynchronously using automapping                        |
| `ReadToArray<T>`                | to read an array of objects or values using an existing mapper                    |
| `ReadToArrayAsync<T>`           | to read an array list of objects or values asynchronously using an existing mapper|
| `ReadAsArray<T>`                | to read an array list of objects or values using an automapping                   |
| `ReadAsArrayAsync<T>`           | to read an array list of objects asynchronously using an automapping              |
| `ReadToObjectRow<T>`            | to read a single ObjectRow using an existing mapper                               |
| `ReadToObjectRowAsync<T>`       | to read a single ObjectRow asynchronously using an existing mapper                |
| `ReadAsObjectRows`              | to read ObjectRows using an automapping                                           |
| `ReadAsObjectRowsAsync`         | to read ObjectRows asynchronously  using an automapping                           |
| `ReadToDictionary<TKey, TValue>`|                     |
| `ReadToEnumerable<T>`           |                     |


base.ReadTo<T>(string sql, params SqlParameter[] sqlParameters)


GetByCommand<T>(cmd => {
    cmd.UseProcedure("dbo.GetUserById")
    cmd.AddIntParam("Id", id);

    return cmd.ReadTo<T>()
})  

GetByCommand<T>(cmd => {
    cmd.UseProcedure("dbo.GetUserById")
    cmd.AddIntParam("Id", id);

    return cmd.GetByReader(dr => {
        var user = dr.ReadTo<T>();
        user.RoldeIds = dr.ReadTo<int>();
        
        return user;
    } 
}) 