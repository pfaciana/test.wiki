
# wp_get_post_categories
___
Retrieve the list of categories for a post.

### Description
___

```php
wp_get_post_categories ( int $post_id = 0, array $args = [] ) : array|WP_Error
```

Compatibility layer for themes and plugins. Also an easy layer of abstraction away from the complexity of the taxonomy layer.

### Parameters
___
#### post_id
> **Optional.** *(int)* The Post ID. Does not default to the ID of the global $post.  **Default: 0**
#### args
> **Optional.** *(array)* Category query parameters.  **Default: 'empty array. See WP_Term_Query::__construct() for supported arguments'**

### Returns
___
*(array|WP_Error)* List of categories. If the `$fields` argument passed via `$args` is 'all' or 'all_with_object_id', an array of WP_Term objects will be returned. If `$fields` is 'ids', an array of category IDs. If `$fields` is 'names', an array of category names. WP_Error object if 'category' taxonomy doesn't exist.

### See Also
___
* wp_get_object_terms


### Changelog
___

|Version|Description|
|---|---|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)