
# wpdb::bail
___
Wraps errors in a nice header and footer and dies.

### Description
___

```php
public bail ( string $message, string $error_code = '500' ) : false|void
```

Will not die if wpdb::$show_errors is false.

### Parameters
___
#### message
> **Required.** *(string)* The Error message
#### error_code
> **Optional.** *(string)* A Computer readable string to identify the error.  **Default: '500'**

### Returns
___
*(false|void)*

### Changelog
___

|Version|Description|
|---|---|
|1.5.0|@since|



___

[Go back to wpdb](wpdb)