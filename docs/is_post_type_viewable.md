
# is_post_type_viewable
___
Determines whether a post type is considered "viewable".

### Description
___

```php
is_post_type_viewable ( string|WP_Post_Type $post_type ) : bool
```

For built-in post types such as posts and pages, the 'public' value will be evaluated. For all others, the 'publicly_queryable' value will be used.

### Parameters
___
#### post_type
> **Required.** *(string|WP_Post_Type)* Post type name or object.

### Returns
___
*(bool)* Whether the post type should be considered viewable.

### Changelog
___

|Version|Description|
|---|---|
|4.6.0|Converted the `$post_type` parameter to accept a `WP_Post_Type` object.|
|4.5.0|Added the ability to pass a post type name in addition to object.|
|4.4.0|@since|



___

[Go back to the Phil's Table of Contents](Phil's-Table-of-Contents)