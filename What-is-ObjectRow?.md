In Artisan.Orm:
* `ObjectRow` is `List<object>`
* `ObjectRows` is `List<ObjectRow>`

The `CreateObjectRow` method of Mapper returns an `ObjectRow`:

```C#
public static ObjectRow CreateObjectRow(SqlDataReader dr)
{
    var i = 0;
    return new ObjectRow(4)
    {
        /* 0 - Id    = */  dr.GetInt32   (i)   ,
        /* 1 - Login = */  dr.GetString  (++i) ,
        /* 2 - Name  = */  dr.GetString  (++i) ,
        /* 3 - Email = */  dr.GetString  (++i)
    };
}
```

The following extension methods return `ObjectRow` or `ObjectRows`:
* `ReadToObjectRow<T>`, 
* `ReadToObjectRows<T>`, 
* `ReadAsObjectRow`, 
* `ReadAsObjectRows`.

`To` methods use `CreateObjectRow` of the Mappers and require a type parameter `<T>`. 

`As` methods do not use Mappers and read `ObjectRow` or `ObjectRows` for all columns returned by `SqlDataReader`.  

### What is the ObjectRow for?

[Newtonsoft Json.NET](http://www.newtonsoft.com/json) library serializes an `ObjectRow` as:
```
[ 1, 'smith', 'James Smith', 'jsmith@mail.com']
```
and `ObjectRows` as:
 ```
[
    [ 1, "smith" , "James Smith"  , "james.smith@mail.com"  ],
    [ 2, "marsha", "Marsha Tailor", "marsha.tailor@mail.com"],
    [ 3, "ben"   , "Ben Potter"   , "ben.potter@mail.com"   ]
]
```

The `ObjectRows` serialized format is almost twice more compact than full serialization of `List<User>` where names of properties has to be repeated for each object:
```
[
    {"Id":1 , "Login":"smith"  , "Name":"James Smith"   ,"Email":"james.smith@mail.com"   },
    {"Id":2 , "Login":"marsha" , "Name":"Marsha Tailor" ,"Email":"marsha.tailor@mail.com" },
    {"Id":3 , "Login":"ben"    , "Name":"Ben Potter"    ,"Email":"ben.potter@mail.com"    },
]
```

Especially the `ObjectRows` format is good for big tabular data.

Pros of `ObjectRow` and `ObjectRows`:

* more compact format,
* less traffic, 
* quicker loading,
* in Javascript arrays work [faster](https://jsperf.com/performance-of-array-vs-object/3) than objects, of course it's disputable, but it's true!  :)

Cons:
* you have to remember the position of the desired values,
* _magic numbers_ in code.






