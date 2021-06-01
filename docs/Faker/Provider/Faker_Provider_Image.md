
# \Faker\Provider\Image
___
Depends on image generation from http://lorempixel.com


## Synopsis
___

```php
namespace Faker\Provider;

class Image extends Base {

  /* No Public Constants */

  /* No Public Properties */

  /* Public Methods */
  public image ( $dir = NULL, $width = 640, $height = 480, $category = NULL, $fullPath = TRUE, $randomize = TRUE, $word = NULL, $gray = FALSE ) { }
  public imageUrl ( integer $width = 640, integer $height = 480, string|null $category = NULL, bool $randomize = TRUE, string|null $word = NULL, bool $gray = FALSE ) : string { }

}  
```



## Table of Contents
___
### Methods
___
* [image](Faker_Provider_Image~image) - Download a remote random image to disk and return its location
* [imageUrl](Faker_Provider_Image~imageUrl) - Generate the URL that will return a random image



___

[Go back to Table of Contents](Home)