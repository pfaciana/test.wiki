
# get_attached_file
___
Retrieve attached file path based on attachment ID.

### Description
___

```php
get_attached_file ( int $attachment_id, bool $unfiltered = FALSE ) : string|false
```

By default the path will go through the 'get_attached_file' filter, but passing a true to the $unfiltered argument of get_attached_file() will return the file path unfiltered.

The function works by getting the single post meta name, named '_wp_attached_file' and returning it. This is a convenience function to prevent looking up the meta name and provide a mechanism for sending the attached filename through a filter.

### Parameters
___
#### attachment_id
> **Required.** *(int)* Attachment ID.
#### unfiltered
> **Optional.** *(bool)* Whether to apply filters.  **Default: FALSE**

### Returns
___
*(string|false)* The file path to where the attached file should be, false otherwise.

### Changelog
___

|Version|Description|
|---|---|
|2.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)