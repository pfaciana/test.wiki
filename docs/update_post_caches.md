
# update_post_caches
___
Call major cache updating functions for list of Post objects.

### Description
___

```php
update_post_caches ( WP_Post[] &$posts, string $post_type = 'post', bool $update_term_cache = TRUE, bool $update_meta_cache = TRUE )
```

### Parameters
___
#### &posts
> **Required.** *(WP_Post[])* Array of Post objects
#### post_type
> **Optional.** *(string)* Post type.  **Default: 'post'**
#### update_term_cache
> **Optional.** *(bool)* Whether to update the term cache.  **Default: TRUE**
#### update_meta_cache
> **Optional.** *(bool)* Whether to update the meta cache.  **Default: TRUE**

### Changelog
___

|Version|Description|
|---|---|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)