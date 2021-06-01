
# get_post_field
___
Retrieve data from a post field based on Post ID.

### Description
___

```php
get_post_field ( string $field, int|WP_Post $post = NULL, string $context = 'display' ) : string
```

Examples of the post field will be, 'post_type', 'post_status', 'post_content', etc and based off of the post object property or key names.

The context values are based off of the taxonomy filter functions and supported values are found within those functions.

### Parameters
___
#### field
> **Required.** *(string)* Post field name.
#### post
> **Optional.** *(int|WP_Post)* Post ID or post object.  **Default: 'global $post'**
#### context
> **Optional.** *(string)* How to filter the field. Accepts 'raw', 'edit', 'db', or 'display'.  **Default: 'display'**

### Returns
___
*(string)* The value of the post field on success, empty string on failure.

### See Also
___
* [sanitize_post_field](sanitize_post_field)


### Changelog
___

|Version|Description|
|---|---|
|4.5.0|The `$post` parameter was made optional.|
|2.3.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)