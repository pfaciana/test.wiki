
# _prime_post_caches
___
Adds any posts from the given IDs to the cache that do not already exist in cache

### Description
___

```php
_prime_post_caches ( array $ids, bool $update_term_cache = TRUE, bool $update_meta_cache = TRUE )
```

### Parameters
___
#### ids
> **Required.** *(array)* ID list.
#### update_term_cache
> **Optional.** *(bool)* Whether to update the term cache.  **Default: TRUE**
#### update_meta_cache
> **Optional.** *(bool)* Whether to update the meta cache.  **Default: TRUE**

### Globals
___
#### $wpdb
> *(wpdb)* WordPress database abstraction object.


### See Also
___
* [update_post_caches](update_post_caches)


### Changelog
___

|Version|Description|
|---|---|
|3.4.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)