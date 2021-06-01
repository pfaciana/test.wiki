
# get_post_mime_type
___
Retrieve the mime type of an attachment based on the ID.

### Description
___

```php
get_post_mime_type ( int|WP_Post $post = NULL ) : string|false
```

This function can be used with any post type, but it makes more sense with attachments.

### Parameters
___
#### post
> **Optional.** *(int|WP_Post)* Post ID or post object.  **Default: 'global $post'**

### Returns
___
*(string|false)* The mime type on success, false on failure.

### Changelog
___

|Version|Description|
|---|---|
|2.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)