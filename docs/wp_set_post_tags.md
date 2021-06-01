
# wp_set_post_tags
___
Set the tags for a post.

### Description
___

```php
wp_set_post_tags ( int $post_id = 0, string|array $tags = '', bool $append = FALSE ) : array|false|WP_Error
```

### Parameters
___
#### post_id
> **Optional.** *(int)* The Post ID. Does not default to the ID of the global $post.  **Default: 0**
#### tags
> **Optional.** *(string|array)* An array of tags to set for the post, or a string of tags separated by commas.  **Default: []**
#### append
> **Optional.** *(bool)* If true, don't delete existing tags, just add on. If false, replace the tags with the new tags.  **Default: FALSE**

### Returns
___
*(array|false|WP_Error)* Array of term taxonomy IDs of affected terms. WP_Error or false on failure.

### See Also
___
* wp_set_object_terms


### Changelog
___

|Version|Description|
|---|---|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)