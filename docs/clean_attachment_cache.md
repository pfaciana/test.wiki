
# clean_attachment_cache
___
Will clean the attachment in the cache.

### Description
___

```php
clean_attachment_cache ( int $id, bool $clean_terms = FALSE )
```

Cleaning means delete from the cache. Optionally will clean the term object cache associated with the attachment ID.

This function will not run if $_wp_suspend_cache_invalidation is not empty.

### Parameters
___
#### id
> **Required.** *(int)* The attachment ID in the cache to clean.
#### clean_terms
> **Optional.** *(bool)* Whether to clean terms cache.  **Default: FALSE**

### Globals
___
#### $_wp_suspend_cache_invalidation
> *(bool)*


### Changelog
___

|Version|Description|
|---|---|
|3.0.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)