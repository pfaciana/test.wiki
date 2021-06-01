
# get_post_types
___
Get a list of all registered post type objects.

### Description
___

```php
get_post_types ( array|string $args = [], string $output = 'names', string $operator = 'and' ) : string[]|WP_Post_Type[]
```

### Parameters
___
#### args
> **Optional.** *(array|string)* An array of key => value arguments to match against the post type objects.  **Default: []**
#### output
> **Optional.** *(string)* The type of output to return. Accepts post type 'names' or 'objects'.  **Default: 'names'**
#### operator
> **Optional.** *(string)* The logical operation to perform. 'or' means only one element from the array needs to match; 'and' means all elements must match; 'not' means no elements may match.  **Default: 'and'**

### Returns
___
*(string[]|WP_Post_Type[])* An array of post type names or objects.

### Globals
___
#### $wp_post_types
> *(array)* List of post types.


### See Also
___
* [register_post_type](register_post_type) - for accepted arguments.


### Changelog
___

|Version|Description|
|---|---|
|2.9.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)