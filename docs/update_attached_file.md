
# update_attached_file
___
Update attachment file path based on attachment ID.

### Description
___

```php
update_attached_file ( int $attachment_id, string $file ) : bool
```

Used to update the file path of the attachment, which uses post meta name '_wp_attached_file' to store the path of the attachment.

### Parameters
___
#### attachment_id
> **Required.** *(int)* Attachment ID.
#### file
> **Required.** *(string)* File path for the attachment.

### Returns
___
*(bool)* True on success, false on failure.

### Changelog
___

|Version|Description|
|---|---|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)