
# get_page_uri
___
Build the URI path for a page.

### Description
___

```php
get_page_uri ( WP_Post|object|int $page = 0 ) : string|false
```

Sub pages will be in the "directory" under the parent page post name.

### Parameters
___
#### page
> **Optional.** *(WP_Post|object|int)* Page ID or WP_Post object.  **Default: 'global $post'**

### Returns
___
*(string|false)* Page URI, false on error.

### Changelog
___

|Version|Description|
|---|---|
|4.6.0|The `$page` parameter was made optional.|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)