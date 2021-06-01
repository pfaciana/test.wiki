
# wc_get_image_size
___
Get an image size by name or defined dimensions.

### Description
___

```php
wc_get_image_size ( array|string $image_size ) : array
```

The returned variable is filtered by woocommerce_get_image_size_{image_size} filter to allow 3rd party customisation.

Sizes defined by the theme take priority over settings. Settings are hidden when a theme defines sizes.

### Parameters
___
#### image_size
> **Required.** *(array|string)* Name of the image size to get, or an array of dimensions.

### Returns
___
*(array)* Array of dimensions including width, height, and cropping mode. Cropping mode is 0 for no crop, and 1 for hard crop.


___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)