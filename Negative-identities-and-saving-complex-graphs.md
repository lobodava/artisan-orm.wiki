Let us say we have three class:
* GrandRecord 
* Record      
* ChildRecord

Each GrandRecord has a collection of Records and each Record has a collection of ChildRecord 

Each class has two properties Id and Name. 

Id value is generated and assigned by Database. While an object not saved Id has value = 0.

Imagine that somewhere on a client UI we've got the following object graph:

```
                      Id, Name
GrandRecord           0,  (A)
    Record            |-- 0, (A)A
        ChildRecord       | 0, (A)Aa
        ChildRecord       | 0, (A)Ab
    Record            |-- 0, (A)B
        ChildRecord       | 0, (A)Ba
        ChildRecord       | 0, (A)Bb
```
