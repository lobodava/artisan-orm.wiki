`RepositoryBase` is the base class for custom repository derived classes. 

`RepositoryBase`:

* initializes `SqlConnection` and keeps it in public property `Connection`,

* has [three methods for SqlCommand initialization](https://github.com/lobodava/artisan-orm/wiki/RepositoryBase-methods-for-SqlCommand-initialization),

* has [BeginTransaction](https://github.com/lobodava/artisan-orm/wiki/Transactions) method.
***

See also:
* [Getting started](https://github.com/lobodava/artisan-orm/wiki/Getting-started)
* [About Connection Strings](https://github.com/lobodava/artisan-orm/wiki/About-Connection-Strings)
