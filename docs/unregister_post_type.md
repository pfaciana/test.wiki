
# unregister_post_type
___
Unregisters a post type.

### Description
___

```php
unregister_post_type ( string $post_type ) : bool|WP_Error
```

Can not be used to unregister built-in post types.

### Parameters
___
#### post_type
> **Required.** *(string)* Post type to unregister.

### Returns
___
*(bool|WP_Error)* True on success, WP_Error on failure or if the post type doesn't exist.

### Globals
___
#### $wp_post_types
> *(array)* List of post types.


### Changelog
___

|Version|Description|
|---|---|
|4.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)