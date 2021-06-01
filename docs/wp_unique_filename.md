
# wp_unique_filename
___
Get a filename that is sanitized and unique for the given directory.

### Description
___

```php
wp_unique_filename ( string $dir, string $filename, callable $unique_filename_callback = NULL ) : string
```

If the filename is not unique, then a number will be added to the filename before the extension, and will continue adding numbers until the filename is unique.

The callback is passed three parameters, the first one is the directory, the second is the filename, and the third is the extension.

### Parameters
___
#### dir
> **Required.** *(string)* Directory.
#### filename
> **Required.** *(string)* File name.
#### unique_filename_callback
> **Required.** *(callable)* Callback.  **Default: NULL**

### Returns
___
*(string)* New filename, if given wasn't unique.

### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)