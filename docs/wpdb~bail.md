
# wpdb::bail
___
Wraps errors in a nice header and footer and dies.

### Description
___

```php
public wpdb,bail ( $message, $error_code = '500', string $undefined = NULL, string $undefined = NULL ) : false|void
```

Will not die if wpdb::$show_errors is false.

### Parameters
___
#### message
> **Required.**
#### error_code
> **Optional.**   **Default: '500'**
#### undefined
> **Required.** *(string)* The Error message
#### undefined
> **Optional.** *(string)* A Computer readable string to identify the error.  **Default: ''**

### Returns
___
*(false|void)*

### Changelog
___

|Version|Description|
|---|---|
|1.5.0|@since|
