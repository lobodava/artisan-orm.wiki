
Artisan ORM provides the following `SqlCommand` extensions which can be used within `GetByCommand<T>` and `RunCommand`   [SqlCommand initialization methods](https://github.com/lobodava/artisan-orm/wiki/RepositoryBase-methods-for-SqlCommand-initialization):

* Single Result `To` extensions which use the [Mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers):
    * [cmd.ReadTo&lt;T&gt;](https://github.com/lobodava/artisan-orm/wiki/cmd.ReadTo)
    * [cmd.ReadToList&lt;T&gt;](https://github.com/lobodava/artisan-orm/wiki/cmd.ReadToList)
    * [cmd.ReadToArray&lt;T&gt;](https://github.com/lobodava/artisan-orm/wiki/cmd.ReadToArray)
    * cmd.ReadToObjectRow&lt;T&gt;
    * cmd.ReadToObjectRows&lt;T&gt;
    * cmd.ReadToDictionary&lt;TKey, TValue&gt;
    * cmd.ReadToEnumerable&lt;T&gt;

* Single Result `As` extensions which use [auto mapping](https://github.com/lobodava/artisan-orm/wiki/Auto-Mapping):
    * cmd.ReadAs&lt;T&gt;
    * cmd.ReadAsList&lt;T&gt;
    * cmd.ReadAsArray&lt;T&gt;
    * cmd.ReadAsObjectRow
    * cmd.ReadAsObjectRows
    * cmd.ReadAsDictionary&lt;TKey, TValue&gt;
    * cmd.ReadAsEnumerable&lt;T&gt;

* Multiple results extensions where data is read by [SqlDataReader extentions](https://github.com/lobodava/artisan-orm/wiki/SqlDataReader-extentions):
    * [cmd.GetByReader&lt;T&gt;(Func&lt;SqlDataReader, T&gt; func)](https://github.com/lobodava/artisan-orm/wiki/cmd.GetByReader)
    * cmd.ExecuteReader&lt;T&gt;(Action&lt;SqlDataReader&gt; action)

***

See also:
* [Read Methods Understanding](https://github.com/lobodava/artisan-orm/wiki/Read-Methods-Understanding)