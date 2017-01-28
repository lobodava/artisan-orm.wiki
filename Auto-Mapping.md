The `ReadAs` methods use auto-mapping based on the expression trees compilation.

* When `SqlDataReader` reads the first row of the certain type for the first time after application start, it calls the [expression trees](https://msdn.microsoft.com/en-us/library/mt654263.aspx) builder which uses the API.
* The expression trees builder looks for the columns names in `SqlDataReader` and matches them to target object properties.
* Then the expression trees are compiled to `Func<SqlDataReader, T>` mapping delegate.
* This mapping delegate is cached in a dictionary with a composite string key.
* The composite key consists of the `SqlCommand` text and the full name of target object type.
* Therefore every next `SqlDataReader` read uses compiled and cached mapping delegate.

So auto-mapping performance is almost the same as the performance of handwritten mappers.    