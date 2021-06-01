
# wp_delete_post
___
Trash or delete a post or page.

### Description
___

```php
wp_delete_post ( int $postid = 0, bool $force_delete = FALSE ) : WP_Post|false|null
```

When the post and page is permanently deleted, everything that is tied to it is deleted also. This includes comments, post meta fields, and terms associated with the post.

The post or page is moved to Trash instead of permanently deleted unless Trash is disabled, item is already in the Trash, or $force_delete is true.

### Parameters
___
#### postid
> **Optional.** *(int)* Post ID.  **Default: 0**
#### force_delete
> **Optional.** *(bool)* Whether to bypass Trash and force deletion.  **Default: FALSE**

### Returns
___
*(WP_Post|false|null)* Post data on success, false or null on failure.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### See Also
___
* [wp_delete_attachment](wp_delete_attachment)
* [wp_trash_post](wp_trash_post)


### Changelog
___

|Version|Description|
|---|---|
|1.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)