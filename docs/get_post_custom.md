
# get_post_custom
___
Retrieve post meta fields, based on post ID.

### Description
___

```php
get_post_custom ( int $post_id = 0 ) : array
```

The post meta fields are retrieved from the cache where possible, so the function is optimized to be called more than once.

### Parameters
___
#### post_id
> **Optional.** *(int)* Post ID.  **Default: 'ID of the global $post'**

### Returns
___
*(array)* Post meta for the given post.

### Changelog
___

|Version|Description|
|---|---|
|1.2.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)