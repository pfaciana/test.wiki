
# wp_add_post_tags
___
Add tags to a post.

### Description
___

```php
wp_add_post_tags ( int $post_id = 0, string|array $tags = '' ) : array|false|WP_Error
```

### Parameters
___
#### post_id
> **Optional.** *(int)* The Post ID. Does not default to the ID of the global $post.  **Default: 0**
#### tags
> **Optional.** *(string|array)* An array of tags to set for the post, or a string of tags separated by commas.  **Default: []**

### Returns
___
*(array|false|WP_Error)* Array of affected term IDs. WP_Error or false on failure.

### See Also
___
* [wp_set_post_tags](wp_set_post_tags)


### Changelog
___

|Version|Description|
|---|---|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)