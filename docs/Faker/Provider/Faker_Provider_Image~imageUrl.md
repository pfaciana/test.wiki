
# \Faker\Provider\Image::imageUrl
___
Generate the URL that will return a random image

### Description
___

```php
public imageUrl ( integer $width = 640, integer $height = 480, string|null $category = NULL, bool $randomize = TRUE, string|null $word = NULL, bool $gray = FALSE ) : string
```

Set randomize to false to remove the random GET parameter at the end of the url.

### Parameters
___
#### width
> **Optional.** *(integer)*  **Default: 640**
#### height
> **Optional.** *(integer)*  **Default: 480**
#### category
> **Required.** *(string|null)*
#### randomize
> **Optional.** *(bool)*  **Default: TRUE**
#### word
> **Required.** *(string|null)*
#### gray
> **Optional.** *(bool)*  **Default: FALSE**

### Returns
___
*(string)*

### Examples
___
#### Example #1
```php
'http://lorempixel.com/640/480/?12345'
```



___

[Go back to \Faker\Provider\Image](Faker_Provider_Image)