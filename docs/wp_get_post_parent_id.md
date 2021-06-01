
# wp_get_post_parent_id
___
Returns the ID of the post's parent.

### Description
___

```php
wp_get_post_parent_id ( int|WP_Post $post ) : int|false
```

### Parameters
___
#### post
> **Required.** *(int|WP_Post)* Post ID or post object.  **Default: 'global $post'**

### Returns
___
*(int|false)* Post parent ID (which can be 0 if there is no parent), or false if the post does not exist.

### Changelog
___

|Version|Description|
|---|---|
|3.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)