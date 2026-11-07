
Artisan.Orm provides the following `SqlCommand` extensions which can be used within `GetByCommand<T>` and `RunCommand`   [SqlCommand initialization methods](https://github.com/lobodava/artisan-orm/wiki/RepositoryBase-methods-for-SqlCommand-initialization):

* Single-result `To` extensions which use registered mappers for entity types (or scalar conversion for supported simple types), with inline-mapper overloads also available — see [Mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers):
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

* Multiple results extensions where data is read by [SqlDataReader extensions](https://github.com/lobodava/artisan-orm/wiki/SqlDataReader-Extentions):
    * [cmd.GetByReader&lt;T&gt;(Func&lt;SqlDataReader, T&gt; func)](https://github.com/lobodava/artisan-orm/wiki/cmd.GetByReader)
    * `cmd.ExecuteReader(Action<SqlDataReader> action)` — returns the T-SQL `RETURN` value after the callback finishes; this is not an affected-row count.
    * `cmd.ReadToLists<T1, T2>` through `T1, T2, T3, T4` — typed tuples of lists, including async and inline-mapper overloads.

### Async and streaming variants

In the 4.1.0 preparation source, synchronous scalar enumeration includes the first row, and supplied factories are honored for scalar/nullable results as well as objects. SQL NULL in column zero does not suppress a supplied factory; it owns null handling and may read any column. See [Inline Mappers](Inline-Mappers) for the projection contract and [Read Methods Understanding](Read-Methods-Understanding) for the version-specific corrections.

Materializing operations have async variants such as `ReadToAsync`, `ReadToListAsync`, and `ReadAsListAsync`. Deferred asynchronous streams use the names `ReadToAsyncEnumerable` / `ReadAsAsyncEnumerable`, not `ReadToEnumerableAsync`.

`GetByReaderAsync` takes `Func<SqlDataReader, T>` and `ExecuteReaderAsync` takes `Action<SqlDataReader>`. These callbacks are synchronous even though command execution is awaited. Do not pass an async lambda or return a reader-dependent deferred value from them: the reader is disposed when the callback returns. See [cmd.GetByReader](cmd.GetByReader) for signatures and token forwarding.

The helpers dispose readers they create and close a connection only when they opened it. Keep the command/repository alive throughout deferred enumeration. Reader-level materializing operations normally advance to the next result set; reader-level async streams do not and leave reader disposal to their caller.

In 4.1.0, async command materializers forward cancellation to connection opening, command execution, row reads, and result advancement. This does not make synchronous user callbacks asynchronous or automatically interrupt their work. See [Streaming with IAsyncEnumerable](Streaming-Async-Enumerable) for stream-specific lifetime behavior.

Sources: [synchronous extensions](https://github.com/lobodava/artisan-orm/blob/master/Artisan.Orm/SqlCommandExtensions_Sync.cs), [async extensions](https://github.com/lobodava/artisan-orm/blob/master/Artisan.Orm/SqlCommandExtensions_Async.cs).

***

See also:
* [Read Methods Understanding](https://github.com/lobodava/artisan-orm/wiki/Read-Methods-Understanding)
