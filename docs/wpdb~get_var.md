
# wpdb::get_var
___
Retrieve one variable from the database.

### Description
___

```php
public get_var ( string|null $query = NULL, int $x = 0, int $y = 0 ) : string|null
```

Executes a SQL query and returns the value from the SQL result. If the SQL result contains more than one column and/or more than one row, this function returns the value in the column and row specified. If $query is null, this function returns the value in the specified column and row from the previous SQL result.

### Parameters
___
#### query
> **Optional.** *(string|null)* SQL query.  **Default: 'null, use the result from the previous query'**
#### x
> **Optional.** *(int)* Column of value to return. Indexed from 0.  **Default: 0**
#### y
> **Optional.** *(int)* Row of value to return. Indexed from 0.  **Default: 0**

### Returns
___
*(string|null)* Database query result (as string), or null on failure

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to wpdb](wpdb)