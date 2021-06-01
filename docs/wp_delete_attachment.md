
# wp_delete_attachment
___
Trash or delete an attachment.

### Description
___

```php
wp_delete_attachment ( int $post_id, bool $force_delete = FALSE ) : WP_Post|false|null
```

When an attachment is permanently deleted, the file will also be removed. Deletion removes all post meta fields, taxonomy, comments, etc. associated with the attachment (except the main post).

The attachment is moved to the Trash instead of permanently deleted unless Trash for media is disabled, item is already in the Trash, or $force_delete is true.

### Parameters
___
#### post_id
> **Required.** *(int)* Attachment ID.
#### force_delete
> **Optional.** *(bool)* Whether to bypass Trash and force deletion.  **Default: FALSE**

### Returns
___
*(WP_Post|false|null)* Post data on success, false or null on failure.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|2.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)