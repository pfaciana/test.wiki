
# wpdb::select
___
Selects a database using the current database connection.

### Description
___

```php
public wpdb,select ( $db, $dbh = NULL, string $undefined = NULL, resource|null $undefined = NULL )
```

The database name will be changed based on the current database connection. On failure, the execution will bail and display an DB error.

### Parameters
___
#### db
> **Required.**
#### dbh
> **Required.**
#### undefined
> **Required.** *(string)* MySQL database name
#### undefined
> **Required.** *(resource|null)* Optional link identifier.

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|
