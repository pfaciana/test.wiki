
# wp_trash_post
___
Move a post or page to the Trash

### Description
___

```php
wp_trash_post ( int $post_id = 0 ) : WP_Post|false|null
```

If Trash is disabled, the post or page is permanently deleted.

### Parameters
___
#### post_id
> **Optional.** *(int)* Post ID.  **Default: 'ID of the global $post if EMPTY_TRASH_DAYS equals true'**

### Returns
___
*(WP_Post|false|null)* Post data on success, false or null on failure.

### See Also
___
* [wp_delete_post](wp_delete_post)


### Changelog
___

|Version|Description|
|---|---|
|2.9.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)