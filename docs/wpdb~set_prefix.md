
# wpdb::set_prefix
___
Sets the table prefix for the WordPress tables.

### Description
___

```php
public set_prefix ( string $prefix, bool $set_table_names = TRUE ) : string|WP_Error
```

### Parameters
___
#### prefix
> **Required.** *(string)* Alphanumeric name for the new prefix.
#### set_table_names
> **Optional.** *(bool)* Whether the table names, e.g. wpdb::$posts, should be updated or not.  **Default: TRUE**

### Returns
___
*(string|WP_Error)* Old prefix or WP_Error on error

### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to wpdb](wpdb)