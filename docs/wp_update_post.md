
# wp_update_post
___
Update a post with new post data.

### Description
___

```php
wp_update_post ( array|object $postarr = [], bool $wp_error = FALSE, bool $fire_after_hooks = TRUE ) : int|WP_Error
```

The date does not have to be set for drafts. You can set the date and it will not be overridden.

### Parameters
___
#### postarr
> **Optional.** *(array|object)* Post data. Arrays are expected to be escaped, objects are not. See wp_insert_post() for accepted arguments.  **Default: []**
#### wp_error
> **Optional.** *(bool)* Whether to return a WP_Error on failure.  **Default: FALSE**
#### fire_after_hooks
> **Optional.** *(bool)* Whether to fire the after insert hooks.  **Default: TRUE**

### Returns
___
*(int|WP_Error)* The post ID on success. The value 0 or WP_Error on failure.

### Changelog
___

|Version|Description|
|---|---|
|5.6.0|Added the `$fire_after_hooks` parameter.|
|3.5.0|Added the `$wp_error` parameter to allow a WP_Error to be returned on failure.|
|1.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)