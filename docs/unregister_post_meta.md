
# unregister_post_meta
___
Unregisters a meta key for posts.

### Description
___

```php
unregister_post_meta ( string $post_type, string $meta_key ) : bool
```

### Parameters
___
#### post_type
> **Required.** *(string)* Post type the meta key is currently registered for. Pass an empty string if the meta key is registered across all existing post types.
#### meta_key
> **Required.** *(string)* The meta key to unregister.

### Returns
___
*(bool)* True on success, false if the meta key was not previously registered.

### Changelog
___

|Version|Description|
|---|---|
|4.9.8|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)