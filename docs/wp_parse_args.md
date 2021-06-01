
# wp_parse_args
___
Merge user defined arguments into defaults array.

### Description
___

```php
wp_parse_args ( string|array|object $args, array $defaults = '' ) : array
```

This function is used throughout WordPress to allow for both string or array to be merged into another array.

### Parameters
___
#### args
> **Required.** *(string|array|object)* Value to merge with $defaults.
#### defaults
> **Optional.** *(array)* Array that serves as the defaults.  **Default: []**

### Returns
___
*(array)* Merged user defined values with defaults.

### Changelog
___

|Version|Description|
|---|---|
|2.3.0|`$args` can now also be an object.|
|2.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)