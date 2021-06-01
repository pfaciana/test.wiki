
# get_post
___
Retrieves post data given a post ID or post object.

### Description
___

```php
get_post ( int|WP_Post|null $post = NULL, string $output = 'OBJECT', string $filter = 'raw' ) : WP_Post|array|null
```

See sanitize_post() for optional $filter values. Also, the parameter `$post`, must be given as a variable, since it is passed by reference.

### Parameters
___
#### post
> **Optional.** *(int|WP_Post|null)* Post ID or post object.  **Default: 'global $post'**
#### output
> **Optional.** *(string)* The required return type. One of OBJECT, ARRAY_A, or ARRAY_N, which correspond to a WP_Post object, an associative array, or a numeric array, respectively.  **Default: 'OBJECT'**
#### filter
> **Optional.** *(string)* Type of filter to apply. Accepts 'raw', 'edit', 'db', or 'display'.  **Default: 'raw'**

### Returns
___
*(WP_Post|array|null)* Type corresponding to $output on success or null on failure. When $output is OBJECT, a `WP_Post` instance is returned.

### Globals
___
#### $post
> *(WP_Post)* Global post object.


### Changelog
___

|Version|Description|
|---|---|
|1.5.1|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)