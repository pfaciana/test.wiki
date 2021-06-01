
# clean_post_cache
___
Will clean the post in the cache.

### Description
___

```php
clean_post_cache ( int|WP_Post $post )
```

Cleaning means delete from the cache of the post. Will call to clean the term object cache associated with the post ID.

This function not run if $_wp_suspend_cache_invalidation is not empty. See wp_suspend_cache_invalidation().

### Parameters
___
#### post
> **Required.** *(int|WP_Post)* Post ID or post object to remove from the cache.

### Globals
___
#### $_wp_suspend_cache_invalidation
> *(bool)*


### Changelog
___

|Version|Description|
|---|---|
|2.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)