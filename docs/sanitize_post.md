
# sanitize_post
___
Sanitizes every post field.

### Description
___

```php
sanitize_post ( object|WP_Post|array $post, string $context = 'display' ) : object|WP_Post|array
```

If the context is 'raw', then the post object or array will get minimal sanitization of the integer fields.

### Parameters
___
#### post
> **Required.** *(object|WP_Post|array)* The post object or array
#### context
> **Optional.** *(string)* How to sanitize post fields. Accepts 'raw', 'edit', 'db', or 'display'.  **Default: 'display'**

### Returns
___
*(object|WP_Post|array)* The now sanitized post object or array (will be the same type as `$post`).

### See Also
___
* [sanitize_post_field](sanitize_post_field)


### Changelog
___

|Version|Description|
|---|---|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)