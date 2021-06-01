
# update_post_meta
___
Updates a post meta field based on the given post ID.

### Description
___

```php
update_post_meta ( int $post_id, string $meta_key, mixed $meta_value, mixed $prev_value = '' ) : int|bool
```

Use the `$prev_value` parameter to differentiate between meta fields with the same key and post ID.

If the meta field for the post does not exist, it will be added and its ID returned.

Can be used in place of add_post_meta().

### Parameters
___
#### post_id
> **Required.** *(int)* Post ID.
#### meta_key
> **Required.** *(string)* Metadata key.
#### meta_value
> **Required.** *(mixed)* Metadata value. Must be serializable if non-scalar.
#### prev_value
> **Optional.** *(mixed)* Previous value to check before updating. If specified, only update existing metadata entries with this value. Otherwise, update all entries.  **Default: 'empty'**

### Returns
___
*(int|bool)* Meta ID if the key didn't exist, true on successful update, false on failure or if the value passed to the function is the same as the one that is already in the database.

### Changelog
___

|Version|Description|
|---|---|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)