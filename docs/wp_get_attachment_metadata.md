
# wp_get_attachment_metadata
___
Retrieves attachment metadata for attachment ID.

### Description
___

```php
wp_get_attachment_metadata ( int $attachment_id = 0, bool $unfiltered = FALSE ) : array|false
```

### Parameters
___
#### attachment_id
> **Optional.** *(int)* Attachment post ID.  **Default: 'global $post'**
#### unfiltered
> **Optional.** *(bool)* If true, filters are not run.  **Default: FALSE**

### Returns
___
*(array|false)* Attachment metadata. False on failure.  **Default: ['width' => 0, 'height' => 0, 'file' => '', 'sizes' => [], 'image_meta' => [],]**
> 
> |Name|Type|Description|
> |---|---|---|
> |**width**|*(int)*|The width of the attachment.|
> |**height**|*(int)*|The height of the attachment.|
> |**file**|*(string)*|The file path relative to `wp-content/uploads`.|
> |**sizes**|*(array)*|Keys are size slugs, each value is an array containing 'file', 'width', 'height', and 'mime-type'.|
> |**image_meta**|*(array)*|Image metadata.|

### Changelog
___

|Version|Description|
|---|---|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)