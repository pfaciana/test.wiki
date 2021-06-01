
# wpdb::get_row
___
Retrieve one row from the database.

### Description
___

```php
public get_row ( string|null $query = NULL, string $output = 'OBJECT', int $y = 0 ) : array|object|null|void
```

Executes a SQL query and returns the row from the SQL result.

### Parameters
___
#### query
> **Required.** *(string|null)* SQL query.
#### output
> **Optional.** *(string)* The required return type. One of OBJECT, ARRAY_A, or ARRAY_N, which correspond to an stdClass object, an associative array, or a numeric array, respectively.  **Default: 'OBJECT'**
#### y
> **Optional.** *(int)* Row to return. Indexed from 0.  **Default: 0**

### Returns
___
*(array|object|null|void)* Database query result in format specified by $output or null on failure

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to wpdb](wpdb)