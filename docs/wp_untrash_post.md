
# wp_untrash_post
___
Restores a post from the Trash.

### Description
___

```php
wp_untrash_post ( int $post_id = 0 ) : WP_Post|false|null
```

### Parameters
___
#### post_id
> **Optional.** *(int)* Post ID.  **Default: 'ID of the global `$post`'**

### Returns
___
*(WP_Post|false|null)* Post data on success, false or null on failure.

### Changelog
___

|Version|Description|
|---|---|
|5.6.0|An untrashed post is now returned to 'draft' status by default, except for attachments which are returned to their original 'inherit' status.|
|2.9.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)