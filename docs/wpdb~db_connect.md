
# wpdb::db_connect
___
Connect to and select database.

### Description
___

```php
public db_connect ( bool $allow_bail = TRUE ) : bool
```

If $allow_bail is false, the lack of database connection will need to be handled manually.

### Parameters
___
#### allow_bail
> **Optional.** *(bool)* Allows the function to bail.  **Default: TRUE**

### Returns
___
*(bool)* True with a successful connection, false on failure.

### Changelog
___

|Version|Description|
|---|---|
|3.9.0|$allow_bail parameter added.|
|3.0.0|@since|



___

[Go back to wpdb](wpdb)