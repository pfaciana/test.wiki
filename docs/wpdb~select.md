
# wpdb::select
___
Selects a database using the current database connection.

### Description
___

```php
public select ( string $db, resource|null $dbh = NULL )
```

The database name will be changed based on the current database connection. On failure, the execution will bail and display an DB error.

### Parameters
___
#### db
> **Required.** *(string)* MySQL database name
#### dbh
> **Required.** *(resource|null)* Optional link identifier.

### Changelog
___

|Version|Description|
|---|---|
|0.71|@since|



___

[Go back to wpdb](wpdb)