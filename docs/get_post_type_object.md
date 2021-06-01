
# get_post_type_object
___
Retrieves a post type object by name.

### Description
___

```php
get_post_type_object ( string $post_type ) : WP_Post_Type|null
```

### Parameters
___
#### post_type
> **Required.** *(string)* The name of a registered post type.

### Returns
___
*(WP_Post_Type|null)* WP_Post_Type object if it exists, null otherwise.

### Globals
___
#### $wp_post_types
> *(array)* List of post types.


### See Also
___
* [register_post_type](register_post_type)


### Changelog
___

|Version|Description|
|---|---|
|4.6.0|Object returned is now an instance of `WP_Post_Type`.|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)