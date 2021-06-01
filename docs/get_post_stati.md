
# get_post_stati
___
Get a list of post statuses.

### Description
___

```php
get_post_stati ( array|string $args = [], string $output = 'names', string $operator = 'and' ) : array
```

### Parameters
___
#### args
> **Optional.** *(array|string)* Array or string of post status arguments to compare against properties of the global `$wp_post_statuses objects`.  **Default: []**
#### output
> **Optional.** *(string)* The type of output to return, either 'names' or 'objects'.  **Default: 'names'**
#### operator
> **Optional.** *(string)* The logical operation to perform. 'or' means only one element from the array needs to match; 'and' means all elements must match.  **Default: 'and'**

### Returns
___
*(array)* A list of post status names or objects.

### Globals
___
#### $wp_post_statuses
> *(array)* List of post statuses.


### See Also
___
* [register_post_status](register_post_status)


### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)