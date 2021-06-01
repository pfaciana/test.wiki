
# wpdb::get_col
___
Retrieve one column from the database.

### Description
___

```php
public get_col ( string|null $query = NULL, int $x = 0 ) : array
```

Executes a SQL query and returns the column from the SQL result. If the SQL result contains more than one column, this function returns the column specified. If $query is null, this function returns the specified column from the previous SQL result.

### Parameters
___
#### query
> **Optional.** *(string|null)* SQL query.  **Default: 'previous query'**
#### x
> **Optional.** *(int)* Column to return. Indexed from 0.  **Default: 0**

### Returns
___
*(array)* Database query result. Array indexed from 0 by SQL result row number.

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to wpdb](wpdb)