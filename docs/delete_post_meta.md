
# delete_post_meta
___
Deletes a post meta field for the given post ID.

### Description
___

```php
delete_post_meta ( int $post_id, string $meta_key, mixed $meta_value = '' ) : bool
```

You can match based on the key, or key and value. Removing based on key and value, will keep from removing duplicate metadata with the same key. It also allows removing all metadata matching the key, if needed.

### Parameters
___
#### post_id
> **Required.** *(int)* Post ID.
#### meta_key
> **Required.** *(string)* Metadata name.
#### meta_value
> **Optional.** *(mixed)* Metadata value. If provided, rows will only be removed that match the value. Must be serializable if non-scalar.  **Default: 'empty'**

### Returns
___
*(bool)* True on success, false on failure.

### Changelog
___

|Version|Description|
|---|---|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)