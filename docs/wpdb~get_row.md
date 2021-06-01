
# wpdb::get_row
___
Retrieve one row from the database.

### Description
___

```php
public wpdb,get_row ( $query = NULL, constant $output = 'OBJECT', $y = 0, string|null $undefined = NULL, string $undefined = NULL, int $undefined = NULL ) : array|object|null|void
```

Executes a SQL query and returns the row from the SQL result.

### Parameters
___
#### query
> **Required.**
#### output
> **Optional.** *(constant)*  **Default: 'OBJECT'**
#### y
> **Optional.**   **Default: 0**
#### undefined
> **Required.** *(string|null)* SQL query.
#### undefined
> **Optional.** *(string)* The required return type. One of OBJECT, ARRAY_A, or ARRAY_N, which correspond to an stdClass object, an associative array, or a numeric array, respectively.  **Default: 'OBJECT'**
#### undefined
> **Optional.** *(int)* Row to return. Indexed from 0.

### Returns
___
*(array|object|null|void)* Database query result in format specified by $output or null on failure

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|
