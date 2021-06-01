
# wp_untrash_post_set_previous_status
___
Filter callback which sets the status of an untrashed post to its previous status.

### Description
___

```php
wp_untrash_post_set_previous_status ( string $new_status, int $post_id, string $previous_status ) : string
```

This can be used as a callback on the `wp_untrash_post_status` filter.

### Parameters
___
#### new_status
> **Required.** *(string)* The new status of the post being restored.
#### post_id
> **Required.** *(int)* The ID of the post being restored.
#### previous_status
> **Required.** *(string)* The status of the post at the point where it was trashed.

### Returns
___
*(string)* The new status of the post.

### Changelog
___

|Version|Description|
|---|---|
|5.6.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)