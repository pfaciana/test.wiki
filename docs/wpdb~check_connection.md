
# wpdb::check_connection
___
Checks that the connection to the database is still up. If not, try to reconnect.

### Description
___

```php
public check_connection ( bool $allow_bail = TRUE ) : bool|void
```

If this function is unable to reconnect, it will forcibly die, or if after the the {@see 'template_redirect'} hook has been fired, return false instead.

If $allow_bail is false, the lack of database connection will need to be handled manually.

### Parameters
___
#### allow_bail
> **Optional.** *(bool)* Allows the function to bail.  **Default: TRUE**

### Returns
___
*(bool|void)* True if the connection is up.

### Changelog
___

|Version|Description|
|---|---|
|3.9.0|@since|



___

[Go back to wpdb](wpdb)