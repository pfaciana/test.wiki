
# wp_list_sort
___
Sorts a list of objects, based on one or more orderby arguments.

### Description
___

```php
wp_list_sort ( array $list, string|array $orderby = [], string $order = 'ASC', bool $preserve_keys = FALSE ) : array
```

### Parameters
___
#### list
> **Required.** *(array)* An array of objects to sort.
#### orderby
> **Optional.** *(string|array)* Either the field name to order by or an array of multiple orderby fields as $orderby => $order.  **Default: []**
#### order
> **Optional.** *(string)* Either 'ASC' or 'DESC'. Only used if $orderby is a string.  **Default: 'ASC'**
#### preserve_keys
> **Optional.** *(bool)* Whether to preserve keys.  **Default: FALSE**

### Returns
___
*(array)* The sorted array.

### Changelog
___

|Version|Description|
|---|---|
|4.7.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)