
# wp_upload_bits
___
Create a file in the upload folder with given content.

### Description
___

```php
wp_upload_bits ( string $name, null|string $deprecated, mixed $bits, string $time = NULL ) : array
```

If there is an error, then the key 'error' will exist with the error message. If success, then the key 'file' will have the unique file path, the 'url' key will have the link to the new file. and the 'error' key will be set to false.

This function will not move an uploaded file to the upload folder. It will create a new file with the content in $bits parameter. If you move the upload file, read the content of the uploaded file, and then you can give the filename and content to this function, which will add it to the upload folder.

The permissions will be set on the new file automatically by this function.

### Parameters
___
#### name
> **Required.** *(string)* Filename.
#### deprecated
> **Required.** *(null|string)* Never used. Set to null.
#### bits
> **Required.** *(mixed)* File content
#### time
> **Optional.** *(string)* Time formatted in 'yyyy/mm'.  **Default: NULL**

### Returns
___
*(array)*

### Changelog
___

|Version|Description|
|---|---|
|2.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)