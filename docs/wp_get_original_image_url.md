
# wp_get_original_image_url
___
Retrieve the URL to an original attachment image.

### Description
___

```php
wp_get_original_image_url ( int $attachment_id ) : string|false
```

Similar to `wp_get_attachment_url()` however some images may have been processed after uploading. In this case this function returns the URL to the originally uploaded image file.

### Parameters
___
#### attachment_id
> **Required.** *(int)* Attachment post ID.

### Returns
___
*(string|false)* Attachment image URL, false on error or if the attachment is not an image.

### Changelog
___

|Version|Description|
|---|---|
|5.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)