### Artisan.ORM documentation

[Install Artisan.ORM 4.1.0](https://www.nuget.org/packages/Artisan.ORM/4.1.0) · [Release notes and downloads](https://github.com/lobodava/artisan-orm/releases/tag/v4.1.0)

* [What's New in 4.1.0](https://github.com/lobodava/artisan-orm/wiki/Whats-New-in-v4.1)

* [What's New in v4](https://github.com/lobodava/artisan-orm/wiki/Whats-New-in-v4)

* [The Sample](https://github.com/lobodava/artisan-orm/wiki/The-Sample)

* [Getting Started](https://github.com/lobodava/artisan-orm/wiki/Getting-Started)
    * [Claude Code skill](https://github.com/lobodava/artisan-orm/wiki/Claude-Code-Skill)

* [RepositoryBase](https://github.com/lobodava/artisan-orm/wiki/RepositoryBase)
    * [SqlCommand Initialization](https://github.com/lobodava/artisan-orm/wiki/RepositoryBase-methods-for-SqlCommand-initialization)
    * [About Connection Strings](https://github.com/lobodava/artisan-orm/wiki/About-Connection-Strings)

* [Read-methods understanding](https://github.com/lobodava/artisan-orm/wiki/Read-Methods-Understanding)
    * [ReadToDictionary & ReadAsDictionary](https://github.com/lobodava/artisan-orm/wiki/ReadToDictionary-and-ReadAsDictionary-extension-methods)

* [SqlCommand Extensions](https://github.com/lobodava/artisan-orm/wiki/SqlCommand-Extensions)
    * [SqlParam typed parameter factories](https://github.com/lobodava/artisan-orm/wiki/SqlParam)
    * [CommandType and CommandText configuration](https://github.com/lobodava/artisan-orm/wiki/CommandType-and-CommandText-configuration)
    * [SqlCommand "AddParam" extensions](https://github.com/lobodava/artisan-orm/wiki/SqlCommand-%22AddParam%22-extensions)
    * [SqlCommand extensions for SqlDataReader execution](https://github.com/lobodava/artisan-orm/wiki/SqlCommand-extensions-for-SqlDataReader-execution)
    * [cmd.AddTableParam](https://github.com/lobodava/artisan-orm/wiki/cmd.AddTableParam)
        * [cmd.AddTableParam for Ids](https://github.com/lobodava/artisan-orm/wiki/cmd.AddTableParam-for-Ids)
        * [cmd.AddTableRowParam](https://github.com/lobodava/artisan-orm/wiki/cmd.AddTableRowParam)

* [SqlDataReader extensions](https://github.com/lobodava/artisan-orm/wiki/SqlDataReader-Extentions)

* [Mappers](https://github.com/lobodava/artisan-orm/wiki/Mappers)
    * [What is ObjectRow?](https://github.com/lobodava/artisan-orm/wiki/What-is-ObjectRow%3F)
    * [What the Mappers are for?](https://github.com/lobodava/artisan-orm/wiki/What-the-Mappers-are-for%3F)
    * [RequiredMethod for MapperFor Attribute](https://github.com/lobodava/artisan-orm/wiki/RequiredMethod-for-MapperFor-Attribute)
    * [Compile-time mapper validation (Roslyn)](https://github.com/lobodava/artisan-orm/wiki/Compile-time-Mapper-Validation)
    * [Auto-Mapping](https://github.com/lobodava/artisan-orm/wiki/Auto-Mapping)
    * [Inline Mappers](https://github.com/lobodava/artisan-orm/wiki/Inline-Mappers)

* [User Defined Table Types](https://github.com/lobodava/artisan-orm/wiki/User-Defined-Table-Types)

* [Negative identities and object graph saving](https://github.com/lobodava/artisan-orm/wiki/Negative-identities-and-object-graph-saving)

* [Artisan Way of DataReply](https://github.com/lobodava/artisan-orm/wiki/Artisan-Way-of-Data-Reply)

* [Transactions](https://github.com/lobodava/artisan-orm/wiki/Transactions)

* [Code Generation](https://github.com/lobodava/artisan-orm/wiki/Code-Generation)

* [INode Interface and ToTree Methods](https://github.com/lobodava/artisan-orm/wiki/INode-Interface-and-ToTree-Methods)

### v4 features

* [BulkCopy](https://github.com/lobodava/artisan-orm/wiki/BulkCopy)

* [ReadToLists — multi result sets](https://github.com/lobodava/artisan-orm/wiki/ReadToLists-Multi-Result-Sets)

* [MergeJoin](https://github.com/lobodava/artisan-orm/wiki/MergeJoin)

* [Streaming with IAsyncEnumerable](https://github.com/lobodava/artisan-orm/wiki/Streaming-Async-Enumerable)

### Reference

* [Output Parameters](https://github.com/lobodava/artisan-orm/wiki/Output-Parameters)

* [JSON Parameters (.NET 8 and .NET 10)](https://github.com/lobodava/artisan-orm/wiki/Json-Parameters-NET6)

* [DateOnly / TimeOnly (.NET 8 and .NET 10)](https://github.com/lobodava/artisan-orm/wiki/DateOnly-TimeOnly-NET6)

### Patterns & integration

* [Using Artisan.Orm in ASP.NET Core](https://github.com/lobodava/artisan-orm/wiki/Using-Artisan-in-ASP.NET-Core)

* [Testing Your Repository](https://github.com/lobodava/artisan-orm/wiki/Testing-Your-Repository)

* [Performance Notes](https://github.com/lobodava/artisan-orm/wiki/Performance-Notes)

### Background reading

The articles below are the long-form narrative behind Artisan.Orm — the *why* and the *how it evolved*. Originally published on CodeProject between 2016 and 2021, re-published here under [CC-BY-SA-4.0](https://github.com/lobodava/artisan-orm/blob/master/articles/LICENSE) after CodeProject went read-only in late 2024.

* [1. How to Save an Object Graph in Master-Detail Relationship with One Stored Procedure](https://github.com/lobodava/artisan-orm/blob/master/articles/01-object-graph-saving.md) — pairs with *Negative identities and object graph saving*.

* [2. Artisan.Orm — How to Reinvent the Wheel](https://github.com/lobodava/artisan-orm/blob/master/articles/02-artisan-orm.md) — the origin story of the library.

* [3. The Artisan Way of Data Reply](https://github.com/lobodava/artisan-orm/blob/master/articles/03-data-reply.md) — pairs with *Artisan Way of DataReply*.

* [4. Combination of Id-ParentId and HierarchyId Approaches to Hierarchical Data](https://github.com/lobodava/artisan-orm/blob/master/articles/04-hierarchyid-combination.md) — pairs with *INode Interface and ToTree Methods*.

See [`articles/README.md`](https://github.com/lobodava/artisan-orm/blob/master/articles/README.md) in the main repo for the full index.
