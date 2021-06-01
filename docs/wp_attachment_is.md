
# wp_attachment_is
___
Verifies an attachment is of a given type.

### Description
___

```php
wp_attachment_is ( string $type, int|WP_Post $post = NULL ) : bool
```

### Parameters
___
#### type
> **Required.** *(string)* Attachment type. Accepts 'image', 'audio', or 'video'.
#### post
> **Optional.** *(int|WP_Post)* Attachment ID or object.  **Default: 'global $post'**

### Returns
___
*(bool)* True if one of the accepted types, false otherwise.

### Changelog
___

|Version|Description|
|---|---|
|4.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)