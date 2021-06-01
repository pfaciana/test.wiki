
# wp_get_post_terms
___
Retrieves the terms for a post.

### Description
___

```php
wp_get_post_terms ( int $post_id = 0, string|array $taxonomy = 'post_tag', array $args = [] ) : array|WP_Error
```

### Parameters
___
#### post_id
> **Optional.** *(int)* The Post ID. Does not default to the ID of the global $post.  **Default: 0**
#### taxonomy
> **Optional.** *(string|array)* The taxonomy slug or array of slugs for which to retrieve terms.  **Default: 'post_tag'**
#### args
> **Optional.** *(array)* Term query parameters. See WP_Term_Query::__construct() for supported arguments.  **Default: ['fields' => 'all',]**
> 
> |Name|Type|Description|
> |---|---|---|
> |**fields**|*(string)*|Term fields to retrieve. **Default: 'all'**|

### Returns
___
*(array|WP_Error)* Array of WP_Term objects on success or empty array if no terms were found. WP_Error object if `$taxonomy` doesn't exist.

### Changelog
___

|Version|Description|
|---|---|
|2.8.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)