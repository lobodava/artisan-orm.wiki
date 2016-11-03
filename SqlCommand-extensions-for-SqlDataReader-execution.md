
Artisan ORM provides the following SqlCommand extensions which can be used within ```GetByCommand<T>``` and ```RunCommand```   [SqlCommand initialization](https://github.com/lobodava/artisan-orm/wiki/RepositoryBase-methods-for-SqlCommand-initialization) methods:

* Single Result extensions which use the [Mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers):
    * [cmd.ReadTo&lt;T&gt;()](https://github.com/lobodava/artisan-orm/wiki/cmd.ReadTo)
    * [cmd.ReadToList&lt;T&gt;()](https://github.com/lobodava/artisan-orm/wiki/cmd.ReadToList)
    * [cmd.ReadToArray&lt;T&gt;()](https://github.com/lobodava/artisan-orm/wiki/cmd.ReadToArray)
    * cmd.ReadToRow&lt;T&gt;()
    * cmd.ReadToRows&lt;T&gt;()

* Single Result extensions which use the Reflection:
    * cmd.ReadAs&lt;T&gt;()
    * cmd.ReadAsList&lt;T&gt;()
    * cmd.ReadAsArray&lt;T&gt;()
    * cmd.ReadAsRow()
    * cmd.ReadAsRows()

* Multiple Results extensions where data is read by [SqlDataReader extentions](https://github.com/lobodava/artisan-orm/wiki/SqlDataReader-extentions):
    * [cmd.GetByReader&lt;T&gt;(Func&lt;SqlDataReader, T&gt; func)](https://github.com/lobodava/artisan-orm/wiki/cmd.GetByReader)
    * cmd.ExecuteReader&lt;T&gt;(Action&lt;SqlDataReader&gt; action)