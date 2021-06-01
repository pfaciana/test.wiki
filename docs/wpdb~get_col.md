
# wpdb::get_col
___
Retrieve one column from the database.

### Description
___

```php
public wpdb,get_col ( $query = NULL, $x = 0, string|null $undefined = NULL, int $undefined = NULL ) : array
```

Executes a SQL query and returns the column from the SQL result. If the SQL result contains more than one column, this function returns the column specified. If $query is null, this function returns the specified column from the previous SQL result.

### Parameters
___
#### query
> **Required.**
#### x
> **Optional.**   **Default: 0**
#### undefined
> **Optional.** *(string|null)* SQL query.  **Default: 'previous query'**
#### undefined
> **Optional.** *(int)* Column to return. Indexed from 0.

### Returns
___
*(array)* Database query result. Array indexed from 0 by SQL result row number.

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|
