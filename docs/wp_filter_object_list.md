
# wp_filter_object_list
___
Filters a list of objects, based on a set of key => value arguments.

### Description
___

```php
wp_filter_object_list ( array $list, array $args = [], string $operator = 'and', bool|string $field = FALSE ) : array
```

### Parameters
___
#### list
> **Required.** *(array)* An array of objects to filter
#### args
> **Optional.** *(array)* An array of key => value arguments to match against each object.  **Default: []**
#### operator
> **Optional.** *(string)* The logical operation to perform. 'or' means only one element from the array needs to match; 'and' means all elements must match; 'not' means no elements may match.  **Default: 'and'**
#### field
> **Optional.** *(bool|string)* A field from the object to place instead of the entire object.  **Default: FALSE**

### Returns
___
*(array)* A list of objects or object fields.

### Changelog
___

|Version|Description|
|---|---|
|4.7.0|Uses `WP_List_Util` class.|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)