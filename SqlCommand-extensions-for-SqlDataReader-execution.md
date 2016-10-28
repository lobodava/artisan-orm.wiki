
Artisan ORM provides the following SqlCommand extensions which can be used within ```GetByCommand<T>``` and ```RunCommand``` methods:

* [cmd.ReadTo&lt;T&gt;()](https://github.com/lobodava/artisan-orm/wiki/cmd.ReadTo)
* [cmd.ReadToList&lt;T&gt;()](https://github.com/lobodava/artisan-orm/wiki/cmd.ReadToList)
* [cmd.ReadToArray&lt;T&gt;()](https://github.com/lobodava/artisan-orm/wiki/cmd.ReadToArray)
* cmd.ReadToRow()
* cmd.ReadToRows()
* [cmd.GetByReader&lt;T&gt;(Func&lt;SqlDataReader, T&gt; func)](https://github.com/lobodava/artisan-orm/wiki/cmd.GetByReader)
* cmd.ExecuteReader&lt;T&gt;(Action&lt;SqlDataReader&gt; action)