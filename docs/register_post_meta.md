
# register_post_meta
___
Registers a meta key for posts.

### Description
___

```php
register_post_meta ( string $post_type, string $meta_key, array $args ) : bool
```

### Parameters
___
#### post_type
> **Required.** *(string)* Post type to register a meta key for. Pass an empty string to register the meta key across all existing post types.
#### meta_key
> **Required.** *(string)* The meta key to register.
#### args
> **Required.** *(array)* Data used to describe the meta key when registered. See {@see register_meta()} for a list of supported arguments.

### Returns
___
*(bool)* True if the meta key was successfully registered, false if not.

### Changelog
___

|Version|Description|
|---|---|
|4.9.8|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)