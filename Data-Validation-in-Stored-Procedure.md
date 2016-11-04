There are at least two cases when we can expect errors while saving data to database:
* Data concurrency (in case of RowVersion use)
* Braking table constaints or other rules applicable to the set of records.

If all the data don't sit in cache, we can not check the above cases not on a web client, not in a business layer, but only in database.

For example, the rule is that a user login has to be unique in the table. So when we execute the `dbo.SaveUser` procedure, we should expect successful and unsucsessful data saving. Unsucsessful path can also be divided on unexpeted behavior, like deadlocks, and expected, like a login non-uniqueness or data concurrency.

Unexpeted behavior of SqlCommand execution usually ends with SqlException and should be catched somewhere on the application level.

But for the expected unsucsessful data saving Artisan.ORM provides exceptions:
* DataConcurrencyException
* DataWarningException

This exceptions can be thrown from a repository methods.


