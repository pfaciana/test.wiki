
# wpdb::has_cap
___
Determine if a database supports a particular feature.

### Description
___

```php
public wpdb,has_cap ( $db_cap, string $undefined ) : int|false
```

### Parameters
___
#### db_cap
> **Required.**
#### undefined
> **Required.** *(string)* The feature to check for. Accepts 'collation', 'group_concat', 'subqueries', 'set_charset', 'utf8mb4', or 'utf8mb4_520'.

### Returns
___
*(int|false)* Whether the database feature is supported, false otherwise.

### See Also
___
* wpdb::db_version


### Changelog
___

|Version|Description|
|---|---|
|4.6.0|Added support for the 'utf8mb4_520' feature.|
|4.1.0|Added support for the 'utf8mb4' feature.|
|2.7.0|@since|
