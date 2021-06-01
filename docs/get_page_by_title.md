
# get_page_by_title
___
Retrieve a page given its title.

### Description
___

```php
get_page_by_title ( string $page_title, string $output = 'OBJECT', string|array $post_type = 'page' ) : WP_Post|array|null
```

If more than one post uses the same title, the post with the smallest ID will be returned. Be careful: in case of more than one post having the same title, it will check the oldest publication date, not the smallest ID.

Because this function uses the MySQL '=' comparison, $page_title will usually be matched as case-insensitive with default collation.

### Parameters
___
#### page_title
> **Required.** *(string)* Page title.
#### output
> **Optional.** *(string)* The required return type. One of OBJECT, ARRAY_A, or ARRAY_N, which correspond to a WP_Post object, an associative array, or a numeric array, respectively.  **Default: 'OBJECT'**
#### post_type
> **Optional.** *(string|array)* Post type or array of post types.  **Default: 'page'**

### Returns
___
*(WP_Post|array|null)* WP_Post (or array) on success, or null on failure.

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### Changelog
___

|Version|Description|
|---|---|
|3.0.0|The `$post_type` parameter was added.|
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)