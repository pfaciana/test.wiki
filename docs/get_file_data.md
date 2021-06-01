
# get_file_data
___
Retrieve metadata from a file.

### Description
___

```php
get_file_data ( string $file, array $default_headers, string $context = '' ) : array
```

Searches for metadata in the first 8kiB of a file, such as a plugin or theme. Each piece of metadata must be on its own line. Fields can not span multiple lines, the value will get cut at the end of the first line.

If the file data is not within that first 8kiB, then the author should correct their plugin file and move the data headers to the top.

### Parameters
___
#### file
> **Required.** *(string)* Absolute path to the file.
#### default_headers
> **Required.** *(array)* List of headers, in the format `array('HeaderKey' => 'Header Name')`.
#### context
> **Optional.** *(string)* If specified adds filter hook 1cb6la30mo049ukclm9dvukd.  **Default: ''**

### Returns
___
*(array)* Array of file headers in `HeaderKey => Header Value` format.

### See Also
___
* [https://codex.wordpress.org/File_Header](https://codex.wordpress.org/File_Header)


### Changelog
___

|Version|Description|
|---|---|
|2.9.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)