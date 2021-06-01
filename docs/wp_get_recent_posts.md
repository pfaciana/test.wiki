
# wp_get_recent_posts
___
Retrieve a number of recent posts.

### Description
___

```php
wp_get_recent_posts ( array $args = [], string $output = 'ARRAY_A' ) : array|false
```

### Parameters
___
#### args
> **Optional.** *(array)* Arguments to retrieve posts.  **Default: []**
#### output
> **Optional.** *(string)* The required return type. One of OBJECT or ARRAY_A, which correspond to a WP_Post object or an associative array, respectively.  **Default: 'ARRAY_A'**

### Returns
___
*(array|false)* Array of recent posts, where the type of each element is determined by the `$output` parameter. Empty array on failure.

### See Also
___
* [get_posts](get_posts)


### Changelog
___

|Version|Description|
|---|---|
|1.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)