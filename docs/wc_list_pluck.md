
# wc_list_pluck
___
Based on wp_list_pluck, this calls a method instead of returning a property.

### Description
___

```php
wc_list_pluck ( array $list, int|string $callback_or_field, int|string $index_key = NULL ) : array
```

### Parameters
___
#### list
> **Required.** *(array)* List of objects or arrays.
#### callback_or_field
> **Required.** *(int|string)* Callback method from the object to place instead of the entire object.
#### index_key
> **Optional.** *(int|string)* Field from the object to use as keys for the new array.  **Default: NULL**

### Returns
___
*(array)* Array of values.

### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)