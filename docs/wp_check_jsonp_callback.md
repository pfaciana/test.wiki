
# wp_check_jsonp_callback
___
Checks that a JSONP callback is a valid JavaScript callback.

### Description
___

```php
wp_check_jsonp_callback ( string $callback ) : bool
```

Only allows alphanumeric characters and the dot character in callback function names. This helps to mitigate XSS attacks caused by directly outputting user input.

### Parameters
___
#### callback
> **Required.** *(string)* Supplied JSONP callback function.

### Returns
___
*(bool)* True if valid callback, otherwise false.

### Changelog
___

|Version|Description|
|---|---|
|4.6.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)