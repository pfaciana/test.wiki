
# get_page_by_path
___
Retrieves a page given its path.

### Description
___

```php
get_page_by_path ( string $page_path, string $output = 'OBJECT', string|array $post_type = 'page' ) : WP_Post|array|null
```

### Parameters
___
#### page_path
> **Required.** *(string)* Page path.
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
|2.1.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)