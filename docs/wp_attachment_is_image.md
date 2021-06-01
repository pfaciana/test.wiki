
# wp_attachment_is_image
___
Determines whether an attachment is an image.

### Description
___

```php
wp_attachment_is_image ( int|WP_Post $post = NULL ) : bool
```

For more information on this and similar theme functions, check out the {@link https://developer.wordpress.org/themes/basics/conditional-tags Conditional Tags} article in the Theme Developer Handbook.

### Parameters
___
#### post
> **Optional.** *(int|WP_Post)* Attachment ID or object.  **Default: 'global $post'**

### Returns
___
*(bool)* Whether the attachment is an image.

### Changelog
___

|Version|Description|
|---|---|
|4.2.0|Modified into wrapper for wp_attachment_is() and allowed WP_Post object to be passed.|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)