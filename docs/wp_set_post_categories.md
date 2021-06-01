
# wp_set_post_categories
___
Set categories for a post.

### Description
___

```php
wp_set_post_categories ( int $post_ID = 0, array|int $post_categories = [], bool $append = FALSE ) : array|false|WP_Error
```

If no categories are provided

### Parameters
___
#### post_ID
> **Optional.** *(int)* The Post ID. Does not default to the ID of the global $post.  **Default: 0**
#### post_categories
> **Optional.** *(array|int)* List of category IDs, or the ID of a single category.  **Default: []**
#### append
> **Optional.** *(bool)* If true, don't delete existing categories, just add on. If false, replace the categories with the new categories.  **Default: FALSE**

### Returns
___
*(array|false|WP_Error)* Array of term taxonomy IDs of affected categories. WP_Error or false on failure.

### Changelog
___

|Version|Description|
|---|---|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)