
# wp_get_post_tags
___
Retrieve the tags for a post.

### Description
___

```php
wp_get_post_tags ( int $post_id = 0, array $args = [] ) : array|WP_Error
```

There is only one default for this function, called 'fields' and by default is set to 'all'. There are other defaults that can be overridden in wp_get_object_terms().

### Parameters
___
#### post_id
> **Optional.** *(int)* The Post ID. Does not default to the ID of the global $post.  **Default: 0**
#### args
> **Optional.** *(array)* Tag query parameters.  **Default: 'empty array. See WP_Term_Query::__construct() for supported arguments'**

### Returns
___
*(array|WP_Error)* Array of WP_Term objects on success or empty array if no tags were found. WP_Error object if 'post_tag' taxonomy doesn't exist.

### Changelog
___

|Version|Description|
|---|---|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)