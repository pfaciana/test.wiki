
# get_post_status
___
Retrieve the post status based on the post ID.

### Description
___

```php
get_post_status ( int|WP_Post $post = NULL ) : string|false
```

If the post ID is of an attachment, then the parent post status will be given instead.

### Parameters
___
#### post
> **Optional.** *(int|WP_Post)* Post ID or post object.  **Default: 'global $post'**

### Returns
___
*(string|false)* Post status on success, false on failure.

### Changelog
___

|Version|Description|
|---|---|
|2.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)