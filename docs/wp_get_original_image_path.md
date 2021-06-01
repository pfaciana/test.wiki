
# wp_get_original_image_path
___
Retrieves the path to an uploaded image file.

### Description
___

```php
wp_get_original_image_path ( int $attachment_id, bool $unfiltered = FALSE ) : string|false
```

Similar to `get_attached_file()` however some images may have been processed after uploading to make them suitable for web use. In this case the attached "full" size file is usually replaced with a scaled down version of the original image. This function always returns the path to the originally uploaded image file.

### Parameters
___
#### attachment_id
> **Required.** *(int)* Attachment ID.
#### unfiltered
> **Optional.** *(bool)* Passed through to `get_attached_file()`.  **Default: FALSE**

### Returns
___
*(string|false)* Path to the original image file or false if the attachment is not an image.

### Changelog
___

|Version|Description|
|---|---|
|5.4.0|Added the `$unfiltered` parameter.|
|5.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)