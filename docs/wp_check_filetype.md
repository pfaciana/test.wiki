
# wp_check_filetype
___
Retrieve the file type from the file name.

### Description
___

```php
wp_check_filetype ( string $filename, array $mimes = NULL ) : array
```

You can optionally define the mime array, if needed.

### Parameters
___
#### filename
> **Required.** *(string)* File name or path.
#### mimes
> **Optional.** *(array)* Key is the file extension with value as the mime type.  **Default: NULL**

### Returns
___
*(array)* Values with extension first and mime type.

### Changelog
___

|Version|Description|
|---|---|
|2.0.4|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)