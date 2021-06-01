
# get_page
___
Retrieves page data given a page ID or page object.

### Description
___

```php
get_page ( int|WP_Post $page, string $output = 'OBJECT', string $filter = 'raw' ) : WP_Post|array|null
```

Use get_post() instead of get_page().

### Parameters
___
#### page
> **Required.** *(int|WP_Post)* Page object or page ID. Passed by reference.
#### output
> **Optional.** *(string)* The required return type. One of OBJECT, ARRAY_A, or ARRAY_N, which correspond to a WP_Post object, an associative array, or a numeric array, respectively.  **Default: 'OBJECT'**
#### filter
> **Optional.** *(string)* How the return value should be filtered. Accepts 'raw', 'edit', 'db', 'display'.  **Default: 'raw'**

### Returns
___
*(WP_Post|array|null)* WP_Post or array on success, null on failure.

### Deprecated
___
> Deprecated since version 3.5.0  
> Use get_post()


### Changelog
___

|Version|Description|
|---|---|
|1.5.1|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)