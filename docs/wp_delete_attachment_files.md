
# wp_delete_attachment_files
___
Deletes all files that belong to the given attachment.

### Description
___

```php
wp_delete_attachment_files ( int $post_id, array $meta, array $backup_sizes, string $file ) : bool
```

### Parameters
___
#### post_id
> **Required.** *(int)* Attachment ID.
#### meta
> **Required.** *(array)* The attachment's meta data.
#### backup_sizes
> **Required.** *(array)* The meta data for the attachment's backup images.
#### file
> **Required.** *(string)* Absolute path to the attachment's file.

### Returns
___
*(bool)* True on success, false on failure.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|4.9.7|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)