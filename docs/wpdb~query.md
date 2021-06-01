
# wpdb::query
___
Perform a MySQL database query, using current database connection.

### Description
___

```php
public wpdb,query ( $query, string $undefined ) : int|bool
```

More information can be found on the codex page.

### Parameters
___
#### query
> **Required.**
#### undefined
> **Required.** *(string)* Database query

### Returns
___
*(int|bool)* Boolean true for CREATE, ALTER, TRUNCATE and DROP queries. Number of rows affected/selected for all other queries. Boolean false on error.

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|
