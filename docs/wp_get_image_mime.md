
# wp_get_image_mime
___
Returns the real mime type of an image file.

### Description
___

```php
wp_get_image_mime ( string $file ) : string|false
```

This depends on exif_imagetype() or getimagesize() to determine real mime types.

### Parameters
___
#### file
> **Required.** *(string)* Full path to the file.

### Returns
___
*(string|false)* The actual mime type or false if the type cannot be determined.

### Changelog
___

|Version|Description|
|---|---|
|4.7.1|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)