
# get_post_meta
___
Retrieves a post meta field for the given post ID.

### Description
___

```php
get_post_meta ( int $post_id, string $key = '', bool $single = FALSE ) : mixed
```

### Parameters
___
#### post_id
> **Required.** *(int)* Post ID.
#### key
> **Optional.** *(string)* The meta key to retrieve. By default, returns data for all keys.  **Default: ''**
#### single
> **Optional.** *(bool)* Whether to return a single value. This parameter has no effect if $key is not specified.  **Default: FALSE**

### Returns
___
*(mixed)* An array if $single is false. The value of the meta field if $single is true. False for an invalid $post_id.

### Changelog
___

|Version|Description|
|---|---|
|1.5.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)