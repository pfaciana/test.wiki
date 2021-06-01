
# wp_list_filter
___
Filters a list of objects, based on a set of key => value arguments.

### Description
___

```php
wp_list_filter ( array $list, array $args = [], string $operator = 'AND' ) : array
```

### Parameters
___
#### list
> **Required.** *(array)* An array of objects to filter.
#### args
> **Optional.** *(array)* An array of key => value arguments to match against each object.  **Default: []**
#### operator
> **Optional.** *(string)* The logical operation to perform. 'AND' means all elements from the array must match. 'OR' means only one element needs to match. 'NOT' means no elements may match.  **Default: 'AND'**

### Returns
___
*(array)* Array of found values.

### Changelog
___

|Version|Description|
|---|---|
|4.7.0|Uses `WP_List_Util` class.|
|3.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)