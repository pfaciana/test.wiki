
# wp_count_attachments
___
Count number of attachments for the mime type(s).

### Description
___

```php
wp_count_attachments ( string|array $mime_type = '' ) : object
```

If you set the optional mime_type parameter, then an array will still be returned, but will only have the item you are looking for. It does not give you the number of attachments that are children of a post. You can get that by counting the number of children that post has.

### Parameters
___
#### mime_type
> **Optional.** *(string|array)* Array or comma-separated list of MIME patterns.  **Default: []**

### Returns
___
*(object)* An object containing the attachment counts by mime type.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|2.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)