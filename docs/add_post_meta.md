
# add_post_meta
___
Adds a meta field to the given post.

### Description
___

```php
add_post_meta ( int $post_id, string $meta_key, mixed $meta_value, bool $unique = FALSE ) : int|false
```

Post meta data is called "Custom Fields" on the Administration Screen.

### Parameters
___
#### post_id
> **Required.** *(int)* Post ID.
#### meta_key
> **Required.** *(string)* Metadata name.
#### meta_value
> **Required.** *(mixed)* Metadata value. Must be serializable if non-scalar.
#### unique
> **Optional.** *(bool)* Whether the same key should not be added.  **Default: FALSE**

### Returns
___
*(int|false)* Meta ID on success, false on failure.

### Changelog
___

|Version|Description|
|---|---|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)