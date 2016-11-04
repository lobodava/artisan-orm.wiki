In Artisan ORM
* Row is ```Object[]```
* Rows is ```List<object[]>```

Thus the `CreateObjectRow` method of Mapper returns array of values:

```C#
public static Object[] CreateObjectRow(SqlDataReader dr)
{
    var i = 0;
    return new Object[]
    {
        /* 0 - Id    = */  dr.GetInt32(i++)  ,
        /* 1 - Login = */  dr.GetString(i++) ,
        /* 2 - Name  = */  dr.GetString(i++) ,
        /* 3 - Email = */  dr.GetString(i++)
    };
}
```

[Newtonsoft Json.NET](http://www.newtonsoft.com/json) library correctly serializes Row as:
```
[ 1, 'smith', 'James Smith', 'jsmith@mail.com']
```
and Rows as:
 ```
[
    [ 1, "smith" , "James Smith"  , "james.smith@mail.com"  ],
    [ 2, "marsha", "Marsha Tailor", "marsha.tailor@mail.com"],
    [ 3, "ben"   , "Ben Potter"   , "ben.potter@mail.com"   ]
]
```

`Rows` format is almost twice more compact than full serialization of `List<User>` where names of properties has to be repeated for each object:
```
[
    {"Id":1 , "Login":"smith"  , "Name":"James Smith"   ,"Email":"james.smith@mail.com"   },
    {"Id":2 , "Login":"marsha" , "Name":"Marsha Tailor" ,"Email":"marsha.tailor@mail.com" },
    {"Id":3 , "Login":"ben"    , "Name":"Ben Potter"    ,"Email":"ben.potter@mail.com"    },
]
```

Especially the `Rows` format is good for big tabular data.

Pros of Rows:

* more comact format
* less traffic 
* quicker loading
* in Javascript arrays work [faster](https://jsperf.com/performance-of-array-vs-object/3) than objects, of course it's disputable, but it's true :)

Cons:
* you have to remember the position of the desired values
* _magic numbers_ in code






