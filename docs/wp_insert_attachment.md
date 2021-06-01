
# wp_insert_attachment
___
Insert an attachment.

### Description
___

```php
wp_insert_attachment ( string|array $args, string $file = FALSE, int $parent = 0, bool $wp_error = FALSE, bool $fire_after_hooks = TRUE ) : int|WP_Error
```

If you set the 'ID' in the $args parameter, it will mean that you are updating and attempt to update the attachment. You can also set the attachment name or title by setting the key 'post_name' or 'post_title'.

You can set the dates for the attachment manually by setting the 'post_date' and 'post_date_gmt' keys' values.

By default, the comments will use the default settings for whether the comments are allowed. You can close them manually or keep them open by setting the value for the 'comment_status' key.

### Parameters
___
#### args
> **Required.** *(string|array)* Arguments for inserting an attachment.
#### file
> **Optional.** *(string)* Filename.  **Default: FALSE**
#### parent
> **Optional.** *(int)* Parent post ID.  **Default: 0**
#### wp_error
> **Optional.** *(bool)* Whether to return a WP_Error on failure.  **Default: FALSE**
#### fire_after_hooks
> **Optional.** *(bool)* Whether to fire the after insert hooks.  **Default: TRUE**

### Returns
___
*(int|WP_Error)* The attachment ID on success. The value 0 or WP_Error on failure.

### See Also
___
* [wp_insert_post](wp_insert_post)


### Changelog
___

|Version|Description|
|---|---|
|5.6.0|Added the `$fire_after_hooks` parameter.|
|4.7.0|Added the `$wp_error` parameter to allow a WP_Error to be returned on failure.|
|2.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)