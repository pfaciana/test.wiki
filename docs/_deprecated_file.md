
# _deprecated_file
___
Mark a file as deprecated and inform when it has been used.

### Description
___

```php
_deprecated_file ( string $file, string $version, string $replacement = NULL, string $message = '' )
```

There is a hook {@see 'deprecated_file_included'} that will be called that can be used to get the backtrace up to what file and function included the deprecated file.

The current behavior is to trigger a user error if `WP_DEBUG` is true.

This function is to be used in every file that is deprecated.

### Parameters
___
#### file
> **Required.** *(string)* The file that was included.
#### version
> **Required.** *(string)* The version of WordPress that deprecated the file.
#### replacement
> **Optional.** *(string)* The file that should have been included based on ABSPATH.  **Default: NULL**
#### message
> **Optional.** *(string)* A message regarding the change.  **Default: ''**

### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)