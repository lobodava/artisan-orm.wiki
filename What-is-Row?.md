In Artisan ORM 
* Row is ```Object[]```
* Rows is ```List<object[]>```

So the CreateObjectRow method of Mapper returns array of values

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

Newtonsoft Json.NET library correctly serializes Row as
```
[ 1, 'smith', 'James Smith', 'jsmith@mail.com']
```
and Rows as 
 ```
[
  [ 1, 'smith' , 'James Smith'  , 'james.smith@mail.com'  ],
  [ 2, 'marsha', 'Marsha Tailor', 'marsha.tailor@mail.com'],
  [ 3, 'ben'   , 'Ben Potter'   , 'ben.potter@mail.com'   ]
]
```

This format is twice more compact than serialization of ```List<User>``` and for tabular data is more preferable.






