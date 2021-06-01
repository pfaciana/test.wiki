
# wp_check_filetype_and_ext
___
Attempt to determine the real file type of a file.

### Description
___

```php
wp_check_filetype_and_ext ( string $file, string $filename, array $mimes = NULL ) : array
```

If unable to, the file name extension will be used to determine type.

If it's determined that the extension does not match the file's real type, then the "proper_filename" value will be set with a proper filename and extension.

Currently this function only supports renaming images validated via wp_get_image_mime().

### Parameters
___
#### file
> **Required.** *(string)* Full path to the file.
#### filename
> **Required.** *(string)* The name of the file (may differ from $file due to $file being in a tmp directory).
#### mimes
> **Optional.** *(array)* Key is the file extension with value as the mime type.  **Default: NULL**

### Returns
___
*(array)* Values for the extension, MIME, and either a corrected filename or false if original $filename is valid.

### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)