
# wpdb::set_prefix
___
Sets the table prefix for the WordPress tables.

### Description
___

```php
public wpdb,set_prefix ( $prefix, $set_table_names = TRUE, string $undefined = NULL, bool $undefined = NULL ) : string|WP_Error
```

### Parameters
___
#### prefix
> **Required.**
#### set_table_names
> **Optional.**   **Default: TRUE**
#### undefined
> **Required.** *(string)* Alphanumeric name for the new prefix.
#### undefined
> **Optional.** *(bool)* Whether the table names, e.g. wpdb::$posts, should be updated or not.

### Returns
___
*(string|WP_Error)* Old prefix or WP_Error on error

### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|
