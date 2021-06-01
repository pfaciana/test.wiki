
# wp_list_pluck
___
Pluck a certain field out of each object in a list.

### Description
___

```php
wp_list_pluck ( array $list, int|string $field, int|string $index_key = NULL ) : array
```

This has the same functionality and prototype of array_column() (PHP 5.5) but also supports objects.

### Parameters
___
#### list
> **Required.** *(array)* List of objects or arrays
#### field
> **Required.** *(int|string)* Field from the object to place instead of the entire object
#### index_key
> **Optional.** *(int|string)* Field from the object to use as keys for the new array.  **Default: NULL**

### Returns
___
*(array)* Array of found values. If `$index_key` is set, an array of found values with keys corresponding to `$index_key`. If `$index_key` is null, array keys from the original `$list` will be preserved in the results.

### Changelog
___

|Version|Description|
|---|---|
|4.7.0|Uses `WP_List_Util` class.|
|4.0.0|$index_key parameter added.|
|3.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)